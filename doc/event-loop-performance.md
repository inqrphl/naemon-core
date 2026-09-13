# Event loop performance

This document records what was measured, what was changed and why, so that the
reasoning behind some slightly unusual code is available to whoever touches it
next. Tooling to reproduce the measurements is in `contrib/perfbench/`.

## Why the event loop is the thing to optimise

Naemon has two halves. The workers fork and exec plugins and scale across
cores. The event loop — scheduling, dispatching checks, reading results back,
writing state files — is a **single thread**. Whatever it costs per check is a
hard ceiling on how large an installation can get, no matter how many cores the
machine has.

So the number to optimise is *main-thread CPU per check*, not wall clock.

## How it was measured

A synthetic install: 5 000 hosts × 20 services = 100 000 services on a 60 second
`check_interval`, sustaining about 1 760 active service checks per second. The
check command is `/bin/echo`, so plugin runtime is nearly zero and what remains
is naemon's own work.

Measurement is `utime+stime` of the main process from `/proc/<pid>/stat` over a
60 second window after a settle period, divided by the number of jobs the
workers actually started in that window (`@wproc wpstats` via the query
handler). Both variants have to report the same check count, otherwise the
comparison is meaningless. Hot spots come from `perf record` with DWARF call
graphs on the same process. See `contrib/perfbench/README.md` to reproduce.

Caveats worth keeping in mind: this is synthetic load, so it exercises no
notifications, flapping or event handlers; the headline numbers below were
taken **without an event broker module**, which changes the picture completely
(see the next section); the state file cost scales with *object count* while
the check pipeline scales with *check rate*, so a small installation sees a
different split; and it was measured under WSL2, where syscall and I/O costs
differ from bare metal.

## Result

| Scenario | Before | After | Δ |
|---|---|---|---|
| Default config (`status_update_interval=10`) | 5.28 s CPU / 60 s | 2.76 s | −48 % |
| µs of loop CPU per check | 50.1 | 26.2 | −48 % |
| Check pipeline only (`status_file=/dev/null`) | 3.24 s | 1.93 s | −40 % |
| µs per check | 30.6 | 18.3 | −40 % |
| status.dat writer alone (derived) | 2.04 s | 0.83 s | −59 % |
| One retention.dat dump (117 MB file) | ~1.0 s | ~0.4 s | −60 % |

Extrapolated to a saturated core the ceiling moves from roughly 20 000 to
roughly 38 000 checks per second. That extrapolation is linear and therefore
optimistic; treat it as an order of magnitude.

## With an event broker module loaded, the picture changes

Most installations run a broker module. Measured again with one loaded, on the
same workload:

| | no broker | broker loaded |
|---|---|---|
| loop CPU per check, before this work | 50.1 µs | 291.5 µs |
| loop CPU per check, after | 26.2 µs | 237.5 µs |

The broker adds on the order of 210 µs per check, roughly ten times everything
else in the event loop put together. So the work in this document is worth
**−18 % per check** in such a deployment, not the −48 % the standalone numbers
suggest.

It also showed something more useful: `broker_service_status()` alone was 57 %
of the loop, and it fires **twice per check** — once from
`schedule_next_service_check()` when the next run is queued, once when the
result arrives. Both carried `NEBTYPE_SERVICESTATUS_UPDATE`, so a module had no
way to tell the duplicate from a genuine update. That has been open as
[naemon/naemon-core#162](https://github.com/naemon/naemon-core/issues/162)
since 2016, and change 8 below addresses it.

## The changes

### 1. State file writers: no `fprintf()` per field

`nm_writebuf.{c,h}`, `xsddefault.c`, `xrddefault.c`

Both state files were written with one `fprintf()` per field — about 57 calls
per object in `status.dat`. Every one interprets its format string at runtime.
At 100 000 services with the default 10 second `status_update_interval` that is
roughly 570 000 format string parses per second, and it was **51 % of the event
loop's CPU**, 29 % inside `__vfprintf_internal` alone. A `fdopen()` stream also
gets a 4 KB buffer, so a ~50 MB dump cost about 12 000 `write()` syscalls.

Both files are almost entirely integers and strings, which need no format
interpreter. They now go through a shared append buffer with typed helpers;
`nm_writebuf.h` explains the mechanism. Doubles are the exception — they still
go through `snprintf()`, with the results memoized on the bit pattern, because
reproducing printf's rounding by hand would risk silently changing the files.

`retention.dat` is written far less often, but at 100k services it is ~117 MB
and the loop is blocked for the whole dump: while it runs, no check is
dispatched and no result is read.

**Verified byte-identical** for both files over full dumps including custom
variables, comments, downtimes and state history, and `retention.dat` still
reads back cleanly.

### 2. Check results no longer looked up by name

`checks.h`, `checks.c`, `checks_service.c`, `checks_host.c`, `nebmodules.h`

`process_check_result()` resolved the object a result belongs to with
`find_service(host_name, service_description)` — a hash lookup plus a string
compare — although the code that dispatched the check had the pointer in hand
the whole time. 5.4 % of the loop.

The object now travels with the result in a new `object_ptr` member of
`check_result`, with the lookup kept as the fallback when it is NULL, so every
existing caller keeps working.

`check_result` is public and modules populate it field by field, so a new
member arrives holding whatever was on the caller's stack — not NULL, which
means a NULL check is no defence on its own. What makes the field safe is
`nebmods.c:197`: naemon refuses to load a module whose `__neb_api_version` is
not *exactly* `CURRENT_NEB_API_VERSION`. Bumping that from 8 to 9 means a
module compiled against the old struct cannot load at all, so it can never
submit a result with an uninitialised `object_ptr`. Verified by building a
module against v8 and confirming the refusal.

`init_check_result()` now `memset()`s the whole struct instead of assigning 18
fields individually — it had been quietly missing `output_file`, `timeout` and
`rusage`, which stayed as stack garbage after "initialisation".

Active checks were already covered by a private job struct this replaces, so
the direct gain is small: **−2.1 %**, negative in all three interleaved pairs.
The point of the field is elsewhere — a broker module handing back a result for
an object it already tracks can now skip the lookup too, which the job struct
could never offer.

### 3. Event heap sort keys stored inline

`events.c`

The scheduling queue was an array of `timed_event *`, so every comparison while
sifting dereferenced two events to read their `event_time`. With 100 000
scheduled events that is 17 levels of essentially random memory access per heap
operation, and there are two heap operations per executed check.

The event time now sits inline next to the pointer as a nanosecond stamp and is
compared as a single integer rather than a two-field `timespec`. About 40 % off
the heap's cost.

### 4. Timeperiod day cache

`objects_timeperiod.c`

`check_time_against_period()` computed midnight with `localtime_r()`/`mktime()`
and `_get_matching_timerange()` then computed the same midnight again — two
round trips per dispatched check, 3.4 % of the loop. Every caller asks about
"now", so the answer is nearly always the same between one check and the next.
Down to 0.4 %.

The tricky part is that a local day is not always 86 400 seconds long and its
midnight is not always unambiguous. Irregular days are never cached and fall
through to the original computation; the comment above the cache explains the
detection and its one non-obvious pitfall.

`tests/test-timeperiod-daycache.c` compares the cache against a reimplementation
of the uncached computation over 1990–2036 in 16 timezones, in sequential,
random and backwards order, plus a dense sweep across every DST transition. The
first version of this cache shipped two bugs that only such a test would have
caught, and both are now covered.

### 5. `iobroker_write_packet()` flushes one descriptor

`lib/iobroker.c`

It queued data for one descriptor and then called `iobroker_push()`, which
walks the entire descriptor set — the source already asked `/* horrible idea?
*/` about it. Since dispatching a check goes through this path, every
dispatched check walked every registered worker socket.

It now flushes only the descriptor just written to. A backlog anywhere else is
still picked up by the `iobroker_push()` the event loop performs each
iteration, which is what that call is for.

### 6. NEB result set skipped when nothing is subscribed

`nebmods.{c,h}`, `broker.c`

`neb_make_callbacks()` allocated a result set and a pointer array, iterated
over an empty list and tore both down. On an installation without broker
modules that is two allocations and two frees per call, and
`broker_service_check()` is called twice per executed check. It now returns
early when no callback is registered for that type; the return code is
unchanged, since an empty result set yielded 0 before as well.

This mostly helps installations *without* a broker module. With one loaded, the
types the module subscribes to do real work and the early-out never fires for
them — it still fires for the types nothing is subscribed to.

### 7. `nsock_unix()` stack overflow (a real bug, unrelated to performance)

`lib/nsock.c`

Found while setting up the benchmark. `nsock_unix()` copied `strlen(path)`
bytes into `struct sockaddr_un.sun_path`, a fixed 108-byte array on Linux, with
no length check. Any `query_socket` path of 108 characters or more overran the
caller's stack frame — naemon died at startup with `*** buffer overflow
detected ***` inside `qh_init()`.

It now returns `NSOCK_EINVAL`. Every caller already handles a negative return,
so `qh_init()` reports a normal configuration error instead.

### 8. A separate NEBTYPE for schedule-only status events

`broker.h`, `checks_service.c`, `checks_host.c`

Closes [naemon/naemon-core#162](https://github.com/naemon/naemon-core/issues/162).
`NEBTYPE_HOSTSTATUS_SCHEDULE` (1204) and `NEBTYPE_SERVICESTATUS_SCHEDULE`
(1205) are sent by `schedule_next_*_check()`; everything that represents a real
change to the object still arrives as `NEBTYPE_*STATUS_UPDATE`, exactly as
before. Modules that do not look at the type see both and behave unchanged.

The split has to go on the schedule event rather than the result event.
Tagging the result instead would leave the schedule event as 1202, where it is
indistinguishable from a downtime, an acknowledgement or an external command,
and a module would still have to receive and dedupe it.

The type comment in `broker.h` states the contract, including the two things a
module must know before ignoring the new type: a reschedule from inside
`handle_async_*_check_result()` carries the fresh result with it, and a check
that is scheduled but then not run produces *only* the schedule event.

### 9. The double memoization cache size

`nm_writebuf.c`

`nm_wb_dbl()` memoizes formatted doubles. The cache held 64 entries; replaying
the exact hash over the value sequence of a real 122 MB `retention.dat`
(525 000 double writes, 439 distinct values) shows that is well short:

| entries | size | hit rate |
|---|---|---|
| 64 | 3 KB | 69.3 % |
| 128 | 6 KB | 77.3 % |
| **512** | **24 KB** | **81.2 %** |
| 1024 – 8192 | 48 – 393 KB | 81.3 % |

512 is the knee; nothing above it buys anything, and 24 KB still fits in L2.
With `status.dat` written every 2 s — so the writer is about half the loop and
a change inside it is not buried — that is **−2.4 %**, negative in all three
pairs. At the stock 10 s interval the effect is diluted to the point of not
being distinguishable from noise; the change is kept because it is one constant
and 21 KB of BSS.

`tests/test-nm-writebuf.c` pins the invariant that makes resizing safe:
whatever `nm_wb_dbl()` appends must be byte-for-byte what `snprintf()` would
have produced. It passes unchanged at cache sizes 1, 2, 64, 512 and 4096.

## A bug found but deliberately not fixed

The host block of the retention writer emits `check_interval` for both
`normal_check_interval` and `retry_check_interval`; the service block a few
dozen lines below gets it right. A host whose `retry_interval` was changed at
runtime therefore has that change replaced by its normal check interval when
retention data is read back. It is marked with a `FIXME` in `xrddefault.c` and
left alone on purpose: fixing it changes what an existing `retention.dat`
means, so it wants its own patch and its own decision.

## Running naemon with jemalloc

Not a code change, but the largest single remaining gain: replacing glibc's
allocator at load time is worth **−12.3 %** loop CPU and **−27 %** RSS
(198 → 145 MB), measured against jemalloc 5.2.1 in three interleaved pairs.
Naemon allocates and frees a small graph of short-lived objects per check — a
check result, a job, several `strdup`s, a kvvec — which is the pattern glibc
handles worst and jemalloc's thread caches handle well.

| Distribution | Package | Repository | Library |
|---|---|---|---|
| RHEL / Rocky / Alma 8–10 | `jemalloc` | EPEL | `/usr/lib64/libjemalloc.so.2` |
| Debian 11–13, Ubuntu 22.04 / 24.04 | `libjemalloc2` | main | `/usr/lib/x86_64-linux-gnu/libjemalloc.so.2` |

Both packaged systemd units read an environment file, so this is one line:

```
# RHEL: /etc/sysconfig/naemon      Debian/Ubuntu: /etc/default/naemon
LD_PRELOAD=/usr/lib64/libjemalloc.so.2
```

Then `systemctl restart naemon` — a reload is not enough, since `ExecReload`
sends SIGHUP and naemon does not re-exec. On SUSE the spec strips
`EnvironmentFile` out of the unit, so use `systemctl edit naemon` with
`Environment=LD_PRELOAD=...` there.

Verify it took effect, because `LD_PRELOAD` fails quietly — a wrong path gives
one warning on stderr and naemon then runs with glibc:

```
grep -c jemalloc /proc/$(cat /run/naemon/naemon.pid)/maps    # 0 means NOT active
```

One caveat: `LD_PRELOAD` is inherited, so every check worker and every plugin
they exec starts with jemalloc mapped in too. The measurement above was taken
on a host that shipped its checks out over the network and exec'd almost
nothing locally; an installation that runs its plugins on the naemon host
should measure rather than assume the figure carries over. Linking naemon
against jemalloc (`./configure LIBS=-ljemalloc`) avoids the inheritance, since
`DT_NEEDED` binds only the naemon binary — that variant was not measured.

## What is still hot

Shares of the *reduced* loop, so smaller absolute numbers than the same
percentages would have been before:

| Area | Share | Note |
|---|---|---|
| Status writer | ~32 % | now split between the integer formatter and the five doubles per object |
| Macro expansion | ~8 % without a broker, ~2.4 % with one | `process_macros_r` builds its output quadratically, and `clean_macro_chars()` copies every macro value even when nothing needs stripping |
| malloc churn | ~8 % | a check result, a job, several `strdup`s and a kvvec per check, all freed moments later |
| Event heap | ~4 % | |

One structural item not addressed: `event_poll_full()` runs at most one timed
event per `epoll_wait()`, and returns without running any when a descriptor had
input. At 1 760 checks/s the extra syscalls are noise. At 20 000 they would not
be.

## Things to be careful about when continuing

- `macros.h`, `checks.h` and `objects_*.h` are **installed public headers**.
  Internal rewrites are always fine. A struct layout change is only safe
  together with a `CURRENT_NEB_API_VERSION` bump, which turns a silent memory
  bug in an unrebuilt module into a refusal to load; do not make one without
  the other. Changing the signature of an existing function has no such safety
  net — add a new function instead.
- Any change to the state file writers must be verified byte-identical against
  the previous implementation, not just "looks right". Diff a full dump with
  the genuinely time-dependent fields normalised.
- Benchmark runs are only comparable when both variants processed the same
  number of checks. Always interleave the variants.

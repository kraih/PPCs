# async/await syntax and a core event loop

## Preamble

    Author:  Sebastian Riedel <SRI>
    Sponsor:
    ID:      0037
    Status:  Draft

## Abstract

Add `async sub` and `await` to the language, a small built-in future class, and a minimal event loop, so that asynchronous Perl code no longer has to choose between incompatible CPAN ecosystems.

The proposal has three layers. The syntax layer adds `async sub`/`async method` and the `await` operator behind `use feature 'async'`. Calling an async sub runs it until its first `await` and returns an `async::future`. The future layer defines that class and a small method protocol, already implemented by CPAN's `Future` and `Mojo::Promise`, that makes any object awaitable. The loop layer provides one event loop per interpreter with timers, signals and four I/O operations (`read`, `write`, `accept`, `connect`), plus `run`, `sleep`, `gather`, `race` and `timeout`, all in the `async::` namespace. I/O is specified as operations, not readiness, so both reactor and proactor backends can implement it, and a backend interface lets existing loops drive the core loop or be driven by it.

Streams, TLS, DNS, subprocesses and synchronisation primitives are deliberately left to CPAN.

*AI-assisted research draft (Claude). Input for a human-written PPC, not for submission; see `AI_POLICY.md` in perl5. Source references are to blead at 5.45.7 (commit 4a2f3d5a05). "Verified by experiment" means run against Future::AsyncAwait 0.73 and Future 0.54 on perl 5.42.0.*

## Motivation

Asynchronous Perl is split between AnyEvent, IO::Async, Mojo::IOLoop, POE, Coro and others. Each has its own loop, its own notion of a pending result (condvars, `Future`, `Mojo::Promise`, callbacks) and its own protocol libraries. A CPAN author writing, say, a database client must pick one ecosystem, or write against an abstraction (AnyEvent as a meta-loop, `Future::IO`) that users of the other ecosystems still have to adapt. Interoperation is done by pairwise adapters, which is an N×M problem.

The syntax exists on CPAN as [`Future::AsyncAwait`](https://metacpan.org/pod/Future::AsyncAwait) and has been on CPAN since 2017 and is widely used, including by Mojolicious. It proves both demand and feasibility, but it lives outside the interpreter and has to reconstruct interpreter state it cannot see. Its own documentation lists what that costs:

* `await` does not work inside `map` or `grep` blocks.
* `await` cannot be used inside `defer` or `finally` blocks.
* `local` and `foreach` over a non-lexical variable are not supported across `await`.
* "there may still be the occasional case of memory leak left in it".

Syntax alone also cannot unify anything. `await` needs an agreed answer to "what is awaitable" and "who runs the loop". As long as core does not answer those, every ecosystem answers differently.

Other languages settled this in their core or standard library: Python (`asyncio`, `async`/`await`), JavaScript, C#, Rust, Dart. Python's experience is the closest precedent, because `asyncio` was introduced specifically so that Twisted, Tornado and others could share one loop interface.

## Rationale

### Three layers, each usable without the next

1. **Syntax**: `async sub`, `await`. No platform dependencies.
2. **Future**: one built-in class plus an awaitable protocol.
3. **Loop**: a default loop and the `async::` functions.

Layers 1 and 2 do not depend on layer 3. A future resumes its awaiters when it completes, whoever completes it, so async subs work under Mojo::IOLoop or IO::Async today without any adapter. This is how `Future::AsyncAwait` already works, and it keeps the transition incremental.

### Eager execution

Calling an async sub runs its body immediately, up to the first `await` that has to wait, and returns a future. This is the JavaScript and C# model, and the one `Future::AsyncAwait` uses (verified by experiment). Python instead returns an inert coroutine object that runs only when awaited or wrapped in a Task.

The lazy model was considered carefully, because this decision shapes everything else.

In favour of lazy: concurrency is explicit (nothing runs concurrently unless spawned), a Task is a clear unit of cancellation and context, and awaiting a coroutine inline allocates no future.

Against lazy, for Perl specifically:

* A Perl sub call is defined by dynamic state at call time. `@_` aliases the caller's variables, argument unpacking and arity checks are ops in the body, and `caller`, `local` values and context belong to the caller. Deferring the body means the arguments are read some time after the call. Python binds arguments at call time; Perl cannot without splitting the body.
* A forgotten `await` silently does nothing. Python needed a runtime warning for this. In Perl most calls are method calls, which cannot be checked at compile time.
* The main payoff of the lazy model is block-scoped structure: `async with asyncio.TaskGroup()` and `async with asyncio.timeout()`. Perl has no equivalent of `async with`, so the second concept (coroutine and Task) would be paid for without getting the benefit.
* Every future-returning API in Perl is eager: `Future::AsyncAwait` subs, Mojolicious `_p` methods, IO::Async methods. A lazy core `async sub` would behave differently from everything it has to interoperate with, and an author could not turn a promise-returning sub into an `async sub` without changing behaviour for callers.
* There is no Perl prototype of the lazy model. The eager one has been in use since 2017.

Against eager: a call whose future is discarded can fail unnoticed, and there is no ambient "current task". The first is addressed by a default-on warning when a failed future is destroyed without its failure having been observed; reference counting makes that deterministic, where Python has to wait for the garbage collector. The second means timeouts and grouping take a future as an argument (`async::timeout(5, f())`) instead of wrapping a block, which is the natural shape in Perl anyway.

Python itself added `eager_task_factory` in 3.12 for performance reasons.

### Cancellation is an unwind, not an exception

Python delivers cancellation as `CancelledError` thrown at the `await`. That worked poorly while it was an ordinary `Exception`, because `except Exception` swallowed it, and it was moved under `BaseException` in 3.8. Perl has no exception hierarchy and `catch ($e)` catches everything, so a cancellation exception would be swallowed by almost every `catch` block.

Cancelling a suspended async sub therefore unwinds it the way `return` would: `defer` and `finally` blocks run, `catch` blocks do not. This is exactly what `Future::AsyncAwait` does (verified by experiment).

### A new small future class

CPAN's `Future` and `Mojo::Promise` represent two camps with different semantics (`then` chaining, Promises/A+ deferral, cancellation). Adopting either makes one camp's API the standard and puts a large API into core. With `await` and `try`/`catch` in the language, chaining methods are not needed. The core class has about ten methods, and both camps interoperate through the protocol.

### A loop in core, but only a minimal one

`asyncio` is about 15,000 lines, most of it transports, protocols, streams, TLS and subprocess support. None of that is needed to unify ecosystems. What is needed is the smallest common substrate: timers, basic I/O, signals, and an interface a different loop can implement. Everything else can be built on it, on CPAN, once.

### Operations as the interface, readiness as a capability

Event loops come in two shapes. A reactor reports that a handle is ready, and the program then does the I/O. A proactor is given the operation and reports when it has finished. Every major Perl loop is a reactor. Windows completion ports and Linux io_uring are proactors.

The relationship is one-way. A reactor implements "read up to N bytes" trivially: wait for readiness, then `sysread`. A proactor cannot in general implement "tell me when this is readable". An interface made of operations therefore excludes neither kind of backend, while an interface made of readiness excludes proactors.

asyncio shows both halves. Its selector and proactor loops implement the same `sock_recv`, `sock_sendall`, `sock_accept` and `sock_connect` (checked in `selector_events.py` and `proactor_events.py` of Python 3.15), while `add_reader` exists only on the selector loop. `Future::IO` on CPAN also defines its backend interface as operations.

So the user-facing I/O is four operations, and the default backend remains a `select` reactor that implements them the simple way. Core ships no proactor code and does not rule one out.

Readiness is kept as a second, narrower capability, guaranteed for sockets. Two things need it. C libraries that expose a descriptor and ask to be called when it is readable (database clients, libcurl, resolvers) cannot be driven any other way. Existing TLS code such as IO::Socket::SSL works on readiness of the underlying socket; asyncio had to reimplement TLS over memory BIOs to run on its proactor loop (`sslproto.py:323`).

Operations have costs that readiness does not. A pending read holds a buffer for as long as it is pending, and an operation already in flight cannot always be aborted. The cancellation rule under Loop functions exists for the second.

## Specification

### Feature

```perl
use feature 'async';
```

enables the keywords. They are experimental and warn in category `experimental::async`. The `async::future` class and the `async::` functions exist regardless of the feature, like the `builtin::` functions.

### `async sub`

```perl
async sub fetch ($url) { ... }       # named
my $code = async sub { ... };        # anonymous
my async sub helper { ... }          # lexical; also state and our
async method refresh { ... }         # with feature 'class'
```

An async sub, when called:

* checks its signature arity and throws synchronously on a mismatch, like any sub;
* runs its body until the first `await` on an awaitable that is not ready, or to completion;
* returns one scalar, an `async::future`, in any calling context.

When the body returns, the future completes with the returned list. When the body throws, the future fails with the exception value unchanged. An async sub never propagates an exception to its caller, other than the arity check.

`async` is a keyword only when the next word is `sub` or `method`. Otherwise it is an ordinary identifier. `yyl_my` already does this lookahead for `my sub` (`toke.c:7849`). `async::future` and other qualified names are scanned as one word and are never the keyword.

### `await`

```perl
my @values = await EXPR;
my $first  = await EXPR;
```

`await` is a named unary operator, with the same precedence as `ref` or `defined`. `await $f // 0` is `(await $f) // 0`, and `await $x + 1` is `await($x + 1)`.

The operand is evaluated in scalar context and must be an `async::future` or an object implementing the awaitable protocol. Anything else is a runtime error.

* If the operand is ready, `await` returns its result without suspending.
* If it has failed, `await` throws its failure.
* If it was cancelled by someone else, `await` throws an `async::error`.
* Otherwise the enclosing async sub is suspended and control returns to whoever called or resumed it. When the operand becomes ready, the sub resumes at the `await`.

In list context `await` returns all result values; in scalar context, the first. This is existing practice in `Future` and `Mojo::Promise` (verified by experiment). The usual "last value" or "count" rules cannot apply, because the `return` expression runs before any awaiter and the awaiter's context is not known yet.

### Where `await` is permitted

`await` must appear lexically inside the body of an async sub, including inside `if`, loops, `do` blocks, `eval` blocks, and `try` and `catch` blocks.

It is a compile-time error:

* outside an async sub, including the main program;
* in a nested non-async `sub` or `method`, which includes blocks passed to `&`-prototyped functions such as `List::Util::first`;
* in the block of `sort`, `map`, `grep`, `any` or `all`;
* in a `defer` or `finally` block;
* in a regex code block;
* in a signature default expression;
* in a string `eval`.

Every restriction is an error now so that it can be lifted later without changing the meaning of any program.

### Interaction with existing language features

| Feature | Behaviour in an async sub |
|---|---|
| `my`, `state`, `our` variables, closures | Unchanged. Lexicals keep their values across `await`. |
| `@_` | Preserved across `await`. |
| `wantarray` | Always true. The body runs in list context. |
| `return` | Completes the future with the list. Allowed inside `try` and loops. |
| `die` | Fails the future. `$SIG{__DIE__}` runs as usual. `$^S` is true, as in `eval`. |
| `$@`, `$!`, `$?`, `$_`, `$/` and other globals | Not preserved across `await`; other code runs in between. |
| `$1`, `@-`, `%+` | Preserved. They are scoped to the enclosing block, not global. |
| `foreach` with a lexical variable | Supported. |
| `foreach` over a package variable or `$_` | Supported. The outer value is visible while suspended and the alias is restored on resume. |
| `local` | `await` throws if a `local` made in this invocation is still in effect. See Future Scope. |
| `next`, `last`, `redo` leaving the sub | Runtime error, as for `defer` blocks today. Currently only a warning for plain subs. |
| `goto &sub` | Runtime error. `goto LABEL` within the sub is fine. |
| `caller`, `Carp` | Report the real call stack. After a resume the caller is whoever completed the awaited future. |
| `__SUB__` | Refers to the async sub; calling it starts a new invocation. |
| Signatures | Supported. |
| `:prototype(...)` | Allowed. |
| `:lvalue`, `:const` | Compile-time error. |
| `DESTROY`, `BEGIN`, `END`, `INIT`, `CHECK`, `UNITCHECK` | Compile-time error if declared `async`. |
| `AUTOLOAD`, `import`, tie and overload handlers, `%SIG` handlers | May be async subs. The returned future is discarded by the caller. |
| `class`: `method`, `field`, `ADJUST` | `async method` is supported. `await` is not allowed in field initialisers or `ADJUST`. |
| `sleep`, `readline`, `sysread`, `accept`, `connect`, `waitpid`, `system`, `flock` | Unchanged. They block the whole process. |

### `async::future`

A built-in class. Instances are opaque.

| Method | Meaning |
|---|---|
| `async::future->new` | A new pending future, for wrapping callback APIs. |
| `$f->done(@values)` | Complete it. |
| `$f->fail($exception)` | Fail it. |
| `$f->cancel` | Cancel it. No effect if ready. |
| `$f->is_ready` | True once done, failed or cancelled. |
| `$f->is_cancelled` | True if cancelled. |
| `$f->result` | The values, with the same context rule as `await`. Throws the failure. Throws if pending or cancelled. |
| `$f->failure` | The exception, or `undef`. |
| `$f->on_ready($code)` | Call `$code->($f)` when ready, or at once if already ready. |
| `$f->on_cancel($code)` | Call `$code->($f)` if cancelled, so the owner can release a timer or watcher. |

`done` and `fail` throw if the future is already done or failed, and are ignored if it was cancelled. They also throw on a future that belongs to an async sub; only the interpreter completes those.

A future may be awaited any number of times, by any number of subs. A sub awaiting its own future is an error.

Awaiters and `on_ready` callbacks run synchronously, in registration order, before the `done`, `fail` or `cancel` call returns to non-async code. An implementation must not use C stack in proportion to the length of an await chain. This is what makes layers 1 and 2 independent of the loop.

When a failed future is destroyed and its failure was never observed (through `await`, `result`, `failure` or `on_ready`), a default-on warning in the new category `async` reports the exception.

When a suspended invocation is destroyed because nothing can resume it any more, it is unwound as if cancelled.

### Awaitable protocol

`await` accepts any object that implements these methods, which are the names [`Future::AsyncAwait::Awaitable`](https://metacpan.org/pod/Future::AsyncAwait::Awaitable) already defines:

* `AWAIT_IS_READY`
* `AWAIT_IS_CANCELLED`
* `AWAIT_GET`
* `AWAIT_ON_READY($code)`

`Future` and `Mojo::Promise` (`Mojo/Promise.pm:13-48`) implement all four today (checked with `->can`), so both are awaitable from a core async sub without modification. An optional fifth method, `AWAIT_CANCEL`, lets cancellation propagate into a foreign awaitable; neither implements it yet. `async::future` implements the protocol itself.

### Cancellation

`$f->cancel` on a pending future:

1. marks it cancelled and runs its `on_cancel` callbacks;
2. if it belongs to a suspended async sub, unwinds that invocation: `defer` and `finally` blocks run, `catch` blocks do not, lexicals are released;
3. cancels whatever that invocation was awaiting, recursively.

Cancellation travels down, towards what is being waited for. It does not travel up: a sub awaiting a future that someone else cancels receives an ordinary, catchable `async::error` exception at its `await`. Both directions match `Future::AsyncAwait` (verified by experiment).

`async::error` is the class of the exceptions this proposal creates itself. It has `message`, `errno`, `is_cancelled` and `is_timeout`, and stringifies to its message.

### Loop functions

One loop exists per interpreter. All functions are called fully qualified and nothing is exported, because `sleep`, `read`, `write`, `accept`, `connect`, `any` and `all` are already builtins.

| Function | Meaning |
|---|---|
| `async::run($awaitable)` | Run the loop until `$awaitable` is ready; return its result or throw its failure. Throws if the loop is already running, or if nothing is left to wait for. |
| `async::sleep($seconds)` | A future that completes after the delay. `async::sleep(0)` yields to the loop. |
| `async::read($fh, $max)` | Completes with a string of 1 to `$max` bytes, or the empty string at end of file. |
| `async::write($fh, $data)` | Completes when all of `$data` has been written. |
| `async::accept($fh)` | Completes with the new handle and the peer address. |
| `async::connect($fh, $address)` | Completes when the socket is connected. `$address` is a packed address, as for `connect`. |
| `async::readable($fh)`, `async::writable($fh)` | Complete when a socket is ready. See below. |
| `async::signal($name)` | A future that completes at the next delivery of the signal. |
| `async::gather(@awaitables)` | Completes with all results, flattened, in argument order. The first failure cancels the rest and fails the whole. |
| `async::race(@awaitables)` | Takes the outcome of whichever is ready first and cancels the rest. |
| `async::timeout($seconds, $awaitable)` | The outcome of `$awaitable`, or cancels it and fails with an `async::error` when the time is up. |
| `async::loop` | The current loop object. `async::loop($new)` replaces it, which is only allowed while the loop is idle. |

The four operations work on bytes and bypass PerlIO buffering, like `sysread` and `syswrite`. They must not be mixed with `readline` or `print` on the same handle, and the loop may put the handle into non-blocking mode. A handle may have one read or accept pending, and one write or connect, at a time. An I/O error fails the future with an `async::error` whose `errno` is the value of `$!`.

Cancelling any of these futures releases its timer, watcher or operation. Cancelling a read or an accept never loses data or a connection: a backend that cannot abort the operation in time keeps the result for the next operation of that kind on the handle. After a cancelled write, an unknown part of the data may have been written.

`readable` and `writable` are guaranteed for sockets. On other handles, or on a backend that cannot provide readiness, they throw. They exist for wrapping C libraries and TLS implementations that do their own I/O.

While a signal is being watched, the loop owns that entry in `%SIG` and restores the previous handler afterwards.

### Loop backend interface

A loop object implements:

| Method | Meaning |
|---|---|
| `time` | Seconds as a float, monotonic where the platform allows. |
| `watch_time($seconds, $code)` | Call `$code` once after the delay. Returns a handle. |
| `watch_signal($name, $code)` | Call `$code` on each delivery. Returns a handle. |
| `read($fh, $max, $code)`, `write($fh, $data, $code)`, `accept($fh, $code)`, `connect($fh, $address, $code)` | Start the operation and call `$code->($errno, @result)` when it finishes. Each returns a handle. |
| `watch_io($fh, $mode, $code)` | Call `$code` whenever socket `$fh` is ready; `$mode` is `'r'` or `'w'`. Returns a handle. |
| `unwatch($handle)` | Remove a watcher or abort an operation. |
| `call_soon($code)` | Call `$code` on the next iteration. |
| `run_once` | Wait for and dispatch one batch of events. |
| `run`, `stop`, `is_running` | Run until stopped. |

The `async::` functions are written against this interface only. An exception thrown by a callback propagates out of `run`.

Core supplies the four operations for any loop that has `watch_io`: wait for readiness, then call `sysread`, `syswrite` or `accept`, or check the outcome of `connect`. A reactor backend therefore implements only timers, signals and `watch_io`. A proactor backend implements the four operations natively, and may restrict `watch_io` to sockets or leave it out.

A replacement loop lets both directions of integration work. A fast backend (EV, libuv) can drive core async code, and a framework's loop can install itself so that its own watchers and core's share one loop. The methods correspond closely to what existing loops already offer:

| This proposal | asyncio | Mojo::Reactor | IO::Async::Loop | AnyEvent |
|---|---|---|---|---|
| `watch_time` | `call_later` | `timer` | `watch_time` | `AE::timer` |
| `watch_io` | `add_reader`, `add_writer` | `io`, `watch` | `watch_io` | `AE::io` |
| `watch_signal` | `add_signal_handler` | none | `watch_signal` | `AE::signal` |
| `call_soon` | `call_soon` | `next_tick` | `later` | `AE::postpone` |
| `run_once` | none | `one_tick` | `loop_once` | none |
| `run`, `stop` | `run_forever`, `stop` | `start`, `stop` | `run`, `stop` | condvar |

(The asyncio and Mojo::Reactor columns were checked against installed source. IO::Async and AnyEvent are not installed here and are from memory.)

The four operations correspond to asyncio's `sock_recv`, `sock_sendall`, `sock_accept` and `sock_connect`, and to `Future::IO`'s `read`, `write`, `accept` and `connect`. The Perl loops in the table have no equivalent at loop level; they offer stream classes built on readiness.

### Portability

Perl runs on platforms that differ widely in what the operating system offers, so each layer states what it needs.

**Syntax and future layers need nothing from the platform.** Suspension copies the invocation's own slice of the interpreter stacks. It does not switch C stacks, and uses no `ucontext`, assembly or threads, which is what makes Coro hard to port. It must work in miniperl and on builds without sockets, `fork` or threads. The bounded C stack rule above matters on platforms and threads with small stacks.

**The default loop needs only four-argument `select` and a clock.**

| Capability | Requirement | Where it is limited |
|---|---|---|
| Timers, `call_soon` | `select` used as a sleep, or `sleep` | One-second resolution if `select` is unavailable (VMS built without sockets, `perlvms`). |
| Operations and readiness on sockets | `select` | Works wherever sockets exist. |
| Operations on pipes and terminals | `select` on non-sockets | Not with the default backend on Win32, VMS or RISC OS (`perlport`, entry for `select`). The operation fails with a documented exception. A native backend can supply them. |
| Operations on regular files | none | `select` always reports files as ready, so with the default backend these run at once and may block. |
| Signals | `%SIG` | Win32 has few real signals; `kill` and `alarm` are emulated (`perlport`). |
| Monotonic time | `clock_gettime(CLOCK_MONOTONIC)` | Falls back to wall-clock time. |

The loop does not depend on `poll` (`d_poll` is undefined on Win32 and Plan 9, and `IO::Poll` already emulates it with `select`, `dist/IO/poll.h:23`), nor on `fork`, `fcntl` (not implemented on Win32), `sigaction` or threads. It may use `poll` internally where present to avoid `FD_SETSIZE` limits, with identical behaviour.

Scalable or platform-specific backends (epoll, kqueue, io_uring, Windows completion ports) plug in through the backend interface without any change to user code. Because user code calls operations, a completion-based backend is a full replacement. `asyncio` has the same split between its selector and proactor loops.

One limit applies to any Windows backend. Completion ports need handles opened for overlapped I/O, and Perl's Win32 layer never asks for that: `FILE_FLAG_OVERLAPPED` does not occur anywhere in `win32/`. Handles from `open` would need a thread pool or a different way of being opened. A completion-based backend does not by itself make pipes work on Windows. (From the source and the Win32 documentation; not tested.)

**Interpreter cloning must be defined**, because `fork` on Win32 is emulated by cloning the interpreter (`perlfork`). Proposed rule: in a cloned interpreter, every pending future is cancelled, suspended invocations are discarded, and the loop starts empty.

### Diagnostics

New compile-time errors:

* `await is only valid inside an async sub`
* `Can't await inside a %s block`, for `sort`, `map`, `grep`, `any`, `all`, `defer`, `finally`
* `%s can't be an async sub`, and `async sub can't have the :%s attribute`

New runtime errors:

* `Can't await a non-awaitable value`
* `Can't await with an active local`
* `Can't "%s" out of an async sub`
* `async::run called while the loop is running`
* `async::run: nothing left to wait for`
* `A %s is already pending on this handle`
* `Readiness is not available for this handle`

New warnings:

* `Unhandled failure in async sub %s: %s` (category `async`, on by default)
* `Ambiguous use of async resolved as keyword` (category `ambiguous`), when a sub named `async` is visible

## Backwards Compatibility

The keywords are behind a lexical feature, so no existing program changes meaning.

**`threads` and `Coro` export a sub named `async`.** `threads` exports `async (&;@)` (`dist/threads/lib/threads.pm:42,113`), used as `async { ... }`. Making `async` a keyword only before `sub` or `method` keeps that working under the feature. One collision remains: `async sub { ... }` is valid thread-creation syntax today. Under the feature it means an anonymous async sub, and the `ambiguous` warning fires. This matters at the point the feature joins a version bundle. `await` has no known conflict.

A weak keyword, which an imported sub overrides (`yyl_secondclass_keyword`, `toke.c:6335`), would be worse: after `use threads`, `async sub { ... }` would silently start a thread.

**Static tooling.** PPI and anything else that does not know the feature will see `async` as a bareword before `sub`. This is already the case for code using `Future::AsyncAwait`.

**`B::Deparse`, `B::Concise`, `Opcode`.** The new ops need deparse support and a decision on which `Opcode` tag they belong to, so that `Safe` compartments behave sensibly.

**Profilers, coverage and the debugger.** `Devel::NYTProf`, `Devel::Cover` and `perl5db.pl` assume a sub is entered once and left once. An async sub is left at each suspension and re-entered at each resume, and the resume does not go through `DB::sub`. Inclusive times and stack depth need defined behaviour.

**Stack traces.** After a resume, `caller` and `Carp` show the loop, not the logical caller. This is the same in JavaScript and was the same in Python until call-graph introspection was added in 3.14.

**Earlier perls.** A `Feature::Compat::Async` module is feasible in the style of `Feature::Compat::Try`: on older perls, `Future::AsyncAwait` with its `future_class` option pointing at a pure-Perl backport of `async::future`, and the loop as a pure-Perl module. The `await` precedence difference noted under Open Issues is the main obstacle to exact emulation.

## Security Implications

* **Interleaving.** Any `await` is a point where other code runs. State checked before an `await` may be stale after it. This is new for Perl code that has always assumed a sub runs to completion.
* **Unbounded concurrency.** Eager execution makes it easy to start one operation per input item. Nothing in this proposal limits that; a server must apply its own bound.
* **Blocking calls.** One `sleep` or blocking read stalls every connection in the process, which turns a slow peer into denial of service.
* **Watchers on closed handles.** A descriptor number closed and reused while still watched delivers events for the wrong handle. Watchers should hold a reference to the handle.
* **Signals.** The loop takes over `%SIG` entries while watching; code that also sets them will conflict.
* **`Safe`.** See the `Opcode` point above.
* Taint is carried by the values and is unaffected by passing through a future.

## Examples

Concurrent work. The two jobs overlap, so this takes two seconds, not three.

```perl
use v5.42;
use feature 'async';
no warnings 'experimental::async';

async sub job ($name, $seconds) {
    await async::sleep($seconds);
    return "$name done";
}

async sub main {
    my @results = await async::gather(job('a', 2), job('b', 1));
    say for @results;
}

async::run(main());
```

A timeout, handled as an ordinary exception.

```perl
async sub fetch_or_default ($url) {
    try {
        return await async::timeout(5, fetch($url));
    }
    catch ($e) {
        die $e unless $e isa async::error && $e->is_timeout;
        return 'default';
    }
}
```

Cleanup that also runs on cancellation.

```perl
use feature 'defer';

async sub with_lock ($path, $work) {
    my $lock = acquire($path);
    defer { release($lock) }
    return await $work->();
}
```

Wrapping a callback API (the resolver here is hypothetical). This is the whole bridge between callback code and `await`.

```perl
sub lookup ($resolver, $name) {
    my $f  = async::future->new;
    my $id = $resolver->query($name, sub ($err, @addrs) {
        $err ? $f->fail($err) : $f->done(@addrs);
    });
    $f->on_cancel(sub { $resolver->abort($id) });
    return $f;
}
```

An echo server with core alone. `serve` is called without `await`, so each client runs concurrently; this is the eager model at work. The same code runs unchanged on a reactor or a proactor backend.

```perl
async sub serve ($client) {
    while (length(my $data = await async::read($client, 65536))) {
        await async::write($client, $data);
    }
}

async sub listener ($server) {
    while (1) {
        my $client = await async::accept($server);
        serve($client);
    }
}
```

Porting from `Future::AsyncAwait` is mechanical: `use Future::AsyncAwait` becomes `use feature 'async'`, and `Future->done`, `->get` and `Future::IO->sleep` become `return`, `async::run` and `async::sleep`. Awaited `Future` and `Mojo::Promise` objects keep working through the protocol.

## Prototype Implementation

There is no core branch. Feasibility rests on existing CPAN code.

* `Future::AsyncAwait` implements suspension and resumption of a running sub on unmodified perls back to 5.16, with the eager and cancellation semantics specified here.
* `Mojo::Reactor::Poll` and IO::Async's select loop show that the default loop is a few hundred lines of Perl on `select` or `poll`.
* `Future::IO` is prior art for an operation-level interface with pluggable backends. Its backends provide `poll`, `sleep`, `sysread`, `syswrite` and `waitpid` (from its documentation).
* A useful next step is a CPAN prototype of `async::future` and the `async::` functions on top of `Future::AsyncAwait`'s `future_class` option. That would let the API be tried before any core work.

Where a core implementation touches blead:

* `regen/feature.pl`, `regen/keywords.pl`: the feature and two keywords.
* `toke.c`: `async` lookahead; `async` after `my`/`state`/`our` in `yyl_my` (`toke.c:7849`).
* `perly.y`: the sub and method rules (`bare_statement_sub_signature`, the `KW_SUB_anon` and `KW_METHOD_anon` terms).
* `cv.h`: a `CVf_IsASYNC` flag. Flags are used up to `0x400000` (`cv.h:186`), so bits are free.
* `regen/opcodes` and a `pp_await`. Wrapping the async body in its own enter/leave ops, as `try` does with `CXt_EVAL|CXp_TRY` (`cop.h:1208`), keeps `pp_leavesub` and the normal call path untouched.
* Suspension has to handle each context type (14 `CXt_` values, `cop.h:1174-1195`) and each savestack entry type (61 `SAVEt_` values in `scope_types.h`). The initial restrictions follow from where state lives. `foreach` keeps the saved iteration variable in the context frame (`itersave`, `cop.h:980`), so it is easy. `map` and `grep` localise `$_` on the savestack (`SAVE_DEFSV`, `pp_ctl.c:1069`). `sort` runs its block in a nested run loop (`push_stackinfo(PERLSI_SORT)`, `pp_sort.c:941`), so there is a C frame between the `await` and the sub. `defer` blocks run during unwinding and already forbid leaving (`pp_ctl.c:3117`).
* The `async::` functions can be loaded on first use, as `%!` and `%+` load their modules (`require_tie_mod`, `gv.c:1513`).

## Future Scope

* `await` inside `map`, `grep`, `any`, `all`, and inside `defer` and `finally`. The last is the important one, because it allows asynchronous cleanup.
* `local` across `await`, together with invocation-local storage that follows the logical call chain, as Python's `contextvars` do. Plain save-and-restore of `local` would not be visible to an awaited callee after its first suspension, so the two should be designed together.
* Top-level `await` in the main program, as `Future::AsyncAwait` allows.
* Asynchronous iteration and generators.
* Datagram operations (`recv`, `send`). Until then, datagram sockets use `readable` and `writable`.
* Truly asynchronous file I/O, which needs a completion-based backend or a thread pool.
* Streams, TLS, DNS, subprocesses and child-process watching.
* Locks, semaphores, queues and task groups. All can be written in Perl on top of this proposal.
* Lexical import of the `async::` functions under non-conflicting names.
* Logical stack traces across `await`.
* Subclassing `async::future`.

## Rejected Ideas

* **Lazy coroutines and Tasks, as in Python.** See Rationale.
* **Stackful coroutines or green threads, as in Coro.** They need C stack switching, which is not portable, and they change the rule that a sub runs without interruption unless it says `await`.
* **Making blocking builtins asynchronous inside async subs.** This would change the meaning of existing code and cannot reach I/O done inside XS modules.
* **Cancellation as an exception.** See Rationale.
* **Adopting CPAN `Future` or a Promises/A+ class.** See Rationale.
* **A full asyncio-style standard library.** Too large to agree on or to port, and not needed for unification.
* **Syntax only, with no loop.** This is the status quo with `Future::AsyncAwait`, and leaves every library choosing a loop.
* **`sub foo :async { ... }`.** An attribute would avoid the `threads` conflict, but every other language and all existing Perl code write `async sub`, and it reads poorly with `method`.
* **`async` as a weak keyword.** See Backwards Compatibility.
* **`await` accepting plain values, as in JavaScript.** Being strict catches mistakes such as awaiting a sub reference, and can be relaxed later.
* **Readiness as the only I/O interface.** This was the first version of this draft. It matches every existing Perl loop but excludes completion-based backends. See Rationale.
* **Operations only, with no readiness.** C libraries that expose a descriptor, and existing TLS code, could not be integrated.
* **Completing futures through the loop, as Python and JavaScript do.** It would make the syntax layer depend on the core loop being the one that is running, which breaks incremental adoption.

## Open Issues

* **`await` precedence.** `Future::AsyncAwait` parses a wider operand: there, `await $f || 7` is `await($f || 7)` (verified by experiment). Named unary precedence is consistent with the rest of Perl but is a porting difference.
* **Names.** `async::` as the namespace and `async::future` as the class. `async` and `asyncio` are unused on CPAN; `Async` is taken. `gather`, `race`, `readable` and `writable` are provisional. `read`, `write`, `accept` and `connect` share names with builtins, which is why they are never exported.
* **Exception objects.** Core has no exception classes. `async::error` is the minimum needed to tell a timeout from other failures and should follow whatever core adopts.
* **`fork` and threads.** A real `fork` gives the child a copy of all watchers. A reset operation may be needed, as `Mojo::IOLoop->reset` provides. The cloning rule under Portability needs review by someone who knows `perl_clone`.
* **Which backend core ships.** The interface allows a reactor or a proactor. This draft ships a `select` reactor because it is small and runs on every platform. Whether core should also ship a completion-based backend, for Windows in particular, is open.
* **Windows handles.** See the limit under Portability. Pipes and consoles on Windows need either a thread pool or handles opened for overlapped I/O, whichever backend is used.
* **Cancelling an operation in flight.** The rule that a cancelled read or accept loses nothing gives completion-based backends a buffering duty. It needs review by someone who has written one.
* **One pending operation per direction per handle.** Simple to specify, but it rules out queued writes; callers must serialise them.
* **Arity errors.** They throw synchronously, following `Future::AsyncAwait`. JavaScript would fail the future instead.
* **Scalar-context `await`.** Returning the first value follows existing practice but is a new rule for Perl.
* **Loading.** Whether `async::` functions are always available or need `use async`.

## Copyright

Copyright (C) 2026, Sebastian Riedel.

This document and code and documentation within it may be used, redistributed and/or modified under the same terms as Perl itself.

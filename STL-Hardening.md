# Terminology

* CDL is `_CONTAINER_DEBUG_LEVEL`.
  + This was an earlier attempt at something resembling hardening which was never formally designed, and which was never adopted in practice. It is not enabled by default.
* IDL is [`_ITERATOR_DEBUG_LEVEL`](https://learn.microsoft.com/en-us/cpp/standard-library/iterator-debug-level?view=msvc-170).
  + Release mode defaults to IDL=0 (no checking).
  + Debug mode defaults to IDL=2 (exhaustive correctness checking, extremely expensive).
  + Attempting to enable IDL=2 in release mode is flatly forbidden with a hard `#error`.
  + Release mode IDL=1 (formerly known as `_SECURE_SCL` in VS 2005/2008) was the first attempt at something resembling a security-hardened mode. This is an ABI-breaking option, changing the representations of containers and iterators, and introduces dynamic memory allocations. It is quite expensive (2x perf penalty in the worst case), which users rejected. IDL=1 remains technically supported, but it is never enabled by default, virtually no users are aware of it, and we strongly discourage its use. It will be eliminated when we can break ABI in vNext.

# Plan

* Review:
  + [x] [P3471R1](https://isocpp.org/files/papers/P3471R1.html) Standard Library Hardening
  + [x] Existing CDL checks
  + [ ] [libc++'s hardening modes](https://libcxx.llvm.org/Hardening.html)
* [ ] Design a consistent policy for what should be hardened
* [ ] Bonus: In addition to `vector` and `string`, should `unique_ptr`, `shared_ptr`, and `function` destructors set their state to null, to defend against use-after-frees? What about `optional` - it should be set to empty, and possibly scribble over the storage?
  + Should we instead use a bogus sentinel value, like pointer values forbidden by the x64 ISA, instead of trying to make dtors idempotent?
    - Could be a selectable mode.
  + Comment product code clearly.
  + Update `VSO_0000000_wcfb01_idempotent_container_destructors` accordingly.
  + Does the optimizer skip such assignments?
  + Consider adding an optimized configuration to the test.
* [x] Design how this will be controlled, and its defaults
* [ ] Design a termination mechanism:
  + Is CDL's termination mechanism ideal?
  + Should violations terminate the program differently?
  + Should it be customizable?
  + Some users may slightly prefer `abort` so `SIGABRT` can be intercepted, but this is not absolutely necessary; others prefer fastfail
* [ ] With a design, make the code changes (should be the easy part as 90% of the work is already present)
* [ ] Optimizations to mitigate perf impact, once we have examples of where the perf impact will be
  + Loop in the compiler back-end
  + Should we use `[[unlikely]]`?
  + Additional library changes may also be necessary

# How does `_STL_VERIFY` work?

```cpp
_STL_VERIFY(cond, mesg);
```

When `cond` is `false`, calls:

```cpp
_STL_REPORT_ERROR(mesg);
```

That calls, in sequence:

```cpp
_RPTF0(_CRT_ASSERT, mesg);
_STL_CRT_SECURE_INVALID_PARAMETER(mesg);
```

In release mode, `_RPTF0` has no effect. In debug mode (`defined(_DEBUG)`), `_RPTF0` calls `_CrtDbgReport` (to emit a CRT assertion). If the user selects Retry, this calls `_CrtDbgBreak`. If the user selects Abort, this immediately aborts. This is hookable via `_CrtSetReportHook2` and `_CrtSetReportHook`.

Then, for `_STL_CRT_SECURE_INVALID_PARAMETER`:

* This is entirely replaceable if the user has already defined `_STL_CRT_SECURE_INVALID_PARAMETER`. Otherwise,
* If `_STL_CALL_ABORT_INSTEAD_OF_INVALID_PARAMETER` is defined, we call `::abort()`. (This was added for the STL's test harness.)
* Otherwise in debug mode (`defined(_DEBUG)`), we directly call the CRT `_invalid_parameter` (as a codegen optimization to avoid emitting unused long strings for function names).
* Otherwise in release mode, we call `_CRT_SECURE_INVALID_PARAMETER`.

For `_CRT_SECURE_INVALID_PARAMETER`:

* This is entirely replaceable if the user has already defined `_CRT_SECURE_INVALID_PARAMETER`.
* For release mode, this calls `_invalid_parameter_noinfo_noreturn`, which cannot return. It has a comment saying:

```cpp
// By default, _CRT_SECURE_INVALID_PARAMETER in retail invokes
// _invalid_parameter_noinfo_noreturn(), which is marked
// __declspec(noreturn) and does not return control to the application.
// Even if _set_invalid_parameter_handler() is used to set a new invalid
// parameter handler which does return control to the application,
// _invalid_parameter_noinfo_noreturn() will terminate the application
// and invoke Watson. You can overwrite the definition of
// _CRT_SECURE_INVALID_PARAMETER if you need.
//
// _CRT_SECURE_INVALID_PARAMETER is used in the Standard C++ Libraries
// and the SafeInt library.
```

Indeed, `_invalid_parameter_noinfo_noreturn` calls `_invalid_parameter` followed by `_invoke_watson`.

`_invoke_watson` prefers to `__fastfail(FAST_FAIL_INVALID_ARG)` when available (Win8+), otherwise it calls `TerminateProcess`.

# Optimization issues

* [VSO-1556181](https://devdiv.visualstudio.com/DevDiv/_workitems/edit/1556181) `gsl::span` CQ deficiency: predicate inference weakness #1
* [VSO-1556194](https://devdiv.visualstudio.com/DevDiv/_workitems/edit/1556194) `gsl::span` CQ deficiency: useless multibyte copy
* [VSO-1556195](https://devdiv.visualstudio.com/DevDiv/_workitems/edit/1556195) `gsl::span` CQ deficiency: predicate inference weakness #2

# Reference

* [#5090](https://github.com/microsoft/STL/issues/5090) "Implement a hardened mode"

-----

# [P3471R1](https://isocpp.org/files/papers/P3471R1.html) Standard Library Hardening

Stephan's highlights:

> Hardening needs to be lightweight enough to be used in production environments. In our experience, a debug-only approach is not sufficient to really move the needle security-wise. Thus, the goal is to identify the minimal set of checks that would deliver the most value to users while requiring minimal overhead, with a particular focus on memory safety as a major source of security vulnerabilities. Checking *all* preconditions in the library is an explicit non-goal, and would be impossible for many semantic requirements anyway.

> To reiterate the last point, an important design principle is that hardening needs to be lightweight enough for production use by a wide variety of real-world programs. In our experience in libc++, a small set of checks that is widely used delivers far more value than a more extensive set of checks that is only enabled by select few users. Thankfully, many of the most valuable checks, such as checking for out-of-bounds access in standard containers, also happen to be relatively cheap.

> In the initial proposal, we decide to focus on hardened preconditions that prevent out-of-bounds memory access, i.e., compromise the memory safety of the program. These are some of the most valuable for the user since they help prevent potential security vulnerabilities; many of them are also relatively cheap to implement. More hardened preconditions can potentially be added in the future, but the intent is for their number to be limited to keep hardening viable for production use. Specifically, the proposal is to add hardened preconditions to:

> * Accessors of sequence containers, `std::span`, `std::mdspan`, `std::string`, `std::string_view` and other similar classes that might attempt to access non-existent elements (e.g. `back()` on an empty container or `operator[]` with an invalid index).
> * Modifiers of sequence containers and string classes that assume the container to be non-empty (e.g. `pop_back()`).
> * Accessors of `optional` and `expected` that expect the object to be non-empty.

> In our experience, hardening all of these operations is trivial to implement and provides significant security value.

# Control Macros

## Coarse-Grained

The coarse-grained macro defaults to `1` (enabled). Users can opt-out by defining it to `0` (disabled):

* `_MSVC_STL_HARDENING`

## Fine-Grained

The fine-grained macros provide per-class control, and default to the value of the coarse-grained macro. Coarse-grained `1` + fine-grained `0` allows targeted opt-out for specific classes causing performance issues. Coarse-grained `0` + fine-grained `1` allows targeted opt-in for gradual adoption.

* `_MSVC_STL_HARDENING_VECTOR`
* `_MSVC_STL_HARDENING_DEQUE`
* `_MSVC_STL_HARDENING_LIST`
* `_MSVC_STL_HARDENING_FORWARD_LIST`
* `_MSVC_STL_HARDENING_ARRAY`
* `_MSVC_STL_HARDENING_BASIC_STRING`
* `_MSVC_STL_HARDENING_BASIC_STRING_VIEW`
* `_MSVC_STL_HARDENING_SPAN`
* `_MSVC_STL_HARDENING_MDSPAN`
* `_MSVC_STL_HARDENING_OPTIONAL`
* `_MSVC_STL_HARDENING_EXPECTED`
* `_MSVC_STL_HARDENING_RANGES_VIEW_INTERFACE`
* `_MSVC_STL_HARDENING_VALARRAY`

## Rationale

We've successfully used coarse-grained + fine-grained macros for deprecation warnings. They're simple to explain to users (only the coarse-grained macro needs to be initially mentioned), provide as much control to users as they desire, and have very little maintenance burden. Importantly, they don't lead to a combinatoric explosion of mode complexity - all hardening checks are independent, so the ability to enable arbitrary subsets of checks doesn't increase testing burden.

There are three possibilities for the default setting:

* Disabled-by-default (i.e. opt-in) would lead to the least security improvement. *Nobody discovers optional modes.* This would be adopted internally, but by <1% of external users. It would lead to the least performance complaints but would not reduce the amount of optimizer work needed. It could actually make optimizer issues harder to discover, with less usage.
* Controlled by some other setting, e.g. implied by [`/sdl`](https://learn.microsoft.com/en-us/cpp/build/reference/sdl-enable-additional-security-checks?view=msvc-170).
* Enabled-by-default (i.e. opt-out) would lead to the most security improvement. Some users will encounter performance issues, but a quick search will lead them to the opt-out macro, and the optimizer team will receive valuable reports to investigate.

Stephan believes that if we're serious about doing this, if security is the company's top priority, then STL Hardening needs to be enabled by default. There is the risk of a counterproductive backlash, but:

* We've learned from `_SECURE_SCL`'s mistakes and the perf impact will be far less, even before the optimizer team can address issues.
* Range-based for-loops (which did not exist in the 2005-2008 timeframe) and range-based algorithms sidestep the cost of `operator[]` checking.
* Being ABI-independent means that code can easily opt-out.

# Audit of CDL checks

As of 2024-12-09. We haven't added new CDL checks since then.

## Sequence containers

Class          | Member       | Notes
---------------|--------------|------
`vector`       | `operator[]` | :white_check_mark: P3471R1's proposed wording
`vector`       | `front`      | :white_check_mark: P3471R1's design
`vector`       | `back`       | :white_check_mark: P3471R1's design
`vector`       | `pop_back`   | :white_check_mark: P3471R1's design
`vector<bool>` | `operator[]` | :white_check_mark: P3471R1's proposed wording
`vector<bool>` | `front`      | :white_check_mark: P3471R1's design
`vector<bool>` | `back`       | :white_check_mark: P3471R1's design
`vector<bool>` | `pop_back`   | :white_check_mark: P3471R1's design<br>:warning: Missing from CDL!
`deque`        | `operator[]` | :white_check_mark: P3471R1's proposed wording
`deque`        | `front`      | :white_check_mark: P3471R1's design
`deque`        | `back`       | :white_check_mark: P3471R1's design
`deque`        | `pop_front`  | :white_check_mark: P3471R1's design<br>:warning: Missing from CDL!
`deque`        | `pop_back`   | :white_check_mark: P3471R1's design<br>:warning: Missing from CDL!
`list`         | `front`      | :white_check_mark: P3471R1's design
`list`         | `back`       | :white_check_mark: P3471R1's design
`list`         | `pop_front`  | :white_check_mark: P3471R1's design
`list`         | `pop_back`   | :white_check_mark: P3471R1's design
`forward_list` | `front`      | :white_check_mark: P3471R1's design
`forward_list` | `pop_front`  | :white_check_mark: P3471R1's design<br>:warning: Missing from CDL!
`array`        | `operator[]` | :white_check_mark: P3471R1's proposed wording
`array<T, 0>`  | `operator[]` | :white_check_mark: P3471R1's proposed wording
`array<T, 0>`  | `front`      | :white_check_mark: P3471R1's design
`array<T, 0>`  | `back`       | :white_check_mark: P3471R1's design

## Strings

Class               | Member                    | Notes
--------------------|---------------------------|------
`basic_string`      | `operator[]`              | :white_check_mark: P3471R1's proposed wording
`basic_string`      | `front`                   | :white_check_mark: P3471R1's design
`basic_string`      | `back`                    | :white_check_mark: P3471R1's design
`basic_string`      | `resize_and_overwrite`    | :x: Should be excluded - not hardened by libc++, difficult to mess up the operation's returned size
`basic_string`      | `pop_back`                | :white_check_mark: P3471R1's design<br>:warning: Missing from CDL!
`basic_string_view` | `basic_string_view(P, N)` | :x: Should be excluded - checking for (null, non-zero) is not critical
`basic_string_view` | `operator[]`              | :white_check_mark: P3471R1's proposed wording
`basic_string_view` | `front`                   | :white_check_mark: P3471R1's design
`basic_string_view` | `back`                    | :white_check_mark: P3471R1's design
`basic_string_view` | `remove_prefix`           | :white_check_mark: Morally equivalent to `pop_front`
`basic_string_view` | `remove_suffix`           | :white_check_mark: Morally equivalent to `pop_back`

## Spans

Class    | Member          | Notes
---------|-----------------|------
`span`   | `span(ARGS)`    | :white_check_mark: Limited to spans with static extents, verifying valid construction is important to verify that elements actually exist
`span`   | `first`         | :white_check_mark: Similar to `pop_back`
`span`   | `last`          | :white_check_mark: Similar to `pop_front`
`span`   | `subspan`       | :white_check_mark: Similar to `pop_front` and `pop_back`
`span`   | `size_bytes`    | :x: Should be excluded - `size` would have to be extremely bogus for `size_bytes` to overflow, i.e. the `span` is already doomed
`span`   | `operator[]`    | :white_check_mark: P3471R1's proposed wording
`span`   | `front`         | :white_check_mark: P3471R1's design
`span`   | `back`          | :white_check_mark: P3471R1's design
`mdspan` | `static_extent` | :x: Should be excluded - not checking all library preconditions
`mdspan` | `mdspan(OTHER)` | :x: Should be excluded - not checking all library preconditions
`mdspan` | `operator[]`    | :white_check_mark: P3471R1's design
`mdspan` | `size`          | :x: Should be excluded - checking for a pathological overflow case

## `optional` and `expected`

Class               | Member       | Notes
--------------------|--------------|------
`optional`          | `operator*`  | :white_check_mark: P3471R1's proposed wording
`optional`          | `operator->` | :white_check_mark: P3471R1's proposed wording
`expected<T, E>`    | `operator->` | :white_check_mark: P3471R1's proposed wording
`expected<T, E>`    | `operator*`  | :white_check_mark: P3471R1's proposed wording
`expected<T, E>`    | `error`      | :white_check_mark: Logically follows from P3471R1's design
`expected<void, E>` | `operator*`  | :white_check_mark: Precondition with no behavior; when `has_value()` is `false`, then an operation has failed
`expected<void, E>` | `error`      | :white_check_mark: Logically follows from P3471R1's design

## Ranges

Class                    | Member              | Notes
-------------------------|---------------------|------
`ranges::view_interface` | `operator[]`        | :white_check_mark: P3471R1's design
`ranges::view_interface` | `front`             | :white_check_mark: P3471R1's design
`ranges::view_interface` | `back`              | :white_check_mark: P3471R1's design
`iota_view`              | `iota_view(ARGS)`   | :x: Should be excluded - not checking all library preconditions
`repeat_view::iterator`  | `operator++`        | :x: Should be excluded - not checking all library preconditions
`repeat_view::iterator`  | `operator--`        | :x: Should be excluded - not checking all library preconditions
`repeat_view::iterator`  | `operator+=`        | :x: Should be excluded - not checking all library preconditions
`repeat_view::iterator`  | `operator-=`        | :x: Should be excluded - not checking all library preconditions
`repeat_view`            | `repeat_view(ARGS)` | :x: Should be excluded - not checking all library preconditions
`filter_view`            | `pred`              | :x: Should be excluded - not checking all library preconditions
`filter_view`            | `begin`             | :x: Should be excluded - not checking all library preconditions
`take_view`              | `take_view(ARGS)`   | :x: Should be excluded - not checking all library preconditions
`take_while_view`        | `pred`              | :x: Should be excluded - not checking all library preconditions
`take_while_view`        | `end`               | :x: Should be excluded - not checking all library preconditions
`drop_view`              | `drop_view(ARGS)`   | :x: Should be excluded - not checking all library preconditions
`drop_while_view`        | `pred`              | :x: Should be excluded - not checking all library preconditions
`drop_while_view`        | `begin`             | :x: Should be excluded - not checking all library preconditions
`views::counted`         | `operator()`        | :x: Should be excluded - not checking all library preconditions
`chunk_view`             | `chunk_view(ARGS)`  | :x: Should be excluded - not checking all library preconditions
`slide_view`             | `slide_view(ARGS)`  | :x: Should be excluded - not checking all library preconditions
`chunk_by_view`          | `pred`              | :x: Should be excluded - not checking all library preconditions
`chunk_by_view`          | `begin`             | :x: Should be excluded - not checking all library preconditions
`stride_view`            | `stride_view(ARGS)` | :x: Should be excluded - not checking all library preconditions
`cartesian_product_view` | `size`              | :x: Should be excluded - not checking all library preconditions

## `generator`

Class                 | Member       | Notes
----------------------|--------------|------
`generator::iterator` | `operator*`  | :x: Should be excluded - not checking all library preconditions
`generator::iterator` | `operator++` | :x: Should be excluded - not checking all library preconditions
`generator`           | `begin`      | :x: Should be excluded - not checking all library preconditions

## `valarray`

Class      | Member        | Notes
-----------|---------------|------
`valarray` | `operator[]`  | :white_check_mark: P3471R1's design
`valarray` | 28 binary ops | :x: Should be excluded - checking that the `valarray`s are the same size is not relevant for memory safety, as long as `operator[]` is hardened

## `mdspan` support types

Class                    | Member          | Notes
-------------------------|-----------------|------
`extents`                | `extents(ARGS)` | :x: Should be excluded - not checking all library preconditions
`extents`                | `static_extent` | :x: Should be excluded - not checking all library preconditions
`extents`                | `extent`        | :x: Should be excluded - not checking all library preconditions
`layout_left::mapping`   | `mapping(ARGS)` | :x: Should be excluded - not checking all library preconditions
`layout_left::mapping`   | `stride`        | :x: Should be excluded - not checking all library preconditions
`layout_left::mapping`   | `operator()`    | :x: Should be excluded - not checking all library preconditions
`layout_right::mapping`  | `mapping(ARGS)` | :x: Should be excluded - not checking all library preconditions
`layout_right::mapping`  | `stride`        | :x: Should be excluded - not checking all library preconditions
`layout_right::mapping`  | `operator()`    | :x: Should be excluded - not checking all library preconditions
`layout_stride::mapping` | `mapping(ARGS)` | :x: Should be excluded - not checking all library preconditions
`layout_stride::mapping` | `stride`        | :x: Should be excluded - not checking all library preconditions
`layout_stride::mapping` | `operator()`    | :x: Should be excluded - not checking all library preconditions

## Other types

Class                | Member             | Notes
---------------------|--------------------|------
`condition_variable` | `wait_until(ARGS)` | :x: Should be excluded - not relevant for memory safety

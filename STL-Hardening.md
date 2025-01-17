# Plan

* Review:
  + [x] [P3471R1](https://isocpp.org/files/papers/P3471R1.html) Standard Library Hardening
  + [x] Existing CDL checks (below)
  + [ ] [libc++'s hardening modes](https://libcxx.llvm.org/Hardening.html)
* [ ] Design a consistent policy for what should be hardened
* [ ] Design how this will be controlled, and its defaults
  + Opt-in means virtually no users will benefit, but has the least performance requirements
  + Implied-by-`/sdl` means some users will benefit automatically
  + Opt-out means all users will benefit automatically, but has the most stringent performance requirements
* [ ] Design a termination mechanism:
  + Is CDL's termination mechanism ideal?
  + Should violations terminate the program differently?
  + Should it be customizable?
* [ ] With a design, make the code changes (should be the easy part as 90% of the work is already present)
* [ ] Optimizations to mitigate perf impact, once we have examples of where the perf impact will be
  + Loop in the compiler back-end
  + Should we use `[[unlikely]]`?
  + Additional library changes may also be necessary

# Audit of CDL checks (as of 2024-12-09)

## Sequence containers

* `vector`
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
  + `pop_back`
    - :white_check_mark: P3471R1's design
* `vector<bool>`
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
  + `pop_back`
    - :white_check_mark: P3471R1's design
    - :warning: Missing from CDL!
* `deque`
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
  + `pop_front`
    - :white_check_mark: P3471R1's design
    - :warning: Missing from CDL!
  + `pop_back`
    - :white_check_mark: P3471R1's design
    - :warning: Missing from CDL!
* `list`
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
  + `pop_front`
    - :white_check_mark: P3471R1's design
  + `pop_back`
    - :white_check_mark: P3471R1's design
* `forward_list`
  + `front`
    - :white_check_mark: P3471R1's design
  + `pop_front`
    - :white_check_mark: P3471R1's design
    - :warning: Missing from CDL!
* `array`
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
* `array<T, 0>`
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design

## Strings

* `basic_string`
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
  + `resize_and_overwrite`
    - :x: Should be excluded - not hardened by libc++, difficult to mess up the operation's returned size
  + `pop_back`
    - :white_check_mark: P3471R1's design
    - :warning: Missing from CDL!
* `basic_string_view`
  + `basic_string_view(const_pointer, size_type)`
    - :x: Should be excluded - checking for (null, non-zero) is not critical
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
  + `remove_prefix`
    - :white_check_mark: Morally equivalent to `pop_front`
  + `remove_suffix`
    - :white_check_mark: Morally equivalent to `pop_back`

## Spans

* `span`
  + `span(It, size_type)`
    - :white_check_mark: Limited to spans with static extents, verifying valid construction is important to verify that elements actually exist
  + `span(It, End)`
    - :white_check_mark: Limited to spans with static extents, verifying valid construction is important to verify that elements actually exist
  + `span(R&&)`
    - :white_check_mark: Limited to spans with static extents, verifying valid construction is important to verify that elements actually exist
  + `span(const span<OtherElementType, OtherExtent>&)`
    - :white_check_mark: Limited to spans with static extents, verifying valid construction is important to verify that elements actually exist
  + `first`
    - :white_check_mark: Similar to `pop_back`
  + `last`
    - :white_check_mark: Similar to `pop_front`
  + `subspan`
    - :white_check_mark: Similar to `pop_front` and `pop_back`
  + `size_bytes`
    - :x: Should be excluded - `size` would have to be extremely bogus for `size_bytes` to overflow, i.e. the `span` is already doomed
  + `operator[]`
    - :white_check_mark: P3471R1's proposed wording
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
* `mdspan`
  + `static_extent`
    - :x: Should be excluded - not checking all library preconditions
  + `mdspan(const mdspan<OtherElementType, OtherExtents, OtherLayoutPolicy, OtherAccessor>&)`
    - :x: Should be excluded - not checking all library preconditions
  + `operator[]`
    - :white_check_mark: P3471R1's design
  + `size`
    - :x: Should be excluded - checking for a pathological overflow case

## `optional` and `expected`

* `optional`
  + `operator*`
    - :white_check_mark: P3471R1's proposed wording
  + `operator->`
    - :white_check_mark: P3471R1's proposed wording
* `expected<T, E>`
  + `operator->`
    - :white_check_mark: P3471R1's proposed wording
  + `operator*`
    - :white_check_mark: P3471R1's proposed wording
  + `error`
    - :white_check_mark: Logically follows from P3471R1's design
* `expected<void, E>`
  + `operator*`
    - :white_check_mark: An interesting case, as this is a precondition with no behavior, but hardening seems justified, as when `has_value()` is `false`, then an operation has failed
  + `error`
    - :white_check_mark: Logically follows from P3471R1's design

## Ranges

* `ranges::view_interface`
  + `operator[]`
    - :white_check_mark: P3471R1's design
  + `front`
    - :white_check_mark: P3471R1's design
  + `back`
    - :white_check_mark: P3471R1's design
* `iota_view`
  + `iota_view(W)`
    - :x: Should be excluded - not checking all library preconditions
  + `iota_view(type_identity_t<W>, type_identity_t<Bound>)`
    - :x: Should be excluded - not checking all library preconditions
  + `iota_view(Iter, Sent)`
    - :x: Should be excluded - not checking all library preconditions
* `repeat_view::iterator`
  + `operator++`
    - :x: Should be excluded - not checking all library preconditions
  + `operator--`
    - :x: Should be excluded - not checking all library preconditions
  + `operator+=`
    - :x: Should be excluded - not checking all library preconditions
  + `operator-=`
    - :x: Should be excluded - not checking all library preconditions
* `repeat_view`
  + `repeat_view(const T&, Bound)`
    - :x: Should be excluded - not checking all library preconditions
  + `repeat_view(T&&, Bound)`
    - :x: Should be excluded - not checking all library preconditions
  + `repeat_view(piecewise_construct_t, tuple<TArgs...>, tuple<BoundArgs...>)`
    - :x: Should be excluded - not checking all library preconditions
* `filter_view`
  + `pred`
    - :x: Should be excluded - not checking all library preconditions
  + `begin`
    - :x: Should be excluded - not checking all library preconditions
* `take_view`
  + `take_view(V, range_difference_t<V>)`
    - :x: Should be excluded - not checking all library preconditions
* `take_while_view`
  + `pred`
    - :x: Should be excluded - not checking all library preconditions
  + `end`
    - :x: Should be excluded - not checking all library preconditions
* `drop_view`
  + `drop_view(V, range_difference_t<V>)`
    - :x: Should be excluded - not checking all library preconditions
* `drop_while_view`
  + `pred`
    - :x: Should be excluded - not checking all library preconditions
  + `begin`
    - :x: Should be excluded - not checking all library preconditions
* `views::counted`
  + `operator()`
    - :x: Should be excluded - not checking all library preconditions
* `chunk_view`
  + `chunk_view(V, range_difference_t<V>)`
    - :x: Should be excluded - not checking all library preconditions
* `slide_view`
  + `slide_view(V, range_difference_t<V>)`
    - :x: Should be excluded - not checking all library preconditions
* `chunk_by_view`
  + `pred`
    - :x: Should be excluded - not checking all library preconditions
  + `begin`
    - :x: Should be excluded - not checking all library preconditions
* `stride_view`
  + `stride_view(V, range_difference_t<V>)`
    - :x: Should be excluded - not checking all library preconditions
* `cartesian_product_view`
  + `size`
    - :x: Should be excluded - not checking all library preconditions

## `generator`

* `generator::iterator`
  + `operator*`
    - :x: Should be excluded - not checking all library preconditions
  + `operator++`
    - :x: Should be excluded - not checking all library preconditions
* `generator`
  + `begin`
    - :x: Should be excluded - not checking all library preconditions

## `valarray`

* `valarray`
  + `operator[]`
    - :white_check_mark: P3471R1's design
    - :grey_question: `valarray` is an unusual, rarely-used, high-performance data structure. It's unclear whether it should be hardened.
  + 28 binary operators, e.g. `operator*=` and `operator+`
    - :x: Should be excluded - checking that the `valarray`s are the same size is not relevant for memory safety, as long as `operator[]` is hardened

## `mdspan` support types

* `extents`
  + `extents(VARIOUS ARGS)`
    - :x: Should be excluded - not checking all library preconditions
  + `static_extent`
    - :x: Should be excluded - not checking all library preconditions
  + `extent`
    - :x: Should be excluded - not checking all library preconditions
* `layout_left::mapping`
  + `mapping(VARIOUS ARGS)`
    - :x: Should be excluded - not checking all library preconditions
  + `stride`
    - :x: Should be excluded - not checking all library preconditions
  + `operator()`
    - :x: Should be excluded - not checking all library preconditions
* `layout_right::mapping`
  + `mapping(VARIOUS ARGS)`
    - :x: Should be excluded - not checking all library preconditions
  + `stride`
    - :x: Should be excluded - not checking all library preconditions
  + `operator()`
    - :x: Should be excluded - not checking all library preconditions
* `layout_stride::mapping`
  + `mapping(VARIOUS ARGS)`
    - :x: Should be excluded - not checking all library preconditions
  + `stride`
    - :x: Should be excluded - not checking all library preconditions
  + `operator()`
    - :x: Should be excluded - not checking all library preconditions

## Other types

* `condition_variable`
  + `wait_until(unique_lock&, const time_point&)`
    - :x: Should be excluded - not relevant for memory safety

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

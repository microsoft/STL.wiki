# Table of Contents
- [VC Redist Lockdown](#vc-redist-lockdown)
- [Expected in VS 2022 17.2 Preview 2](#expected-in-vs-2022-172-preview-2)
- [Expected in VS 2022 17.1 Preview 3](#expected-in-vs-2022-171-preview-3)
- [Expected in VS 2022 17.1 Preview 2](#expected-in-vs-2022-171-preview-2)
- [VS 2022 17.1 Preview 1](#vs-2022-171-preview-1) - current preview version, see the [VS 2022 Preview Release Notes][]
- [VS 2022 17.0](#vs-2022-170) - current production version, see the [VS 2022 Release Notes][]
- [VS 2019 16.11](#vs-2019-1611) - see the [VS 2019 Release Notes][]
- [VS 2019 16.10](#vs-2019-1610)
- [VS 2019 16.9](#vs-2019-169)
- [VS 2019 16.8](#vs-2019-168)
- [VS 2019 16.7](#vs-2019-167)
- [VS 2019 16.6](#vs-2019-166)
- [VS 2019 16.5](#vs-2019-165)

C++20 features generally require the [`/std:c++latest` compiler option][].

[VS 2022 Preview Release Notes]: https://docs.microsoft.com/en-us/visualstudio/releases/2022/release-notes-preview
[VS 2022 Release Notes]: https://docs.microsoft.com/en-us/visualstudio/releases/2022/release-notes
[VS 2019 Release Notes]: https://docs.microsoft.com/en-us/visualstudio/releases/2019/release-notes
[`/std:c++latest` compiler option]: https://docs.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version?view=msvc-170

## VC Redist Lockdown

To reduce the frequency of required reboots when updating VS (and VS Previews), we "lock down" the Visual C++ Redistributable containing the STL's `msvcp140.dll`. (Most of the STL is header-only, so most changes are unaffected.) Approximately twice a year, specific VS Previews will be "unlocked", so the VC Redist will contain updated DLLs. These are the unlocked releases:

* VS 2022 17.1 and earlier (everything was unlocked before this process started)
* VS 2022 17.2 Preview 2 (microsoft/STL changes will stop flowing into this release in late January 2022)
* VS 2022 17.4 Preview 2 (expected; not yet certain)

# Expected in VS 2022 17.2 Preview 2
- Merged C++20 Defect Reports:
  * [P2216R3](https://wg21.link/P2216R3) [#2221](https://github.com/microsoft/STL/pull/2221) `std::format` Improvements
- Merged C++23 features:
  * [P0288R9](https://wg21.link/P0288R9) [#2267](https://github.com/microsoft/STL/pull/2267) `move_only_function`
  * [P0798R8](https://wg21.link/P0798R8) [#2301](https://github.com/microsoft/STL/pull/2301) Monadic Operations For `optional`
  * [P2077R3](https://wg21.link/P2077R3) [#2350](https://github.com/microsoft/STL/pull/2350) Heterogeneous Erasure Overloads For Associative Containers
- Merged LWG issue resolutions:
  * [LWG-2762](https://wg21.link/lwg2762) [#2376](https://github.com/microsoft/STL/pull/2376) `unique_ptr` `operator*()` should be `noexcept`
  * [LWG-2774](https://wg21.link/lwg2774) [#2098](https://github.com/microsoft/STL/pull/2098) `std::function` construction vs assignment
  * [LWG-3146](https://wg21.link/lwg3146) [#2409](https://github.com/microsoft/STL/pull/2409) Excessive unwrapping in `std::ref`/`cref`
  * [LWG-3470](https://wg21.link/lwg3470) [#2414](https://github.com/microsoft/STL/pull/2414) *`convertible-to-non-slicing`* seems to reject valid case
  * [LWG-3480](https://wg21.link/lwg3480) [#2340](https://github.com/microsoft/STL/pull/2340) `directory_iterator` and `recursive_directory_iterator` are not C++20 ranges
  * [LWG-3519](https://wg21.link/lwg3519) [#2208](https://github.com/microsoft/STL/pull/2208) Incomplete synopses for `<random>` classes
  * [LWG-3557](https://wg21.link/lwg3557) [#2406](https://github.com/microsoft/STL/pull/2406) The `static_cast` expression in `convertible_to` has the wrong operand
  * [LWG-3574](https://wg21.link/lwg3574) [#2410](https://github.com/microsoft/STL/pull/2410) `common_iterator` should be completely `constexpr`-able
  * [LWG-3580](https://wg21.link/lwg3580) [#2417](https://github.com/microsoft/STL/pull/2417) `iota_view`'s `iterator`'s binary `operator+` should be improved
  * [LWG-3590](https://wg21.link/lwg3590) [#2404](https://github.com/microsoft/STL/pull/2404) `split_view::base() const &` is overconstrained
  * [LWG-3591](https://wg21.link/lwg3591) [#2411](https://github.com/microsoft/STL/pull/2411) `lazy_split_view<input_view>::`*`inner-iterator`*`::base() &&` invalidates outer iterators
  * [LWG-3592](https://wg21.link/lwg3592) [#2411](https://github.com/microsoft/STL/pull/2411) `lazy_split_view` needs to check the simpleness of `Pattern`
  * [LWG-3595](https://wg21.link/lwg3595) [#2410](https://github.com/microsoft/STL/pull/2410) Exposition-only classes *`proxy`* and *`postfix-proxy`* for `common_iterator` should be fully `constexpr`
- Fixed bugs:
  * Fixed Clang compiler errors when using `ranges::join_view`. [#2352](https://github.com/microsoft/STL/pull/2352)
  * Fixed several runtime correctness bugs in `std::string`. [#2305](https://github.com/microsoft/STL/pull/2305)
  * Fixed a memory leak affecting a specific scenario in [P0408R7](https://wg21.link/P0408R7) Efficient Access To `basic_stringbuf`'s Buffer. [#2361](https://github.com/microsoft/STL/pull/2361)
  * Each call to `ranges::clamp` now correctly performs at most three projections. [#1898](https://github.com/microsoft/STL/pull/1898)
  * The STL no longer rejects Clang in CUDA mode, nor the `cl /showIncludes /D__CUDACC__ ...` command used by CUDA's msbuild integration to gather dependencies. [#2075](https://github.com/microsoft/STL/pull/2075)
- Improved performance:
  * Optimized `rotl()` and `rotr()` in `<bit>` for 32-bit and 64-bit integers by using compiler intrinsics. [#2369](https://github.com/microsoft/STL/pull/2369)
- Improved throughput:
  * Use `if constexpr` instead of tag dispatch to implement optimizations in `find`. [#2380](https://github.com/microsoft/STL/pull/2380)
- Enhanced behavior:
  * Fixed new warnings emitted by Clang 13: `-Wdeprecated-copy` (in product and test code) and `-Wunused-but-set-variable` (in test code only). [#2266](https://github.com/microsoft/STL/pull/2266)
  * Added ASan (Address Sanitizer) annotations to `<vector>`, allowing additional errors to be detected. [#2071](https://github.com/microsoft/STL/pull/2071) [#2420](https://github.com/microsoft/STL/pull/2420)
- Improved documentation:
  * Clarified the messages emitted by `<format>` and `<ranges>` citing [#1814](https://github.com/microsoft/STL/issues/1814), our plan for a partial C++20 ABI freeze. [#2382](https://github.com/microsoft/STL/pull/2382)
- Improved test coverage:
  * Added test cases for the `_BitScanForward` optimization used by `countr_zero()` on older CPUs. [#2337](https://github.com/microsoft/STL/pull/2337)
- Code cleanups:
  * Removed compiler bug workarounds. [#2338](https://github.com/microsoft/STL/pull/2338) [#2351](https://github.com/microsoft/STL/pull/2351) [#2357](https://github.com/microsoft/STL/pull/2357)
  * Updated test code to directly pass a format string to `printf()`, allowing the compiler to check it. [#2346](https://github.com/microsoft/STL/pull/2346)
  * Cleaned up clang-formatting. [#2356](https://github.com/microsoft/STL/pull/2356)
  * Changed the `<charconv>` test headers to use include guards, for closer alignment with libc++. [#2372](https://github.com/microsoft/STL/pull/2372)
  * Improved the clarity of vectorized algorithm implementations by replacing the magic numbers `27` and `78`. [#2377](https://github.com/microsoft/STL/pull/2377)
  * Improved consistency by always saying `friend constexpr` instead of the reverse order. [#2419](https://github.com/microsoft/STL/pull/2419)
- Updated `_MSVC_STL_UPDATE`. [#2374](https://github.com/microsoft/STL/pull/2374) [#2455](https://github.com/microsoft/STL/pull/2455)

# Expected in VS 2022 17.1 Preview 3
- Merged C++20 Defect Reports:
  * [P2372R3](https://wg21.link/P2372R3) [#2273](https://github.com/microsoft/STL/pull/2273) Fixing Locale Handling In `chrono` Formatters
  * [P2415R2](https://wg21.link/P2415R2) [#2275](https://github.com/microsoft/STL/pull/2275) What Is A `view`?
- Merged C++23 features:
  * [P1072R10](https://wg21.link/P1072R10) [#2258](https://github.com/microsoft/STL/pull/2258) `basic_string::resize_and_overwrite`
  * [P2251R1](https://wg21.link/P2251R1) [#2259](https://github.com/microsoft/STL/pull/2259) Require `span` And `basic_string_view` To Be Trivially Copyable
- Merged LWG issue resolutions:
  * [LWG-3554](https://wg21.link/lwg3554) [#2261](https://github.com/microsoft/STL/pull/2261) `chrono::parse` needs `const charT*` overloads
- Fixed bugs:
  * Fixed heap corruption in `fstream` when calling `putback()` followed by `close()`. [#2189](https://github.com/microsoft/STL/pull/2189)
  * Fixed `views::reverse` to work properly with `ranges::reverse_view` lvalues. [#2313](https://github.com/microsoft/STL/pull/2313)
  * Fixed a bug where the STL's DLL was using Windows Vista's APIs for critical sections and condition variables, instead of the more efficient APIs that were introduced in Windows 7. This was specific to `/MD` (dynamic release) and the STL's GitHub CMake build system; it did not affect the legacy build system that's currently used for official builds of the MSVC toolset. [#2314](https://github.com/microsoft/STL/pull/2314)
  * Fixed a bug affecting older CPUs where the STL generated the newer `tzcnt` instruction instead of the fallback `bsf` instruction. This affected `<bit>`'s `countr_zero()` and `countr_one()`, `<numeric>`'s `gcd()` and `lcm()`, and `vector<bool>`'s optimized implementations of `find()` and relational/spaceship operators. [#2333](https://github.com/microsoft/STL/pull/2333)
  * Fixed minor conformance issues in `basic_string`. These changes were specified by [P1148R0](https://wg21.link/P1148R0) "Cleaning Up `[strings]`", which was *almost* a pure rewording paper without normative impact. Oops! [#2222](https://github.com/microsoft/STL/pull/2222)
  * Fixed `ranges::find_end()` to return correct values for bidirectional common ranges. [#2270](https://github.com/microsoft/STL/pull/2270)
  * Fixed compiler errors affecting `ranges::sort()`, `ranges::search()`, and other ranges machinery. [#2290](https://github.com/microsoft/STL/pull/2290)
  * Fixed `array<T, 0>`, allowing it to compile when `T` is not default constructible. [#2296](https://github.com/microsoft/STL/pull/2296)
  * Fixed `allocator::allocate_at_least()` which was improperly annotated with `__declspec(allocator)`. [#2328](https://github.com/microsoft/STL/pull/2328)
- Improved performance:
  * `weak_ptr`'s converting constructors now avoid locking except when necessary to ensure correctness in virtual inheritance scenarios. [#2282](https://github.com/microsoft/STL/pull/2282)
    + For example, converting `weak_ptr<T>` to `weak_ptr<const T>` now avoids locking.
  * Removed a duplicated assignment in `filesystem::create_directories()`. [#2304](https://github.com/microsoft/STL/pull/2304)
  * Optimized `is_permutation()` for reversed sequences. [#2043](https://github.com/microsoft/STL/pull/2043)
- Improved throughput:
  * `<format>` now avoids instantiating `vformat()` unless and until it's called. [#2331](https://github.com/microsoft/STL/pull/2331)
- Enhanced behavior:
  * Improved the wording of `binary_semaphore`'s debug check messages. [#2293](https://github.com/microsoft/STL/pull/2293)
- Improved test coverage:
  * Fixed `<chrono>` formatting test failures related to locale-dependent time zone abbreviations. [#2231](https://github.com/microsoft/STL/pull/2231)
- Code cleanups:
  * Removed compiler bug workarounds. [#2327](https://github.com/microsoft/STL/pull/2327)
- Infrastructure improvements:
  * Updated dependencies. [#2327](https://github.com/microsoft/STL/pull/2327)
    + Updated build compiler to VS 2022 17.1 Preview 1.
- Updated `_MSVC_STL_UPDATE`. [#2321](https://github.com/microsoft/STL/pull/2321)

# Expected in VS 2022 17.1 Preview 2
- Merged C++20 Defect Reports:
  * [P2281R1](https://wg21.link/P2281R1) [#2197](https://github.com/microsoft/STL/pull/2197) Clarifying Range Adaptor Objects
  * [P2432R1](https://wg21.link/P2432R1) [#2245](https://github.com/microsoft/STL/pull/2245) Fix `istream_view`
- Merged C++23 features:
  * [P1147R1](https://wg21.link/P1147R1) [#2262](https://github.com/microsoft/STL/pull/2262) Printing `volatile` Pointers
  * [P1272R4](https://wg21.link/P1272R4) [#2235](https://github.com/microsoft/STL/pull/2235) `byteswap()`
  * [P1659R3](https://wg21.link/P1659R3) [#1997](https://github.com/microsoft/STL/pull/1997) `ranges::starts_with`, `ranges::ends_with`
  * [P2401R0](https://wg21.link/P2401R0) [#2263](https://github.com/microsoft/STL/pull/2263) Conditional `noexcept` For `exchange()`
- Merged LWG issue resolutions:
  * [LWG-3422](https://wg21.link/lwg3422) [#2260](https://github.com/microsoft/STL/pull/2260) Issues of `seed_seq`'s constructors
  * [LWG-3520](https://wg21.link/lwg3520) [#2200](https://github.com/microsoft/STL/pull/2200) `iter_move` and `iter_swap` are inconsistent for `transform_view::`*`iterator`*
  * [LWG-3546](https://wg21.link/lwg3546) [#1991](https://github.com/microsoft/STL/pull/1991) `common_iterator`'s *`postfix-proxy`* is not quite right
  * [LWG-3549](https://wg21.link/lwg3549) [#2198](https://github.com/microsoft/STL/pull/2198) `view_interface` is overspecified to derive from `view_base`
- Fixed bugs:
  * `subtract_with_carry_engine`'s textual representation is now correct. [#2088](https://github.com/microsoft/STL/pull/2088)
  * Fixed a deadlock in the overload of `condition_variable_any::wait_until` taking `stop_token`. [#2220](https://github.com/microsoft/STL/pull/2220)
  * `u8streampos`, `u16streampos`, and `u32streampos` are now declared by `<iosfwd>` as required by the Standard after [P0482R6](https://wg21.link/P0482R6) and [P1148R0](https://wg21.link/P1148R0) were accepted. [#2223](https://github.com/microsoft/STL/pull/2223)
  * Fixed ARM64EC compiler errors in `<limits>`. [#2306](https://github.com/microsoft/STL/pull/2306)
- Improved performance:
  * Extended the `memcpy()`, `memmove()`, and `memcmp()` optimizations in various algorithms to handle more types. [#2158](https://github.com/microsoft/STL/pull/2158)
  * Significantly improved the performance of `bitset::count()` by using the same machinery as `popcount()`. [#2201](https://github.com/microsoft/STL/pull/2201)
  * Also improved the performance of `std::count()` for `vector<bool>` by using `popcount()` machinery in a more optimizer-friendly way. [#2203](https://github.com/microsoft/STL/pull/2203)
- Improved throughput:
  * Replaced tag dispatch with `if constexpr` in container copy/move assignment. [#2217](https://github.com/microsoft/STL/pull/2217)
- Improved test coverage:
  * Fixed flaky tests in the legacy `tr1` test suite that were generating collisions between temporary filenames. [#2210](https://github.com/microsoft/STL/pull/2210)
  * Fixed test failures on Windows 11. [#2265](https://github.com/microsoft/STL/pull/2265)
- Code cleanups:
  * Removed an unnecessary `reinterpret_cast`, and changed some `reinterpret_cast`s from `void*` to `T*` to use `static_cast` instead. [#2096](https://github.com/microsoft/STL/pull/2096)
  * Removed an unnecessary definition of our internal macro `_HAS_CXX23` from our central internal header `yvals_core.h`. [#2226](https://github.com/microsoft/STL/pull/2226)
  * Removed comments that were citing proposed resolutions for LWG issues, now that those issues have been officially resolved by the October 2021 virtual plenary meeting. [#2269](https://github.com/microsoft/STL/pull/2269)
  * Removed unnecessary `(void)` casts now that MSVC emits fewer spurious warnings about unreferenced parameters. [#2280](https://github.com/microsoft/STL/pull/2280)
- Infrastructure improvements:
  * Updated dependencies. [#2204](https://github.com/microsoft/STL/pull/2204) [#2277](https://github.com/microsoft/STL/pull/2277)
    + Updated build compiler to VS 2022 17.0 Preview 5.
    + Updated CMake to 3.21 (now required).
    + Updated Python to 3.10.0.
- Updated `_MSVC_STL_UPDATE`. [#2233](https://github.com/microsoft/STL/pull/2233)

# VS 2022 17.1 Preview 1
- Merged C++20 Defect Reports:
  * [P2210R2](https://wg21.link/P2210R2) [#2042](https://github.com/microsoft/STL/pull/2042) Superior String Splitting
  * [P2231R1](https://wg21.link/P2231R1) [#2005](https://github.com/microsoft/STL/pull/2005) Completing `constexpr` In `optional` And `variant`
- Merged C++23 features:
  * [P0448R4](https://wg21.link/P0448R4) [#2029](https://github.com/microsoft/STL/pull/2029) `<spanstream>`
  * [P0943R6](https://wg21.link/P0943R6) [#2008](https://github.com/microsoft/STL/pull/2008) Supporting C Atomics In C++
    + *Note:* `<stdatomic.h>` is currently supported when compiling as C++ (`/std:c++latest`). It is not yet supported when compiling as C (`/std:c11` and `/std:c17`), but support for C atomics is planned for a future release. For more info, see the September 2020 blog post ["C11 and C17 Standard Support Arriving in MSVC"](https://devblogs.microsoft.com/cppblog/c11-and-c17-standard-support-arriving-in-msvc/).
  * [P1425R4](https://wg21.link/P1425R4) [#1994](https://github.com/microsoft/STL/pull/1994) Iterator Pair Constructors For `stack` And `queue`
  * [P1518R2](https://wg21.link/P1518R2) [#2032](https://github.com/microsoft/STL/pull/2032) Stop Overconstraining Allocators In Container Deduction Guides
  * [P2136R3](https://wg21.link/P2136R3) [#2019](https://github.com/microsoft/STL/pull/2019) `invoke_r()`
- Merged LWG issue resolutions:
  * [P2259R1](https://wg21.link/P2259R1) [#2059](https://github.com/microsoft/STL/pull/2059) Repairing Input Range Adaptors And `counted_iterator`
    + Completed by implementing the input range adaptors part.
  * [LWG-3506](https://wg21.link/lwg3506) [#1994](https://github.com/microsoft/STL/pull/1994) Missing allocator-extended constructors for `priority_queue`
  * [LWG-3522](https://wg21.link/lwg3522) [#1994](https://github.com/microsoft/STL/pull/1994) Missing requirement on `InputIterator` template parameter for `priority_queue` constructors
  * [LWG-3527](https://wg21.link/lwg3527) [#2194](https://github.com/microsoft/STL/pull/2194) `uses_allocator_construction_args` handles rvalue pairs of rvalue references incorrectly
  * [LWG-3528](https://wg21.link/lwg3528) [#2160](https://github.com/microsoft/STL/pull/2160) `make_from_tuple` can perform (the equivalent of) a C-style cast
  * [LWG-3536](https://wg21.link/lwg3536) [#2037](https://github.com/microsoft/STL/pull/2037) Should `chrono::from_stream()` assign zero to `duration` for failure?
- Fixed bugs:
  * Fixed `<complex>` `exp()` and `polar()` for infinity and NaN inputs. [#1584](https://github.com/microsoft/STL/pull/1584)
  * Fixed compiler errors when comparing `common_iterator`s of different types for equality. [#2066](https://github.com/microsoft/STL/pull/2066)
  * Attempting to actually call `declval()` now emits a `static_assert` citing the paragraph of the Standard that forbids this. (Previously, `declval()` was declared but not defined, which was too permissive.) [#2101](https://github.com/microsoft/STL/pull/2101)
  * Fixed `basic_streambuf::seekoff()` and `basic_streambuf::seekpos()` to work with custom `pos_type`s. [#2121](https://github.com/microsoft/STL/pull/2121)
  * Restored our guarantee beyond the Standard that `string_view` is trivially move constructible. [#2128](https://github.com/microsoft/STL/pull/2128)
    + This fixed a regression that was introduced by [#2000](https://github.com/microsoft/STL/pull/2000) implementing [P1989R2](https://wg21.link/P1989R2) Range Constructor For `string_view` in VS 2022 17.0.
  * Fixed a bug where `vector` and `string` would terminate via `noexcept` instead of throwing `length_error` as desired when a `size_t` would be truncated to an allocator's narrower `size_type`. [#2139](https://github.com/microsoft/STL/pull/2139)
  * `<istream>` and `<ostream>` now properly catch and rethrow internal IO exceptions. [#2033](https://github.com/microsoft/STL/pull/2033)
  * Fixed `<format>` to correctly print hexfloats with large precisions. [#2157](https://github.com/microsoft/STL/pull/2157)
  * Fixed compiler errors when using `constexpr` `vector`s with certain user-defined allocators. [#2161](https://github.com/microsoft/STL/pull/2161)
  * Fixed silent bad codegen in `ranges::stable_sort()`, where for certain inputs it would neither sort nor permute the range. `ranges::inplace_merge()` was also affected. [#2188](https://github.com/microsoft/STL/pull/2188)
- Improved performance:
  * Optimized `steady_clock::now()` when `QueryPerformanceFrequency()` is exactly 10 MHz, which is very common for modern PCs. [#2086](https://github.com/microsoft/STL/pull/2086)
  * Improved codegen for x86 atomic loads. [#2110](https://github.com/microsoft/STL/pull/2110)
  * Optimized the fallback implementation of `popcount()`, which is used when compiler intrinsics are unavailable (and is also used at compile time). [#2079](https://github.com/microsoft/STL/pull/2079)
  * Slightly improved codegen when `<format>` prints a pointer in hexadecimal. [#2097](https://github.com/microsoft/STL/pull/2097)
  * Optimized `<ranges>` *`non-propagating-cache`* for trivially destructible types. [#2118](https://github.com/microsoft/STL/pull/2118)
  * Improved ARM64 codegen for `popcount()`, using compiler intrinsics. [#2127](https://github.com/microsoft/STL/pull/2127)
- Enhanced behavior:
  * Changed `numeric_limits<long double>::max_digits10` to handle both 64-bit and 80-bit `long double`, by restoring the original logic that was used before VS 2017 15.8.
    + *Note:* 80-bit `long double` remains unsupported by MSVC.
  * C++ headers now emit clear `#error` messages when they're compiled as C. [#2148](https://github.com/microsoft/STL/pull/2148)
    + This applies to both the "C++ library headers" like `<vector>` and the "C++ headers for C library facilities" like `<cstdio>`.
- Improved documentation:
  * Cited [LWG-3581](https://wg21.link/lwg3581) "The range constructor makes `basic_string_view` not trivially move constructible" in our implementation of its proposed resolution. [#2175](https://github.com/microsoft/STL/pull/2175)
  * Removed comments that were citing [GH-489](https://github.com/microsoft/STL/issues/489), now that [LWG-3530](https://wg21.link/lwg3530) "*`BUILTIN-PTR-MEOW`* should not opt the type out of syntactic checks" has been officially resolved by the June 2021 virtual plenary meeting. [#2186](https://github.com/microsoft/STL/pull/2186)
- Improved test coverage:
  * Removed a `constructible_from` test case that was invalidated by recent changes to the Core Language. [#2107](https://github.com/microsoft/STL/pull/2107)
  * Fixed a test for `next_permutation()` and `prev_permutation()`; the algorithms were fine, but the test never worked and was never called. [#2137](https://github.com/microsoft/STL/pull/2137)
  * Fixed the test harness to handle non-English Visual Studio installations running on Windows with non-UTF-8 encodings. [#2145](https://github.com/microsoft/STL/pull/2145)
  * Added `/arch:AVX2` to the matrix of compiler options that's used when testing `<bit>`. [#2150](https://github.com/microsoft/STL/pull/2150)
  * Skipped more flaky tests in the legacy `tr1` test suite. [#2202](https://github.com/microsoft/STL/pull/2202)
- Code cleanups:
  * Moved a helper `struct` from a central internal header to `<optional>`. [#2117](https://github.com/microsoft/STL/pull/2117)
  * Cleaned up comments and clang-formatting. [#2136](https://github.com/microsoft/STL/pull/2136)
  * Removed a spurious overload of `operator>>(basic_istream&&, basic_string&)`. This didn't affect correctness, but it was neither necessary nor depicted by the Standard. [#2138](https://github.com/microsoft/STL/pull/2138)
  * Cleaned up various things, notably simplifying `exception_ptr`'s operators for C++20 and emitting a clear error message when compiling `<stdatomic.h>` as C. [#2140](https://github.com/microsoft/STL/pull/2140)
  * Removed unnecessary code in `<cctype>` that was attempting to defend against macroized `isalnum` etc. [#2147](https://github.com/microsoft/STL/pull/2147)
- Infrastructure improvements:
  * Updated dependencies. [#2115](https://github.com/microsoft/STL/pull/2115)
    + Updated build compiler to VS 2022 17.0 Preview 3.
  * Replaced vcpkg with [boostorg/math](https://github.com/boostorg/math) 1.77 in standalone mode. [#2151](https://github.com/microsoft/STL/pull/2151)
- Updated `_MSVC_STL_UPDATE`. [#2183](https://github.com/microsoft/STL/pull/2183)
# VS 2022 17.0
- Merged C++20 Defect Reports:
  * [P2325R3](https://wg21.link/P2325R3) [#2012](https://github.com/microsoft/STL/pull/2012) Views Should Not Be Required To Be Default Constructible
  * [P2328R1](https://wg21.link/P2328R1) [#2038](https://github.com/microsoft/STL/pull/2038) `join_view` Should Join All `view`s Of `range`s
  * [P2367R0](https://wg21.link/P2367R0) [#2026](https://github.com/microsoft/STL/pull/2026) Remove Misuses Of List-Initialization From Clause 24 Ranges
- Enabled C++20 features for Clang: [#2064](https://github.com/microsoft/STL/pull/2064)
  * [P0980R1](https://wg21.link/P0980R1) `constexpr` `std::string`
  * [P1004R2](https://wg21.link/P1004R2) `constexpr` `std::vector`
- Merged C++23 features:
  * [P0401R6](https://wg21.link/P0401R6) [#2036](https://github.com/microsoft/STL/pull/2036) Providing Size Feedback In The Allocator Interface
  * [P1048R1](https://wg21.link/P1048R1) [#1950](https://github.com/microsoft/STL/pull/1950) `is_scoped_enum`
  * [P1132R7](https://wg21.link/P1132R7) [#1998](https://github.com/microsoft/STL/pull/1998) `out_ptr()`, `inout_ptr()`
  * [P1679R3](https://wg21.link/P1679R3) [#1478](https://github.com/microsoft/STL/pull/1478) `contains()` For `basic_string`/`basic_string_view`
  * [P1682R3](https://wg21.link/P1682R3) [#1828](https://github.com/microsoft/STL/pull/1828) `to_underlying()` For Enumerations
  * [P1951R1](https://wg21.link/P1951R1) [#2009](https://github.com/microsoft/STL/pull/2009) Default Template Arguments For `pair`'s Forwarding Constructor
  * [P1989R2](https://wg21.link/P1989R2) [#2000](https://github.com/microsoft/STL/pull/2000) Range Constructor For `string_view`
  * [P2162R2](https://wg21.link/P2162R2) [#2006](https://github.com/microsoft/STL/pull/2006) Inheriting From `variant`
  * [P2166R1](https://wg21.link/P2166R1) [#1995](https://github.com/microsoft/STL/pull/1995) Prohibiting `basic_string` And `basic_string_view` Construction From `nullptr`
    + This is a common **source-breaking change** - code that previously had undefined behavior at runtime will now be rejected with compiler errors.
  * [P2186R2](https://wg21.link/P2186R2) [#2010](https://github.com/microsoft/STL/pull/2010) Removing Garbage Collection Support
- Merged LWG issue resolutions:
  * [LWG-3430](https://wg21.link/lwg3430) [#1968](https://github.com/microsoft/STL/pull/1968) `std::fstream` & co. should be constructible from `string_view`
  * [LWG-3494](https://wg21.link/lwg3494) [#1877](https://github.com/microsoft/STL/pull/1877) Allow ranges to be conditionally borrowed
  * [LWG-3502](https://wg21.link/lwg3502) [#1878](https://github.com/microsoft/STL/pull/1878) `elements_view` should not be allowed to return dangling references
  * [LWG-3518](https://wg21.link/lwg3518) [#2080](https://github.com/microsoft/STL/pull/2080) Exception requirements on char trait operations unclear
  * [LWG-3533](https://wg21.link/lwg3533) [#1993](https://github.com/microsoft/STL/pull/1993) Make `base() const &` consistent across iterator wrappers that support `input_iterator`s
  * [LWG-3541](https://wg21.link/lwg3541) [#1992](https://github.com/microsoft/STL/pull/1992) `indirectly_readable_traits` should be SFINAE-friendly for all types
  * [LWG-3548](https://wg21.link/lwg3548) [#2007](https://github.com/microsoft/STL/pull/2007) `shared_ptr` construction from `unique_ptr` should move (not copy) the deleter
  * [LWG-3553](https://wg21.link/lwg3553) [#1990](https://github.com/microsoft/STL/pull/1990) Useless constraint in `split_view::`*`outer-iterator`*`::value_type::begin()`
  * [LWG-3555](https://wg21.link/lwg3555) [#1989](https://github.com/microsoft/STL/pull/1989) `{transform,elements}_view::`*`iterator`*`::iterator_concept` should consider `const`-qualification of the underlying range
- Merged **partial** LWG issue resolutions:
  * [P2259R1](https://wg21.link/P2259R1) [#1939](https://github.com/microsoft/STL/pull/1939) Repairing Input Range Adaptors And `counted_iterator`
    + The `counted_iterator` part is implemented; the input range adaptors part is not yet implemented.
- Fixed bugs:
  * Fixed `time_put::do_put` to avoid crashing when the invalid parameter handler has been changed to not end execution. [#1563](https://github.com/microsoft/STL/pull/1563)
  * Fixed a compiler error in `ranges::take_view`. [#1844](https://github.com/microsoft/STL/pull/1844)
  * Fixed improper partitioning of forward ranges in the parallel algorithms. [#1753](https://github.com/microsoft/STL/pull/1753)
  * Fixed an unintentionally exported symbol in the import library. [#1927](https://github.com/microsoft/STL/pull/1927)
  * Fixed a bug in which `ranges::unique_copy` would fail to compile with a non-input output iterator. [#1933](https://github.com/microsoft/STL/pull/1933)
  * Fixed a compiler error when calling `format_to()` in a specialization of `formatter` (see [#1961](https://github.com/microsoft/STL/issues/1961) for an example). [#1874](https://github.com/microsoft/STL/pull/1874)
  * Fixed compiler errors when calling `views::drop` and `views::take` with types that aren't integers, but are convertible to integers (e.g. `integral_constant`). [#1958](https://github.com/microsoft/STL/pull/1958)
  * Fixed a compiler error when calling `constexpr` `vector::emplace(position, args...)`. [#1962](https://github.com/microsoft/STL/pull/1962)
  * Fixed `jthread` to provide `native_handle()`. [#1966](https://github.com/microsoft/STL/pull/1966)
  * Fixed `filesystem::remove()` to delete read-only files, as required by the Standard. [#1559](https://github.com/microsoft/STL/pull/1559)
  * Fixed `mersenne_twister_engine`: [#1631](https://github.com/microsoft/STL/pull/1631)
    + Fixed the seeding algorithm to follow [N4892](https://wg21.link/N4892) [rand.eng.mers]/8, avoiding an all-zero state. (This is a runtime special case.)
    + Fixed the engine's behavior when `m == n` or `n == 1`. (This is a compile-time special case, which doesn't affect `mt19937` and `mt19937_64` at all.)
    + Fixed `operator<<()` to avoid printing a trailing space after the engine's textual representation.
  * Fixed `<chrono>` to adjust for leap seconds when formatting `file_time`. [#1879](https://github.com/microsoft/STL/pull/1879)
  * Fixed `chrono::from_stream()` to allow a year and a day-of-year to be parsed to a `time_point`. [#1940](https://github.com/microsoft/STL/pull/1940)
  * Fixed `filesystem::u8path()` to accept `char8_t` sources. [#1943](https://github.com/microsoft/STL/pull/1943)
  * Fixed `<chrono>` to parse subseconds for `time_point`s. [#1987](https://github.com/microsoft/STL/pull/1987)
    + Also fixed the parsing of `local_time` with a UTC offset.
  * Fixed `<chrono>` formatting to correctly estimate string widths (see [N4892](https://wg21.link/N4892) [format.string.std]/9). [#2017](https://github.com/microsoft/STL/pull/2017)
  * Fixed a major regression in the `_ITERATOR_DEBUG_LEVEL == 2` machinery, where a multithreaded program in debug mode could crash when one thread is modifying a container and another thread is destroying iterators. [#2060](https://github.com/microsoft/STL/pull/2060)
    + This regression affected all Standard modes (C++14/17/20/23) and was introduced by [#1546](https://github.com/microsoft/STL/pull/1546) in VS 2019 16.10.
    + Fixed in both VS 2019 16.11.4 and VS 2022 17.0.
  * Fixed a compiler error in `pmr::map<K, pair<A, B>>::operator[]`. [#2023](https://github.com/microsoft/STL/pull/2023)
  * Fixed compiler errors in `basic_string`'s `getline()` and `operator>>()` caused by the source-breaking change C++23 [P2266R1](https://wg21.link/P2266R1) "Simpler Implicit Move", first implemented in Clang 13. [#2025](https://github.com/microsoft/STL/pull/2025)
  * `bit_ceil()` now enforces its precondition during `constexpr` evaluation, as required by the Standard. [#2041](https://github.com/microsoft/STL/pull/2041)
  * `clog` is no longer tied to `cout`, and similarly for `wclog` and `wcout`, following the Standard. [#2056](https://github.com/microsoft/STL/pull/2056)
  * In `<ranges>`, when `filter_view`, `drop_view`, `drop_while_view`, and `reverse_view` store a cached position into an underlying view, they now properly invalidate that cached position when the underlying view is moved from. [#1931](https://github.com/microsoft/STL/pull/1931)
- Improved performance:
  * Slightly improved debug codegen for `vector<bool>`, `basic_string`, and `map`/`multimap`/`set`/`multiset`'s `empty()` member functions. [#1836](https://github.com/microsoft/STL/pull/1836)
  * Fixed bloated codegen for `<format>`. [#1874](https://github.com/microsoft/STL/pull/1874)
  * Dramatically improved the performance of `std::find()` and `std::count()` for `vector<bool>`, with measured speedups between 19x and 26x (times, not percent). [#1131](https://github.com/microsoft/STL/pull/1131)
  * Extended our `memcmp`/`memcpy`/`memchr` optimizations to ranges with contiguous iterators and unreachable sentinels. [#1810](https://github.com/microsoft/STL/pull/1810)
  * `<format>` now detects when it's writing to a `back_insert_iterator` for a `basic_string` or a `vector`, and performs a faster call to `insert()` at the `end()` of the container. [#1894](https://github.com/microsoft/STL/pull/1894)
  * `std::byte` now activates the "trivially swappable" optimization in `reverse()` and `variant::swap()`, so it'll have the same performance as `unsigned char`. [#2044](https://github.com/microsoft/STL/pull/2044)
  * Extended the vectorization optimization in `std::swap_ranges()` to `ranges::swap_ranges()`, and enhanced it to work for arbitrary contiguous iterators. [#2048](https://github.com/microsoft/STL/pull/2048)
  * Reduced debug codegen size; an internal assertion macro was emitting completely unused, potentially long strings for function names. [#2054](https://github.com/microsoft/STL/pull/2054)
- Improved throughput:
  * `<format>` and `<chrono>` now avoid including `<array>`. [#2031](https://github.com/microsoft/STL/pull/2031)
- Enhanced behavior:
  * Added a visualizer for `source_location`. [#1837](https://github.com/microsoft/STL/pull/1837)
  * Added `[[nodiscard]]` to the `stoi()` family of functions in `<string>` and to various functions in `<locale>` (`collate` member functions, `has_facet()`, and the `isalnum()` and `tolower()` families). [#1809](https://github.com/microsoft/STL/pull/1809)
  * Added a debug mode precondition check to `forward_list::splice_after()`. [#2057](https://github.com/microsoft/STL/pull/2057)
  * Added visualizers for `bind_front()`, `u8string` (and its iterators), `default_sentinel_t`, `unreachable_sentinel_t`, `ranges::empty_view`, `ranges::single_view`, `ranges::iota_view` (and its iterator/sentinel), `ranges::ref_view`, `thread`, `thread::id`, `jthread`, and `filesystem::path`. [#1856](https://github.com/microsoft/STL/pull/1856)
- Improved test coverage:
  * Added test coverage for our implementation-specific guarantees that `span` and `basic_string_view` are trivially copyable; [P2251](https://wg21.link/P2251) may eventually Standardize these guarantees. [#2015](https://github.com/microsoft/STL/pull/2015)
  * Fixed the ranges test machinery to properly specialize `std::basic_common_reference`; it was unintentionally relying on identical bugs in MSVC and Clang, but EDG correctly diagnosed that the code was non-Standard. [#2013](https://github.com/microsoft/STL/pull/2013)
  * Fixed a test (for the `abs()` overloads in `<cmath>` and `<cstdlib>`) that unintentionally hadn't been running in our new GitHub test harness. [#2070](https://github.com/microsoft/STL/pull/2070)
- Code cleanups:
  * Removed compiler bug workarounds. [#1759](https://github.com/microsoft/STL/pull/1759) [#1778](https://github.com/microsoft/STL/pull/1778) [#1920](https://github.com/microsoft/STL/pull/1920)
  * Removed unnecessary C casts. [#1843](https://github.com/microsoft/STL/pull/1843)
  * The STL now uses Standard `_Pragma` instead of non-Standard `__pragma` (when possible) to internally suppress warnings. [#1342](https://github.com/microsoft/STL/pull/1342)
  * `<format>` now uses `_First`/`_Last` parameter names (instead of `_Begin`/`_End`) to be consistent with the rest of the STL. (The connotations are that first/last refers to an arbitrary range that might be a subrange, while begin/end refers to an entire container/view.) [#1951](https://github.com/microsoft/STL/pull/1951)
  * Removed comments that were citing proposed resolutions for LWG issues, now that those issues have been officially resolved by the June 2021 virtual plenary meeting. [#1967](https://github.com/microsoft/STL/pull/1967)
  * Improved `vector`'s implementation, also using `if constexpr` to simplify code. [#1771](https://github.com/microsoft/STL/pull/1771)
  * Simplified `<format>`'s implementation of type-erased argument storage. [#1907](https://github.com/microsoft/STL/pull/1907)
  * Filed [LWG-3566](https://wg21.link/lwg3566) "Constraint recursion for `operator<=>(optional<T>, U)`" and updated our implementation's comment accordingly. [#2011](https://github.com/microsoft/STL/pull/2011)
  * Simplified the backwards loop in `char_traits::move()`. [#2055](https://github.com/microsoft/STL/pull/2055)
  * Marked all overriding functions with `override`, and removed redundant `virtual` keywords. [#2069](https://github.com/microsoft/STL/pull/2069)
  * REMOVED THE "SHOUTY COMMENT BANNERS" LIKE `// CLASS TEMPLATE vector`; SEE [#306](https://github.com/microsoft/STL/issues/306) FOR THE RATIONALE. [#2074](https://github.com/microsoft/STL/pull/2074)
  * Removed an unnecessary check for self-assignment in the compile-time implementation of `char_traits::move()`. [#2083](https://github.com/microsoft/STL/pull/2083)
- Infrastructure improvements:
  * Updated dependencies. [#1884](https://github.com/microsoft/STL/pull/1884) [#1920](https://github.com/microsoft/STL/pull/1920) [#1953](https://github.com/microsoft/STL/pull/1953) [#2014](https://github.com/microsoft/STL/pull/2014) [#2064](https://github.com/microsoft/STL/pull/2064) [#2081](https://github.com/microsoft/STL/pull/2081)
    + Updated build compiler to VS 2022 17.0 Preview 2 (now required).
    + Updated Clang to 12.0.0 (now required).
    + Updated CMake to 3.20 (now required).
    + Updated Python to 3.9.6.
    + Updated vcpkg for Boost 1.76.0 (now required).
- Build system improvements:
  * The STL is now built with [MSVC's `/ZH:SHA_256` switch](https://docs.microsoft.com/en-us/cpp/build/reference/zh?view=msvc-160) to improve supply chain integrity. [#1829](https://github.com/microsoft/STL/pull/1829)
- Updated `_MSVC_STL_UPDATE`. Also updated `_MSVC_STL_VERSION` to `143` for the VS 2022 release series. [#1897](https://github.com/microsoft/STL/pull/1897) [#1955](https://github.com/microsoft/STL/pull/1955) [#2035](https://github.com/microsoft/STL/pull/2035) [#2091](https://github.com/microsoft/STL/pull/2091)

# VS 2019 16.11
- Implemented our plan for a partial C++20 ABI freeze (see [#1814](https://github.com/microsoft/STL/issues/1814)). Effectively this means that `<format>`, the formatting parts of `<chrono>` (which rely on `<format>`), and the range factories and range adaptors from `<ranges>` (basically everything that needs the `view` concept) will be available only under `/std:c++latest`. We will make those final C++20 features available under `/std:c++20` only after reaching agreement with WG21 that no further ABI-breaking changes will be necessary. [#1929](https://github.com/microsoft/STL/pull/1929)
- Fixed bugs:
  * Fixed a major regression in the `_ITERATOR_DEBUG_LEVEL == 2` machinery, where a multithreaded program in debug mode could crash when one thread is modifying a container and another thread is destroying iterators. [#2060](https://github.com/microsoft/STL/pull/2060)
    + This regression affected all Standard modes (C++14/17/20/23) and was introduced by [#1546](https://github.com/microsoft/STL/pull/1546) in VS 2019 16.10.
    + Fixed in both VS 2019 16.11.4 and VS 2022 17.0.

# VS 2019 16.10
- The STL is **C++20 feature complete**.
- Merged C++20 features:
  * [P0053R7](https://wg21.link/P0053R7) [#1564](https://github.com/microsoft/STL/pull/1564) `<syncstream>`
    + [P0753R2](https://wg21.link/P0753R2) `osyncstream` Manipulators
  * [P0355R7](https://wg21.link/P0355R7) `<chrono>` Calendars And Time Zones:
    + [#323](https://github.com/microsoft/STL/pull/323) implemented calendars.
    + [#1789](https://github.com/microsoft/STL/pull/1789) implemented new clocks, leap seconds, time zones, and parsing.
    + [#1870](https://github.com/microsoft/STL/pull/1870) implemented `<chrono>`'s `format()` support (via `formatter` specializations) and remaining `operator<<()` overloads, completing this feature.
    + While the STL generally provides all features on all supported versions of Windows, leap seconds and time zones (which change over time) require OS support that was added to Windows 10. Specifically, updating the leap second database requires Windows 10 version 1809 or later, and time zones require `icu.dll` which is provided by Windows 10 version 1903/19H1 or later. This applies to both client and server OSes; note that Windows Server 2019 is based on Windows 10 version 1809.
  * [P0408R7](https://wg21.link/P0408R7) [#919](https://github.com/microsoft/STL/pull/919) Efficient Access To `basic_stringbuf`'s Buffer
  * [P0466R5](https://wg21.link/P0466R5) [#1575](https://github.com/microsoft/STL/pull/1575) Layout-Compatibility And Pointer-Interconvertibility Traits
    + Initially supported for MSVC only; will be supported for Clang after [LLVM-48860](https://bugs.llvm.org/show_bug.cgi?id=48860) is resolved.
  * [P0475R1](https://wg21.link/P0475R1) [#1668](https://github.com/microsoft/STL/pull/1668) Guaranteed Copy Elision For Piecewise Construction
  * [P0591R4](https://wg21.link/P0591R4) [#1668](https://github.com/microsoft/STL/pull/1668) Utility Functions For Uses-Allocator Construction
    + [LWG-3185](https://wg21.link/lwg3185) Uses-allocator construction functions missing `constexpr` and `noexcept`
    + [LWG-3187](https://wg21.link/lwg3187) P0591R4 reverted LWG-2586 fixes to `scoped_allocator_adaptor::construct()`
    + [LWG-3321](https://wg21.link/lwg3321) `uninitialized_construct_using_allocator` should use `construct_at`
  * [P0608R3](https://wg21.link/P0608R3) [#1629](https://github.com/microsoft/STL/pull/1629) Improving `variant`'s Converting Constructor/Assignment
  * [P0645R10](https://wg21.link/P0645R10) [#1821](https://github.com/microsoft/STL/pull/1821) [#1834](https://github.com/microsoft/STL/pull/1834) [#1803](https://github.com/microsoft/STL/pull/1803) [#1853](https://github.com/microsoft/STL/pull/1853) [#1862](https://github.com/microsoft/STL/pull/1862) [#1867](https://github.com/microsoft/STL/pull/1867) [#1851](https://github.com/microsoft/STL/pull/1851) [#1875](https://github.com/microsoft/STL/pull/1875) `<format>` Text Formatting
  * [P0784R7](https://wg21.link/P0784R7) [#1369](https://github.com/microsoft/STL/pull/1369) [#1546](https://github.com/microsoft/STL/pull/1546) Library Support For More `constexpr` Containers
  * [P0896R4](https://wg21.link/P0896R4) Ranges, completed with the final PRs:
    + [#1383](https://github.com/microsoft/STL/pull/1383) algorithms `inplace_merge`, `stable_partition`, `stable_sort`
    + [#1693](https://github.com/microsoft/STL/pull/1693) view `ranges::iota_view`
    + [#1436](https://github.com/microsoft/STL/pull/1436) view `ranges::join_view`
    + [#1731](https://github.com/microsoft/STL/pull/1731) view `ranges::split_view`
    + [#1748](https://github.com/microsoft/STL/pull/1748) Define `__cpp_lib_ranges` and declare victory!
    + Completes support for the 23 proposals and 35 LWG issues listed in [this GH issue comment](https://github.com/microsoft/STL/issues/39#issue-490091723).
  * [P0980R1](https://wg21.link/P0980R1) [#1502](https://github.com/microsoft/STL/pull/1502) `constexpr` `std::string`
    + Initially supported for MSVC only; will be supported for Clang after [LLVM-48606](https://bugs.llvm.org/show_bug.cgi?id=48606) is resolved.
  * [P1004R2](https://wg21.link/P1004R2) [#1407](https://github.com/microsoft/STL/pull/1407) [#1690](https://github.com/microsoft/STL/pull/1690) [#1698](https://github.com/microsoft/STL/pull/1698) `constexpr` `std::vector`
    + Initially supported for MSVC only; see note for `constexpr` `std::string`.
  * [P1208R6](https://wg21.link/P1208R6) [#664](https://github.com/microsoft/STL/pull/664) `<source_location>`
    + Initially supported for MSVC only; will be supported for Clang after it implements `consteval` (see [Clang's C++20 status](https://clang.llvm.org/cxx_status.html#cxx20)).
  * [P1502R1](https://wg21.link/P1502R1) [#1567](https://github.com/microsoft/STL/pull/1567) [#1692](https://github.com/microsoft/STL/pull/1692) Standard Library Header Units
    + Initially supported for MSVC only; will be supported for Clang after it implements C++20 modules (see [Clang's C++20 status](https://clang.llvm.org/cxx_status.html#cxx20)).
  * [P1614R2](https://wg21.link/P1614R2) [#1602](https://github.com/microsoft/STL/pull/1602) [#1678](https://github.com/microsoft/STL/pull/1678) Adding Spaceship `<=>` To The Library
- Merged LWG issue resolutions:
  * [LWG-3171](https://wg21.link/lwg3171) [#1573](https://github.com/microsoft/STL/pull/1573) LWG-2989 breaks `directory_entry` stream insertion
  * [LWG-3449](https://wg21.link/lwg3449) [#1457](https://github.com/microsoft/STL/pull/1457) `take_view` and `take_while_view`'s *`sentinel`*`<false>` not comparable with their const iterator
  * [LWG-3466](https://wg21.link/lwg3466) [#1572](https://github.com/microsoft/STL/pull/1572) Specify the requirements for `promise`/`future`/`shared_future` consistently
- Fixed bugs:
  * Fixed regex character class behavior with `regex::icase`. [#1503](https://github.com/microsoft/STL/pull/1503)
  * Fixed compiler errors when calling `std::equal()` with user-defined contiguous iterators. [#1527](https://github.com/microsoft/STL/pull/1527)
  * Fixed `boolalpha` extraction to be case-sensitive again. [#1543](https://github.com/microsoft/STL/pull/1543) [#1570](https://github.com/microsoft/STL/pull/1570) (This was a regression in VS 2019 16.8 caused by [#1168](https://github.com/microsoft/STL/pull/1168).)
  * Fixed a compiler error when calling `std::fill()` with `volatile byte*`. [#1557](https://github.com/microsoft/STL/pull/1557)
  * Fixed `ranges::unique` to correctly handle inputs that are already unique. [#1561](https://github.com/microsoft/STL/pull/1561)
  * Fixed compiler errors, specific to Clang targeting ARM64, in `<atomic>` and `<bit>`, related to compiler intrinsics. [#1505](https://github.com/microsoft/STL/pull/1505)
  * Fixed C++20 mode to remove old `std::allocator` members that were deprecated in C++17. (As usual, fine-grained and coarse-grained escape hatches are available for this removal.) [#1585](https://github.com/microsoft/STL/pull/1585)
  * Fixed an inaccurate approximation in `binomial_distribution`. [#1531](https://github.com/microsoft/STL/pull/1531)
  * Fixed incorrect `min`/`max` values for several `<random>` distributions. [#1601](https://github.com/microsoft/STL/pull/1601)
  * Fixed incorrect behavior in `gamma_distribution::param_type::operator==`. [#1601](https://github.com/microsoft/STL/pull/1601)
  * Fixed a regression in VS 2019 16.6 caused by [#423](https://github.com/microsoft/STL/pull/423), where `__declspec(dllexport)`ing a class derived from `unordered_map` or `unordered_set` would fail to compile with a `static_assert`. [#1639](https://github.com/microsoft/STL/pull/1639)
  * Fixed compiler errors in `ranges::uninitialized_copy`, `ranges::uninitialized_copy_n`, `ranges::uninitialized_move`, and `ranges::uninitialized_move_n` when attempting to use `memcpy` for efficiency. [#1548](https://github.com/microsoft/STL/pull/1548)
  * Fixed incorrect behavior in `ranges::uninitialized_value_construct` and `ranges::uninitialized_value_construct_n` when attempting to use `memset` for efficiency. [#1700](https://github.com/microsoft/STL/pull/1700)
  * Fixed `year_month_day_last::day()` to return a valid-but-unspecified value for `!ok()` dates, as required by the Standard. [#1663](https://github.com/microsoft/STL/pull/1663)
  * Fixed a regression in VS 2019 16.7 caused by [#309](https://github.com/microsoft/STL/pull/309), where `<memory>` would fail to compile with `/std:c++latest` [`/Zc:alignedNew-`](https://docs.microsoft.com/en-us/cpp/build/reference/zc-alignednew?view=msvc-160). [#1689](https://github.com/microsoft/STL/pull/1689)
  * Fixed incorrect behavior in `get_time()`. [#1620](https://github.com/microsoft/STL/pull/1620)
    + Format specifications without delimiters are now correctly handled, even when a field is all-zero. For example, `"19700405T000006"` can now be parsed with `"%Y%m%dT%H%M%S"`.
    + Literal matching (outside of `'%'` conversion specifications) is now case-insensitive.
    + If the stream ends during literal matching, `ios_base::eofbit | ios_base::failbit` is now set.
    + Incomplete conversion specifications (e.g. `'%'` appearing as the last character of a format specification) now result in `ios_base::failbit` instead of literal matching.
    + The seconds field now permits `60` to handle leap seconds.
  * Fixed compiler errors in `ranges::uninitialized_copy` and `ranges::uninitialized_move` when attempting to use `memcpy` for efficiency. [#1713](https://github.com/microsoft/STL/pull/1713)
  * Fixed compiler errors where the `ranges::uninitialized_meow()` algorithms assumed that `<algorithm>` was included; now they can be called after including only `<memory>`. [#1832](https://github.com/microsoft/STL/pull/1832)
  * Fixed an off-by-default truncation warning in `<complex>` (warning C5219: implicit conversion from `'const int'` to `'const float'`, possible loss of data). [#1722](https://github.com/microsoft/STL/pull/1722)
  * Fixed compiler errors in `make_shared` and `allocate_shared` with `noexcept(false)` destructors. [#1736](https://github.com/microsoft/STL/pull/1736)
  * Fixed compiler errors in an advanced scenario for Standard Library Header Units: using the IDE's build system to perform "dependency scanning" in addition to automatic translation of `#include` to `import`. [#1781](https://github.com/microsoft/STL/pull/1781)
  * Fixed a regression in VS 2019 16.9 caused by [#1336](https://github.com/microsoft/STL/pull/1336), where `<cmath>`'s usage of new compiler intrinsics in `ceil`, `copysign`, `floor`, `round`, and `trunc` would fail to compile with CUDA and the Intel C++ Compiler. [#1886](https://github.com/microsoft/STL/pull/1886)
    + Also backported to VS 2019 16.9.7.
    + Will appear in VS 2019 16.11 Preview 2 (but not 16.11 Preview 1).
    + *Note:* The Intel C++ Compiler remains unsupported by MSVC.
- Improved performance:
  * `countr_zero()` and `countr_one()` in `<bit>` are now faster for `uint8_t` and `uint16_t`. [#1540](https://github.com/microsoft/STL/pull/1540)
  * `atomic` locks on x86/x64 now use the `_mm_pause` intrinsic with increasing back-off. [#1146](https://github.com/microsoft/STL/pull/1146)
  * Slightly optimized `<charconv>`'s integer `to_chars()` for the bases 3, 5, 6, 7, and 9. [#1622](https://github.com/microsoft/STL/pull/1622)
  * Significantly optimized `<chrono>`'s conversions between `year_month_day` and `sys_days`. [#1634](https://github.com/microsoft/STL/pull/1634) [#1646](https://github.com/microsoft/STL/pull/1646)
  * Extended `std` algorithm optimizations to `std::ranges` algorithms and generalized those optimizations from pointers to contiguous iterators. [#1433](https://github.com/microsoft/STL/pull/1433) [#1772](https://github.com/microsoft/STL/pull/1772)
- Enhanced behavior:
  * Added `header-units.json`, a file that will tell the compiler which headers are eligible to be automatically treated as header units at the user's request. (That is, there will be a compiler option allowing `#include <vector>` to be treated as `import <vector>;` without changing the source code.) [#1545](https://github.com/microsoft/STL/pull/1545)
  * Added `[[nodiscard]]` to several member functions in `<hash_map>` and `<hash_set>`, even though these non-Standard headers are deprecated and will be removed soon. [#1574](https://github.com/microsoft/STL/pull/1574)
  * Added `static_assert(is_clock_v<Clock>);` as required by [N4878](https://wg21.link/N4878) [thread.req.paramname]/1. [#1687](https://github.com/microsoft/STL/pull/1687)
  * `<coroutine>` is now supported in C++14 mode and C++17 mode; the new `/await:strict` compiler option activates this "downlevel" support. [#1730](https://github.com/microsoft/STL/pull/1730)
    + `<coroutine>` remains supported in C++20 mode with no additional compiler options.
  * Added the STL's visualizers to this repo, see `stl/debugger/STL.natvis`. [#1720](https://github.com/microsoft/STL/pull/1720)
    + Significantly improved the visualizer for `coroutine_handle`. [#1785](https://github.com/microsoft/STL/pull/1785)
    + Added a visualizer for `span`. [#1774](https://github.com/microsoft/STL/pull/1774)
    + Added visualizers for new `<chrono>` types. [#1773](https://github.com/microsoft/STL/pull/1773)
    + Added visualizers for `strong_ordering`, `weak_ordering`, and `partial_ordering`. [#1855](https://github.com/microsoft/STL/pull/1855)
  * Generalized `<complex>`'s 80-bit `long double` detection logic to work with Clang in addition to the Intel C++ Compiler. [#1728](https://github.com/microsoft/STL/pull/1728)
    + *Note:* 80-bit `long double` remains unsupported by MSVC.
- Improved test coverage:
  * Added test coverage for CUDA 10.1 Update 2. [#1519](https://github.com/microsoft/STL/pull/1519) [#1539](https://github.com/microsoft/STL/pull/1539)
  * Accelerated the test for [P1502R1](https://wg21.link/P1502R1) Standard Library Header Units by building the header units in parallel, using `/MP`. [#1529](https://github.com/microsoft/STL/pull/1529)
  * The test harness now builds all tests for ARM and ARM64. [#1505](https://github.com/microsoft/STL/pull/1505)
    + This is build-only; the goal of running tests on ARM and ARM64 is tracked by [#820](https://github.com/microsoft/STL/issues/820).
    + Clang is supported for ARM64 only, not ARM.
  * Updated the `libcxx` test suite. [#1594](https://github.com/microsoft/STL/pull/1594)
  * Added more test coverage for the `default_initializable` concept. [#1604](https://github.com/microsoft/STL/pull/1604)
- Code cleanups:
  * Removed compiler bug workarounds. [#1521](https://github.com/microsoft/STL/pull/1521) [#1711](https://github.com/microsoft/STL/pull/1711) [#1841](https://github.com/microsoft/STL/pull/1841)
  * Improved formatting with clang-format 11. [#1521](https://github.com/microsoft/STL/pull/1521)
  * CUDA 10.1 Update 2 is now required, allowing the STL to unconditionally use `if constexpr` for compiler throughput and code clarity. [#1544](https://github.com/microsoft/STL/pull/1544)
  * Updated `<charconv>`'s product/test code to be more compatible with libc++. [#1670](https://github.com/microsoft/STL/pull/1670)
  * Rearranged `[[nodiscard]]` attributes to appear before `__declspec` specifications for functions (otherwise, `[[nodiscard]]` is ignored). [#1703](https://github.com/microsoft/STL/pull/1703)
  * Updated the Standard Library Header Units test now that the compiler supports attributes in modules. [#1747](https://github.com/microsoft/STL/pull/1747)
  * Suppressed a harmless warning in test code after MSVC implemented `constinit`. [#1611](https://github.com/microsoft/STL/pull/1611)
  * Renamed a few internal identifiers to be `_Ugly`, following the Standard's strict requirements. [#1743](https://github.com/microsoft/STL/pull/1743)
  * The STL now consistently uses SFINAE instead of concepts when `__cpp_lib_concepts` isn't defined. [#1749](https://github.com/microsoft/STL/pull/1749)
  * Removed comments that were citing proposed resolutions for LWG issues, now that those issues have been officially resolved by the February 2021 virtual plenary meeting. [#1686](https://github.com/microsoft/STL/pull/1686)
  * Fixed mysterious LWG issue citations in `<optional>`. [#1788](https://github.com/microsoft/STL/pull/1788)
- Infrastructure improvements:
  * Updated dependencies. [#1521](https://github.com/microsoft/STL/pull/1521) [#1577](https://github.com/microsoft/STL/pull/1577) [#1636](https://github.com/microsoft/STL/pull/1636) [#1711](https://github.com/microsoft/STL/pull/1711)
    + Updated build compiler to VS 2019 16.10 Preview 1 (now required).
    + Updated Clang to 11.0.0 (now required).
    + Updated vcpkg for Boost 1.75.0 (now required).
    + Updated CMake to 3.19 (now required).
    + Updated Ninja to 1.10.2.
    + Updated Python to 3.9.2.
  * Accelerated the CI with partial clones, shallow clones, and sparse checkouts. [#1513](https://github.com/microsoft/STL/pull/1513) [#1605](https://github.com/microsoft/STL/pull/1605)
  * Fixed reliability issues in the `parallelize` tool, which is used to run `clang-format` on all files in the codebase. [#1632](https://github.com/microsoft/STL/pull/1632)
  * Skipped a flaky test in the legacy `tr1` test suite. [#1697](https://github.com/microsoft/STL/pull/1697)
  * We now use GitHub Actions to update the [Status Chart](https://microsoft.github.io/STL/) every day. [#1769](https://github.com/microsoft/STL/pull/1769)
  * The test harness now runs the Standard Library Header Units test in a "parallelism group", which should make the CI system more reliable. [#1776](https://github.com/microsoft/STL/pull/1776)
- Updated `_MSVC_STL_UPDATE`. [#1535](https://github.com/microsoft/STL/pull/1535) [#1552](https://github.com/microsoft/STL/pull/1552) [#1626](https://github.com/microsoft/STL/pull/1626) [#1708](https://github.com/microsoft/STL/pull/1708) [#1801](https://github.com/microsoft/STL/pull/1801)

# VS 2019 16.9
- Merged C++20 features:
  * [P0339R6](https://wg21.link/P0339R6) [#1311](https://github.com/microsoft/STL/pull/1311) `polymorphic_allocator<>`
  * [P0660R10](https://wg21.link/P0660R10) [#1196](https://github.com/microsoft/STL/pull/1196) `<stop_token>` And `jthread`
  * [P0768R1](https://wg21.link/P0768R1) [#1370](https://github.com/microsoft/STL/pull/1370) Library Support For The Spaceship Comparison Operator `<=>`
    + This feature was mostly implemented in VS 2019 16.0; it's now complete with the addition of the spaceship customization point objects `strong_order`, `weak_order`, `partial_order`, `compare_strong_order_fallback`, `compare_weak_order_fallback`, and `compare_partial_order_fallback`.
  * [P1007R3](https://wg21.link/P1007R3) [#1306](https://github.com/microsoft/STL/pull/1306) `assume_aligned()`
  * [P1020R1](https://wg21.link/P1020R1) [#1315](https://github.com/microsoft/STL/pull/1315) Smart Pointer Creation With Default Initialization
  * [P1771R1](https://wg21.link/P1771R1) [#1495](https://github.com/microsoft/STL/pull/1495) [#1514](https://github.com/microsoft/STL/pull/1514) `[[nodiscard]]` For Constructors
- Merged **partial** C++20 features:
  * [P0355R7](https://wg21.link/P0355R7) `<chrono>` Calendars And Time Zones:
    + [#1341](https://github.com/microsoft/STL/pull/1341) `operator<<(basic_ostream&, const duration&)`
  * [P0896R4](https://wg21.link/P0896R4) Ranges:
    + [#1092](https://github.com/microsoft/STL/pull/1092) [#1265](https://github.com/microsoft/STL/pull/1265) [#1268](https://github.com/microsoft/STL/pull/1268) `common_iterator`
    + [#1271](https://github.com/microsoft/STL/pull/1271) `views::take` and `views::drop` now handle `basic_string_view` as specified in [P1739R4](https://wg21.link/P1739R4).
    + [#1313](https://github.com/microsoft/STL/pull/1313) `ranges::construct_at` and `ranges::destroy_at`
    + [#1164](https://github.com/microsoft/STL/pull/1164) algorithms `ranges::uninitialized_default_construct`, `ranges::uninitialized_default_construct_n`, `ranges::uninitialized_value_construct`, `ranges::uninitialized_value_construct_n`, `ranges::uninitialized_fill`, `ranges::uninitialized_fill_n`, `ranges::uninitialized_copy`, `ranges::uninitialized_copy_n`, `ranges::uninitialized_move_n`
    + [#1281](https://github.com/microsoft/STL/pull/1281) Changes to the stream iterators (`istream_iterator`, `ostream_iterator`, `istreambuf_iterator`, and `ostreambuf_iterator`) to model the C++20 iterator concepts
    + [#1366](https://github.com/microsoft/STL/pull/1366) view `ranges::drop_while_view`
    + [#1406](https://github.com/microsoft/STL/pull/1406) view `ranges::elements_view`
    + [#1334](https://github.com/microsoft/STL/pull/1334) view `ranges::istream_view`
    + [#1372](https://github.com/microsoft/STL/pull/1372) view `ranges::take_while_view`
    + [#1305](https://github.com/microsoft/STL/pull/1305) `views::common`
    + [#1375](https://github.com/microsoft/STL/pull/1375) `views::counted`
  * [P1502R1](https://wg21.link/P1502R1) Standard Library Header Units:
    + [#1388](https://github.com/microsoft/STL/pull/1388) [#1396](https://github.com/microsoft/STL/pull/1396) Added test coverage. This found blocking compiler bugs that are being fixed; see [#1694](https://github.com/microsoft/STL/issues/1694) for their current status.
- Merged LWG issue resolutions:
  * [LWG-3036](https://wg21.link/lwg3036) [#1455](https://github.com/microsoft/STL/pull/1455) `polymorphic_allocator::destroy` is extraneous
  * [LWG-3117](https://wg21.link/lwg3117) [#1493](https://github.com/microsoft/STL/pull/1493) Missing `packaged_task` deduction guides
  * [LWG-3170](https://wg21.link/lwg3170) [#1501](https://github.com/microsoft/STL/pull/1501) `is_always_equal` added to `std::allocator` makes the standard library treat derived types as always equal
  * [LWG-3211](https://wg21.link/lwg3211) [#1460](https://github.com/microsoft/STL/pull/1460) `std::tuple<>` should be trivially constructible
  * [LWG-3448](https://wg21.link/lwg3448) [#1458](https://github.com/microsoft/STL/pull/1458) `transform_view`'s *`sentinel`*`<false>` not comparable with *`iterator`*`<true>`
  * [LWG-3460](https://wg21.link/lwg3460) [#1452](https://github.com/microsoft/STL/pull/1452) Unimplementable `noop_coroutine_handle` guarantees
  * [LWG-3464](https://wg21.link/lwg3464) [#1483](https://github.com/microsoft/STL/pull/1483) `istream::gcount()` can overflow
- Fixed bugs:
  * Fixed the `invocable_r` family of type traits to handle C++17 deferred temporary materialization. [#1282](https://github.com/microsoft/STL/pull/1282)
  * Fixed a compiler error in `atomic_ref<[u]int8_t>::operator--(int)`. [#1303](https://github.com/microsoft/STL/pull/1303)
  * Removed non-Standard implicitly converting constructors from `complex`. [#1294](https://github.com/microsoft/STL/pull/1294)
  * Enabled `constexpr` destruction of `memory_resource`. [#1314](https://github.com/microsoft/STL/pull/1314)
  * `std::filesystem::create_directories()` now throws an exception (or fails with an `error_code`) when called with an empty `path`. [#1285](https://github.com/microsoft/STL/pull/1285)
  * Fixed compiler errors (with clang-tidy and IntelliSense-in-Clang-mode) caused by `intrin0.h` including `intrin.h`, which no longer happens. [#1300](https://github.com/microsoft/STL/issues/1300)
  * Fixed undefined behavior and incorrect results in `geometric_distribution`, `poisson_distribution`, `binomial_distribution`, and `gamma_distribution`. [#1159](https://github.com/microsoft/STL/pull/1159)
  * Fixed incorrect results (infinity and NaN) in `normal_distribution`, `lognormal_distribution`, `fisher_f_distribution`, and `student_t_distribution`. [#1228](https://github.com/microsoft/STL/pull/1228)
  * Fixed `bind_front()` to determine its return type from the decayed types of its arguments. [#1293](https://github.com/microsoft/STL/pull/1293)
  * Fixed `pow(complex, arithmetic)` to strictly follow the Standard's rules and return correct results. [#1299](https://github.com/microsoft/STL/pull/1299)
  * Fixed `_Node_handle` - the internal class template that reifies the Standard's _`node-handle`_ family of exposition-only types - to destroy contained values with an allocator rebound to the value type instead of to the type of the node. [#1310](https://github.com/microsoft/STL/pull/1310)
  * Fixed overflow when converting extreme relative times (like `duration::max()`) to absolute times in `condition_variable_any::wait_for()`, `condition_variable::wait_for()`, `recursive_timed_mutex::try_lock_for()`, `shared_timed_mutex::try_lock_for()`, `shared_timed_mutex::try_lock_shared_for()`, `this_thread::sleep_for()`, and `timed_mutex::try_lock_for()`. [#1371](https://github.com/microsoft/STL/pull/1371)
  * Fixed a compiler error when compiling `<experimental/generator>` in `/kernel` mode. [#1373](https://github.com/microsoft/STL/pull/1373)
  * Fixed `std::atomic_init`; C++20 deprecated it (which we previously implemented) and changed its effects to be equivalent to a relaxed store (which we previously missed). [#1090](https://github.com/microsoft/STL/pull/1090)
  * Fixed `get_time()` to correctly handle format specifications without delimiters; for example, `"20201029"` can now be parsed with `"%Y%m%d"`. [#1280](https://github.com/microsoft/STL/pull/1280)
    + This fix was incomplete; it was completed by [#1620](https://github.com/microsoft/STL/pull/1620) in VS 2019 16.10.
  * Fixed the ordered associative containers (`map`, `multimap`, `set`, `multiset`) so that their move constructors and move assignment operators don't attempt to swap their comparators (which could fail to compile, especially for lambdas which aren't assignable). [#1357](https://github.com/microsoft/STL/pull/1357)
  * Fixed a crash when a user-defined class, deriving from `streambuf`, threw an exception from its constructor. [#1358](https://github.com/microsoft/STL/pull/1358)
  * Fixed two lines in ranges machinery that mistakenly said `noexcept(noexcept(is_nothrow_v))` (which is always `noexcept(true)`). Now they say `noexcept(is_nothrow_v)` as intended. [#1417](https://github.com/microsoft/STL/pull/1417)
  * Marked `hash<coroutine_handle<>>::operator()` as `const`, required by the Standard. [#1423](https://github.com/microsoft/STL/pull/1423)
  * Fixed several issues in `complex` `sqrt()` and `log()`: [#935](https://github.com/microsoft/STL/pull/935)
    + Fixed `sqrt()` overflow for huge inputs.
    + Fixed `sqrt()` inaccuracy for tiny inputs, due to internal underflow.
    + Fixed `log()` inaccuracy for tiny inputs, due to internal underflow.
    + Improved accuracy of `log()` when |z| ~= 1.
    + Fixed `log(complex<float>{1, 0})` for certain combinations of compile-time and run-time settings; now it correctly returns `0`.
    + These correctness fixes have a moderate performance cost, partially mitigated by using hardware FMA when available on x86/x64/arm64.
  * Fixed an AddressSanitizer `new-delete-type-mismatch` issue in `valarray`. [#1496](https://github.com/microsoft/STL/pull/1496)
  * Fixed linker errors on ARM and ARM64 when using atomic waits. [#1507](https://github.com/microsoft/STL/pull/1507)
  * Fixed the exception specification for `basic_string_view`'s (iterator, sentinel) constructor. [#1510](https://github.com/microsoft/STL/pull/1510)
  * Fixed `regex_traits::transform()` to accept arbitrary forward iterators instead of requiring raw pointers. [#1494](https://github.com/microsoft/STL/pull/1494)
  * Fixed a `static_assert` that was preventing `atomic_ref<const T>` from compiling. [#1500](https://github.com/microsoft/STL/pull/1500)
  * Fixed a compiler error when compiling `<atomic>` in C++20 mode with Clang targeting ARM64. [#1509](https://github.com/microsoft/STL/pull/1509)
- Improved performance:
  * Removed unused code for Windows XP (and Server 2003) support, slightly improving runtime performance and decreasing the size of the STL's DLL by 3%. [#1194](https://github.com/microsoft/STL/pull/1194) [#1325](https://github.com/microsoft/STL/pull/1325) [#1397](https://github.com/microsoft/STL/pull/1397)
  * Optimized `<charconv>` `from_chars()` by simplifying how it assembles floating-point values, and by using the branchless rounding technique that was originally invented for `hex` precision `to_chars()`. [#1220](https://github.com/microsoft/STL/pull/1220)
  * Changed `vector`'s move constructor to be more optimizer-friendly. [#1330](https://github.com/microsoft/STL/pull/1330)
  * Optimized the `fill` family of algorithms (including `fill_n`, the `uninitialized_` forms, and the `ranges::` forms) to use `memset` when setting scalars to all-bits-zero. [#1273](https://github.com/microsoft/STL/pull/1273)
  * Used new compiler intrinsics in `<cmath>`'s `float` and `long double` overloads of `ceil`, `copysign`, `floor`, `round`, and `trunc`. [#1336](https://github.com/microsoft/STL/pull/1336)
  * The range adaptor closure objects for `views::filter` and `views::transform` now properly move from their stashed function objects when possible. [#1410](https://github.com/microsoft/STL/pull/1410)
  * The spaceship customization point objects `strong_order` and `weak_order` now compare floating-point values without branching on the sign bit. [#1475](https://github.com/microsoft/STL/pull/1475)
- Enhanced behavior:
  * Changed `_Execute_once()`, an internal helper function, to be compatible with XFG, an enhanced version of the Control Flow Guard feature. [#1318](https://github.com/microsoft/STL/pull/1318) [#1356](https://github.com/microsoft/STL/pull/1356)
  * Added checks to `optional::operator*` and `optional::operator->` that fire when called on an empty `optional` when `_CONTAINER_DEBUG_LEVEL > 0` (which is implied by `_ITERATOR_DEBUG_LEVEL != 0`). [#1362](https://github.com/microsoft/STL/pull/1362)
  * Header improvements: [#1405](https://github.com/microsoft/STL/pull/1405)
    + `<tuple>` no longer includes `<new>`.
    + Changed most (but not all) C wrapper headers to be ["core headers"](https://github.com/microsoft/STL/wiki/The-Difference-Between-Core-And-Non-Core-Headers).
  * Function objects for operators (`less`, `equal_to`, `greater`, `plus`, etc., and the recently-added `compare_three_way`) now emit `[[nodiscard]]` warnings. [#1474](https://github.com/microsoft/STL/pull/1474)
- Improved throughput:
  * Replaced one use of tag dispatch with `if constexpr`, and changed several uses of type trait structs to variable templates (which the MSVC compiler recognizes and efficiently handles). [#1413](https://github.com/microsoft/STL/pull/1413)
  * Added `::std::` qualification to certain names, improving throughput for extremely large `tuple`s (noticeable with 50+ elements). [#1490](https://github.com/microsoft/STL/pull/1490)
- Improved documentation:
  * Added `llvm-project` and the `--progress` option to the README's instructions for the initial submodule sync. This takes longer (a lot longer), but it simplifies the testing instructions later. [#1441](https://github.com/microsoft/STL/pull/1441)
- Improved test coverage:
  * Added more `<charconv>` `to_chars()` test cases. [#1278](https://github.com/microsoft/STL/pull/1278)
  * Added tests for `get_time()` being called with a format specification that's longer than the stream's contents. [#1326](https://github.com/microsoft/STL/pull/1326)
  * Updated the `libcxx` test suite. [#1090](https://github.com/microsoft/STL/pull/1090)
  * Fixed the range adaptor tests to properly test `const` rvalues. [#1393](https://github.com/microsoft/STL/pull/1393)
  * Overhauled the test harness, improving its performance for both manual and CI runs. (For example, on one machine, testing time decreased from 75 minutes to 60 minutes.) [#1394](https://github.com/microsoft/STL/pull/1394)
  * Added `/analyze:autolog-` to `/analyze:only` test configurations; together, [these compiler options](https://docs.microsoft.com/en-us/cpp/build/reference/analyze-code-analysis?view=msvc-160) run code analysis without producing an object file (`/analyze:only`) and without writing detailed analyzer results to an XML file (`/analyze:autolog-`), as we're simply looking for any warnings from code analysis. [#1434](https://github.com/microsoft/STL/pull/1434)
  * Skipped parts of `tests/std/tests/VSO_0226079_mutex` that could intermittently fail due to `system_clock` time adjustments on virtual machines. [#1473](https://github.com/microsoft/STL/pull/1473)
- Code cleanups:
  * Removed compiler bug workarounds. [#1291](https://github.com/microsoft/STL/pull/1291) [#1327](https://github.com/microsoft/STL/pull/1327) [#1451](https://github.com/microsoft/STL/pull/1451)
  * Removed unused `#include` directives from `stl/src` files, and changed inclusions from `<meow.h>` to `<cmeow>`. [#1270](https://github.com/microsoft/STL/pull/1270)
  * Removed unnecessary macros and a compiler bug workaround. [#1307](https://github.com/microsoft/STL/pull/1307)
  * Removed unnecessary code in `ranges::uninitialized_default_construct_n`. [#1377](https://github.com/microsoft/STL/pull/1377)
  * Changed test code to consistently use `unsigned int` instead of `unsigned`. [#1390](https://github.com/microsoft/STL/pull/1390)
  * Moved helper structs in separately compiled code into unnamed namespaces. [#1398](https://github.com/microsoft/STL/pull/1398)
  * Changed test code to construct `initializer_list` with Standard code, instead of our internal constructor. [#1400](https://github.com/microsoft/STL/pull/1400)
  * Changed test code to always `remove_cvref_t` the argument to `enable_borrowed_range` (because the library doesn't allow user specializations for cv-qualified types or reference types). [#1415](https://github.com/microsoft/STL/pull/1415)
  * Renamed internal `<ranges>` machinery to `_Category_base`, which avoids shadowing the internal `_Iterator_base` used throughout the STL. [#1420](https://github.com/microsoft/STL/pull/1420)
  * Improved the readability of the `<ranges>` "expression-equivalent" machinery by extracting a `constexpr` "strategy" variable. [#1426](https://github.com/microsoft/STL/pull/1426)
  * Removed comments that were citing proposed resolutions for LWG issues, now that those issues have been officially resolved by the November 2020 virtual plenary meeting. [#1456](https://github.com/microsoft/STL/pull/1456)
  * Unified internal machinery for floating-point type traits. [#1442](https://github.com/microsoft/STL/pull/1442)
  * Fixed a comment that was mentioning a non-existent parameter. [#1476](https://github.com/microsoft/STL/pull/1476)
- Infrastructure improvements:
  * Our pre-build code checks ("validate" and "clang-format") now both run even if one fails, and the tests are now skipped when the build fails. (Certainly one of our most leet contributions.) [#1337](https://github.com/microsoft/STL/pull/1337)
  * Accelerated CI tests by dividing them into shards across many machines. [#1414](https://github.com/microsoft/STL/pull/1414)
  * Updated dependencies.
    + Updated build compiler to VS 2019 16.9 Preview 1. [#1290](https://github.com/microsoft/STL/pull/1290) [#1399](https://github.com/microsoft/STL/pull/1399) [#1451](https://github.com/microsoft/STL/pull/1451)
    + Updated Python to 3.9.0. [#1371](https://github.com/microsoft/STL/pull/1371)
- Updated `_MSVC_STL_UPDATE`. [#1272](https://github.com/microsoft/STL/pull/1272) [#1340](https://github.com/microsoft/STL/pull/1340) [#1439](https://github.com/microsoft/STL/pull/1439)

# VS 2019 16.8
- Merged C++20 features:
  * [P0019R8](https://wg21.link/P0019R8) [#843](https://github.com/microsoft/STL/pull/843) `atomic_ref`
  * [P0528R3](https://wg21.link/P0528R3) [#1029](https://github.com/microsoft/STL/pull/1029) Atomic Compare-And-Exchange With Padding Bits (for MSVC; Clang support is pending compiler intrinsics, see [LLVM-46685](https://bugs.llvm.org/show_bug.cgi?id=46685))
  * Completed [P0553R4](https://wg21.link/P0553R4) and [P0556R3](https://wg21.link/P0556R3) [#795](https://github.com/microsoft/STL/pull/795) by adding MSVC support for the functions in `<bit>` that were previously only supported when compiling with Clang (`bit_ceil`, `bit_floor`, `bit_width`, `countl_one`, `countl_zero`, `countr_one`, `countr_zero`, `has_single_bit`, `popcount`, `rotl`, and `rotr`).
  * Completed [P0811R3](https://wg21.link/P0811R3) [#1048](https://github.com/microsoft/STL/pull/1048) `midpoint()`, `lerp()` by adding `constexpr` support and improving handling of infinite arguments.
  * [P0912R5](https://wg21.link/P0912R5) [#894](https://github.com/microsoft/STL/pull/894) [#961](https://github.com/microsoft/STL/pull/961) [#1204](https://github.com/microsoft/STL/pull/1204) Library Support For Coroutines
  * [P1001R2](https://wg21.link/P1001R2) [#1111](https://github.com/microsoft/STL/pull/1111) `execution::unseq`
  * [P1032R1](https://wg21.link/P1032R1) [#491](https://github.com/microsoft/STL/pull/491) [#861](https://github.com/microsoft/STL/pull/861) Miscellaneous `constexpr`
  * [P1065R2](https://wg21.link/P1065R2) [#703](https://github.com/microsoft/STL/pull/703) `constexpr` INVOKE
  * Completed [P1135R6](https://wg21.link/P1135R6) The C++20 Synchronization Library:
    + This feature adds a new satellite DLL "`atomic_wait`".
    + [#593](https://github.com/microsoft/STL/pull/593) [#1143](https://github.com/microsoft/STL/pull/1143) [#1179](https://github.com/microsoft/STL/pull/1179) `std::atomic::wait`
    + [P1644R0](https://wg21.link/P1644R0) [#1136](https://github.com/microsoft/STL/pull/1136) Adding wait/notify To `atomic<shared_ptr<T>>`, `atomic<weak_ptr<T>>`
    + [#1057](https://github.com/microsoft/STL/pull/1057) `<barrier>`, `<latch>`, and `<semaphore>`
- Merged **partial** C++20 features:
  * [P0896R4](https://wg21.link/P0896R4) Ranges:
    + [#888](https://github.com/microsoft/STL/pull/888) algorithm `ranges::move`
    + [#892](https://github.com/microsoft/STL/pull/892) algorithm `ranges::is_permutation`
    + [#896](https://github.com/microsoft/STL/pull/896) algorithm `ranges::search`
    + [#904](https://github.com/microsoft/STL/pull/904) algorithms `ranges::fill` and `ranges::fill_n`
    + [#905](https://github.com/microsoft/STL/pull/905) algorithms `ranges::generate` and `ranges::generate_n`
    + [#914](https://github.com/microsoft/STL/pull/914) algorithm `ranges::search_n`
    + [#915](https://github.com/microsoft/STL/pull/915) algorithms `ranges::is_sorted` and `ranges::is_sorted_until`
    + [#916](https://github.com/microsoft/STL/pull/916) algorithms `ranges::min`, `ranges::max`, `ranges::minmax`, `ranges::clamp`, `ranges::min_element`, `ranges::max_element`, and `ranges::minmax_element`
    + [#917](https://github.com/microsoft/STL/pull/917) algorithms `ranges::lower_bound`, `ranges::upper_bound`, `ranges::equal_range`, and `ranges::binary_search`
    + [#918](https://github.com/microsoft/STL/pull/918) algorithm `ranges::swap_ranges`
    + [#925](https://github.com/microsoft/STL/pull/925) concepts `std::permutable` and `std::sortable`
    + [#930](https://github.com/microsoft/STL/pull/930) algorithms `ranges::is_heap`, `ranges::is_heap_until`, `ranges::make_heap`, `ranges::push_heap`, `ranges::pop_heap`, and `ranges::sort_heap`
    + [#941](https://github.com/microsoft/STL/pull/941) algorithm `ranges::transform`
    + [#976](https://github.com/microsoft/STL/pull/976) algorithms `ranges::is_partitioned`, `ranges::partition`, `ranges::partition_copy`, and `ranges::partition_point`
    + [#983](https://github.com/microsoft/STL/pull/983) algorithms `ranges::replace`, `ranges::replace_copy`, and `ranges::replace_copy_if`
    + [#984](https://github.com/microsoft/STL/pull/984) algorithm `ranges::replace_if`
    + [#1005](https://github.com/microsoft/STL/pull/1005) algorithms `ranges::remove`, `ranges::remove_if`, `ranges::remove_copy`, and `ranges::remove_copy_if`
    + [#1026](https://github.com/microsoft/STL/pull/1026) algorithm `ranges::copy_backward`
    + [#1028](https://github.com/microsoft/STL/pull/1028) algorithm `ranges::reverse` (vectorized like `std::reverse`)
    + [#1039](https://github.com/microsoft/STL/pull/1039) algorithms `ranges::unique` and `ranges::unique_copy`
    + [#1044](https://github.com/microsoft/STL/pull/1044) Concept `mergeable`, and algorithms `ranges::includes`, `ranges::set_difference`, `ranges::set_intersection`, `ranges::set_symmetric_difference`, and `ranges::set_union`
    + [#1052](https://github.com/microsoft/STL/pull/1052) algorithms `ranges::sample` and `ranges::shuffle`
    + [#1053](https://github.com/microsoft/STL/pull/1053) algorithm `ranges::move_backward`
    + [#1063](https://github.com/microsoft/STL/pull/1063) algorithm `ranges::nth_element`
    + [#1073](https://github.com/microsoft/STL/pull/1073) algorithms `ranges::rotate` and `ranges::rotate_copy`
    + [#1076](https://github.com/microsoft/STL/pull/1076) range access function `ranges::ssize`
    + [#1081](https://github.com/microsoft/STL/pull/1081) algorithm `ranges::lexicographical_compare`
    + [#1083](https://github.com/microsoft/STL/pull/1083) iterator adaptor `counted_iterator`
    + [#1095](https://github.com/microsoft/STL/pull/1095) algorithm `ranges::reverse_copy` (vectorized like `std::reverse_copy`)
    + [#1099](https://github.com/microsoft/STL/pull/1099) algorithms `ranges::next_permutation` and `ranges::prev_permutation`
    + [#1101](https://github.com/microsoft/STL/pull/1101) algorithm `ranges::merge`
    + [#1127](https://github.com/microsoft/STL/pull/1127) algorithm `ranges::sort`
    + [#1132](https://github.com/microsoft/STL/pull/1132) view `ranges::ref_view`
    + [#1137](https://github.com/microsoft/STL/pull/1137) algorithm `ranges::uninitialized_move`
    + [#1201](https://github.com/microsoft/STL/pull/1201) range factories `views::empty` and `views::single`
    + [#1229](https://github.com/microsoft/STL/pull/1229) range adaptors `views::all` and `views::reverse`
    + [#1231](https://github.com/microsoft/STL/pull/1231) algorithms `ranges::partial_sort` and `ranges::partial_sort_copy`
    + [#1245](https://github.com/microsoft/STL/pull/1245) [P1391R4](https://wg21.link/P1391R4) Range Constructor For `string_view`
    + [#1252](https://github.com/microsoft/STL/pull/1252) range adaptor `views::filter`
    + [#1253](https://github.com/microsoft/STL/pull/1253) range adaptors `views::drop` and `views::take`
    + [#1258](https://github.com/microsoft/STL/pull/1258) range adaptor `views::transform`
- Merged LWG issue resolutions:
  * [LWG-1203](https://wg21.link/lwg1203) [#1225](https://github.com/microsoft/STL/pull/1225) More useful rvalue stream insertion
  * [LWG-2597](https://wg21.link/lwg2597) [#884](https://github.com/microsoft/STL/pull/884) `std::log` misspecified for complex numbers
  * [LWG-3070](https://wg21.link/lwg3070) [#923](https://github.com/microsoft/STL/pull/923) `path::lexically_relative` causes surprising results if a filename can also be a root-name
- Fixed bugs:
  * `variant` no longer emits warnings about narrowing/sign conversions when determining which alternative should be activated for a given initializer. (Warnings can still be emitted by the chosen initialization; that's intentional and desirable.) [#858](https://github.com/microsoft/STL/pull/858)
  * `condition_variable_any` now correctly unlocks-and-relocks the lock argument to timed wait functions when given a non-positive relative timeout or absolute time in the past. [#685](https://github.com/microsoft/STL/pull/685)
  * `std::pow` is now templated to handle integral and floating-point types as required by C++11 and later. For example, `std::pow(float, int)` previously returned `float` and now returns `double`. [#903](https://github.com/microsoft/STL/pull/903)
  * Removed a bogus overload of `ranges::copy_n` that wasn't supposed to exist and wouldn't have compiled. [#957](https://github.com/microsoft/STL/pull/957)
  * `filesystem_error` now transcodes wide characters with no equivalent in the current locale to replacement characters instead of failing and throwing `system error`. [#1010](https://github.com/microsoft/STL/pull/1010)
  * Fixed `0 <=> partial_ordering::unordered` to return the correct value, and improved `<compare>` codegen. [#1049](https://github.com/microsoft/STL/pull/1049)
  * `discrete_distribution` no longer yields invalid results when its parameters sum very close to, but not equal to 1. [#1025](https://github.com/microsoft/STL/pull/1025)
  * `move_iterator::current` is no longer inadvertently a `protected` data member - it has become properly `private` and been renamed. [#1080](https://github.com/microsoft/STL/pull/1080)
  * Range algorithms no longer mishandle pointer-to-member predicates and projections when they are larger than `void*`. [#1091](https://github.com/microsoft/STL/pull/1091)
  * The `slice_array`, `gslice_array`, `mask_array`, and `indirect_array` helpers defined in `<valarray>` now have proper copy constructors and copy assignment operators. [#988](https://github.com/microsoft/STL/pull/988)
  * Fixed a bug in `ranges::iter_swap` that would cause it to sometimes drop one of the "swapped" values on the floor. [#1072](https://github.com/microsoft/STL/pull/1072)
  * `weak_ptr` conversions now preserve control blocks for expired objects. [#1104](https://github.com/microsoft/STL/pull/1104)
  * Fixed `<bit>`'s `countl_zero` to correctly use the `bsr` instruction as a fallback for old CPUs that don't support the `lzcnt` instruction. [#1108](https://github.com/microsoft/STL/pull/1108) [#1166](https://github.com/microsoft/STL/pull/1166)
  * Fixed `partial_sort_copy` to perform only operations that are required by the Standard to compile. [#1088](https://github.com/microsoft/STL/pull/1088)
  * Fixed `deque::erase(iter, iter)` to no longer perform self-move-assignments when called with an empty range. [#1148](https://github.com/microsoft/STL/pull/1148)
  * Fixed `coroutine_handle<>::resume` and `coroutine_handle<>::operator()` to allow exceptions to be thrown from coroutines. [#1182](https://github.com/microsoft/STL/pull/1182)
  * Fixed `piecewise_constant_distribution` and `piecewise_linear_distribution` to return correctly distributed values. [#1032](https://github.com/microsoft/STL/pull/1032)
  * Fixed `deque` (and therefore `queue` and `stack`) compiler errors in unusual scenarios where `iter + int` and `iter - int` would invoke an unexpected operator overload. [#1161](https://github.com/microsoft/STL/pull/1161)
  * Fixed `any` and `atomic` compiler errors when building with [`/Zc:noexceptTypes-`](https://docs.microsoft.com/en-us/cpp/build/reference/zc-noexcepttypes?view=msvc-160). [#1150](https://github.com/microsoft/STL/pull/1150)
  * Fixed `<charconv>` hexfloat `from_chars()` to correctly handle numbers like `"0.fffffffffffff8p-1022"` which are just below `numeric_limits<Floating>::min()`. [#934](https://github.com/microsoft/STL/pull/934)
  * Changed `shared_ptr`'s atomic functions to use `SRWLOCK` instead of a naive spinlock, fixing priority inversion and improving performance. [#1200](https://github.com/microsoft/STL/pull/1200)
  * Fixed incorrect constants that were producing incorrect results for `cosh()` and `sinh()`. [#1156](https://github.com/microsoft/STL/pull/1156)
  * Fixed 3 bugs in how `ostream << floating_point` handles precision: [#1173](https://github.com/microsoft/STL/pull/1173)
    + Hexfloat output now ignores precision, as required by the Standard.
    + Implemented [LWG-231](https://cplusplus.github.io/LWG/issue231) (resolved in C++11, but overlooked); now, `0` precision for scientific or general notation is directly passed to `sprintf`, instead of being replaced with `6` precision.
    + Negative precision no longer crashes.
  * `get_time()` now ignores case when parsing day and month names, as required by the Standard. [#1168](https://github.com/microsoft/STL/pull/1168) [#1240](https://github.com/microsoft/STL/pull/1240)
  * `<experimental/generator>` now defines an `unhandled_exception()` member function, required for C++20 coroutine promise types, even when `/EHs` isn't being used. [#1219](https://github.com/microsoft/STL/pull/1219)
  * Fixed compiler errors in the "iterator unwrapping" machinery for `counted_iterator`. [#1213](https://github.com/microsoft/STL/pull/1213)
  * `fill` now works correctly with pointers-to-`volatile` integral types. (This change also applies our `memset`/`memcmp` optimizations for `fill`/`equal` a bit more aggressively; they now activate for filling contiguous ranges of `bool` or comparing such with contiguous ranges of single-byte integer types.) [#1160](https://github.com/microsoft/STL/pull/1160)
  * `valarray::operator[]` now verifies its argument is in range when `/D_CONTAINER_DEBUG_LEVEL=1`. [#1247](https://github.com/microsoft/STL/pull/1247)
  * Fixed a compiler error in `<complex>` (introduced in VS 2019 16.7 by [#367](https://github.com/microsoft/STL/pull/367)) when compiling with the Intel C++ Compiler's 80-bit `long double` mode. [#1316](https://github.com/microsoft/STL/pull/1316)
    + *Note:* 80-bit `long double` remains unsupported by MSVC.
- Improved performance:
  * Extended `equal()`'s `memcmp()` optimization to `ranges::equal_to` and arbitrary contiguous iterators. [#831](https://github.com/microsoft/STL/pull/831)
  * `optional` no longer unnecessarily zero-fills its storage when default constructed. [#878](https://github.com/microsoft/STL/pull/878)
  * Improved `span`'s debug codegen by simplifying its representation (as `/std:c++latest` isn't ABI-frozen). [#877](https://github.com/microsoft/STL/pull/877)
  * Use `__iso_volatile_store64` for relaxed atomics on x86, and use `__iso_volatile_store64` unconditionally. [#694](https://github.com/microsoft/STL/pull/694)
  * Enabled more `constexpr` in `<system_error>` using the `[[msvc::noop_dtor]]` attribute we requested from the MSVC compiler front-end. [#1016](https://github.com/microsoft/STL/pull/1016)
  * Hand-vectorized `std::reverse_copy`. [#804](https://github.com/microsoft/STL/pull/804)
  * Refactored the comparison category types into aggregates so they can be passed in registers. [#1065](https://github.com/microsoft/STL/pull/1065)
  * Optimized `std::fill` and `std::fill_n` for `vector<bool>`. [#879](https://github.com/microsoft/STL/pull/879)
  * Applied `DisableThreadLibraryCalls` to all "satellite" DLLs. [#1142](https://github.com/microsoft/STL/pull/1142)
  * Improved debug codegen in `<valarray>` by extracting repeated calls to `size()`. Also improved readability by expanding macros, and avoided unnecessary use of magic statics for non-trivial types. [#1165](https://github.com/microsoft/STL/pull/1165)
  * `vector` now avoids quadratic complexity when its `size()` is near `max_size()` (which is effectively impossible for the default `allocator`, making this an extremely obscure scenario). Now, if geometric growth would exceed `max_size()`, we clamp to `max_size()`. [#1221](https://github.com/microsoft/STL/pull/1221)
- Enhanced behavior:
  * Strengthened `noexcept` for all container iterators. [#1227](https://github.com/microsoft/STL/pull/1227)
  * `basic_string` and `basic_string_view` now enforce the requirement that their character types must be non-array, trivial, standard-layout types. [#1262](https://github.com/microsoft/STL/pull/1262)
- Improved throughput:
  * Simplified `is_function`, `is_object`, `is_member_function_pointer`, `is_member_object_pointer`, and `is_member_pointer`. [#460](https://github.com/microsoft/STL/pull/460)
- Improved documentation:
  * The README's IDE instructions now explain how to use the vcpkg submodule. [#873](https://github.com/microsoft/STL/pull/873)
  * The README's command prompt instructions now explicitly explain how to build both x86 and x64. [#1226](https://github.com/microsoft/STL/pull/1226)
- Improved test coverage:
  * Added test cases for the large integer fallback in `<charconv>` `to_chars()` plain shortest round-trip. [#835](https://github.com/microsoft/STL/pull/835)
  * Future-proofed test code for the upcoming addition of C++20 `std::chrono::last`. [#837](https://github.com/microsoft/STL/pull/837)
  * Enabled more libcxx test coverage for `span`. [#839](https://github.com/microsoft/STL/pull/839)
  * Added test coverage for the new `/Zc:preprocessor` compiler option. [#677](https://github.com/microsoft/STL/pull/677)
  * Added tests for [LWG-3018](https://wg21.link/lwg3018) "`shared_ptr` of function type". [#833](https://github.com/microsoft/STL/pull/833)
  * Fixed "unresolved" tests by linking with [`/MANIFEST:EMBED`](https://docs.microsoft.com/en-us/cpp/build/reference/manifest-create-side-by-side-assembly-manifest?view=msvc-160). [#862](https://github.com/microsoft/STL/pull/862)
  * The test harness now emits a "note" for unsupported locales instead of a warning. [#866](https://github.com/microsoft/STL/pull/866)
  * Prevented failing tests from displaying assertion/crash dialog boxes. Also, the standard output streams of failing tests are no longer lost due to buffering. [#906](https://github.com/microsoft/STL/pull/906)
  * Increased test coverage in the ranges spaceship test by removing compiler bug workarounds. [#852](https://github.com/microsoft/STL/pull/852)
  * Improved ranges test machinery. [#959](https://github.com/microsoft/STL/pull/959)
  * Enabled "multiple translation unit" tests which hadn't been running in the new test infrastructure. These tests detect problems like forgetting to mark header-only non-templated functions as `inline`. [#1109](https://github.com/microsoft/STL/pull/1109)
  * Added a test to verify that `deque::erase(iter, iter)` no longer performs self-move-assignments when called with an empty range. [#1203](https://github.com/microsoft/STL/pull/1203)
  * Removed experimental `/await` from test configurations, and re-enabled various tests now that compiler bugs have been fixed. [#1207](https://github.com/microsoft/STL/pull/1207)
  * Added a test for `<coroutine>` "end-to-end" behavior. [#1215](https://github.com/microsoft/STL/pull/1215)
- Code cleanups:
  * Updated comment to cite [LWG-3446](https://wg21.link/lwg3446). [#841](https://github.com/microsoft/STL/pull/841)
  * Renamed identifiers like `_R1` to `_Rx1`, avoiding any resemblance to macros. [#865](https://github.com/microsoft/STL/pull/865)
  * Added comments to `<execution>`, mentioning the subtle control flow. [#849](https://github.com/microsoft/STL/pull/849)
  * Avoided function-style casts in test code. [#899](https://github.com/microsoft/STL/pull/899)
  * Cleaned up `stl/src`, changing C casts to C++ casts, `0` to `nullptr`, and more. [#900](https://github.com/microsoft/STL/pull/900) [#912](https://github.com/microsoft/STL/pull/912)
  * Added `ranges::_Ubegin` and `ranges::_Uend` internal helper functions to simplify getting "unwrapped" iterators from a range. [#901](https://github.com/microsoft/STL/pull/901)
  * Renamed internal headers to `.hpp` and adjusted `clang-format` to sort them last. [#902](https://github.com/microsoft/STL/pull/902)
  * Simplified comments, as `using _Pred` and `using operator<` weren't necessary to mention. [#977](https://github.com/microsoft/STL/pull/977)
  * Removed compiler workarounds and used braces to construct objects. [#978](https://github.com/microsoft/STL/pull/978) [#1020](https://github.com/microsoft/STL/pull/1020)
  * Improved ranges test machinery to better tolerate `using`-directives. [#979](https://github.com/microsoft/STL/pull/979)
  * Consistently formatted `requires`, preparing for when clang-format becomes aware of concepts. [#999](https://github.com/microsoft/STL/pull/999)
  * Provided comparison operators for `map`, `multimap`, `set`, and `multiset` instead of their internal base class `_Tree`. [#1022](https://github.com/microsoft/STL/pull/1022)
  * Updated the implementations of some of the oldest Range algorithms to match our current style:
    + [#956](https://github.com/microsoft/STL/pull/956) `ranges::copy`
    + [#958](https://github.com/microsoft/STL/pull/958) `ranges::copy_if`
    + [#970](https://github.com/microsoft/STL/pull/970) `ranges::move`
    + [#974](https://github.com/microsoft/STL/pull/974) `ranges::count`
    + [#975](https://github.com/microsoft/STL/pull/975) `ranges::count_if`
    + [#1058](https://github.com/microsoft/STL/pull/1058) the `ranges::find` family
    + [#1060](https://github.com/microsoft/STL/pull/1060) the `ranges::for_each` family
    + [#1061](https://github.com/microsoft/STL/pull/1061) the `ranges::all_of` family
    + [#1062](https://github.com/microsoft/STL/pull/1062) `ranges::swap_ranges` and `ranges::distance`
  * Took advantage of some of the clang-format changes in LLVM 10 to keep our codebase looking nice. [#1075](https://github.com/microsoft/STL/pull/1075)
  * Removed unnecessary `std::` qualification from product and test code. [#1119](https://github.com/microsoft/STL/pull/1119)
  * Cleaned up compiler bug workarounds, which will be possible to remove in the near future. [#1191](https://github.com/microsoft/STL/pull/1191)
  * Worked around some IntelliSense bugs in the concepts-enabled C++20 parts of the STL. [#1216](https://github.com/microsoft/STL/pull/1216)
  * Removed an unnecessary compiler option `/d2Zi+` from `CMakeLists.txt`. [#1218](https://github.com/microsoft/STL/pull/1218)
  * Consistently use `conjunction_v` for short-circuiting in conditional `explicit` clauses. [#1241](https://github.com/microsoft/STL/pull/1241)
  * Avoided null pointer constants masquerading as integers by replacing `0` with `nullptr` in a great many places. [#1250](https://github.com/microsoft/STL/pull/1250)
- Infrastructure improvements:
  * Updated dependencies.
    + Updated build compiler to VS 2019 16.8 Preview 1. [#851](https://github.com/microsoft/STL/pull/851) [#911](https://github.com/microsoft/STL/pull/911) [#1015](https://github.com/microsoft/STL/pull/1015) [#1153](https://github.com/microsoft/STL/pull/1153) [#1185](https://github.com/microsoft/STL/pull/1185)
    + Updated vcpkg to 2020.06. [#1042](https://github.com/microsoft/STL/pull/1042)
  * `CMakeLists.txt` now defaults to using our `vcpkg` submodule, simplifying our build process. [#1124](https://github.com/microsoft/STL/pull/1124)
  * Removed a timing assumption from `test_atomic_wait.hpp` that was causing intermittent test failures.
  * Added `/analyze` to PR/CI builds, and fixed the resulting warnings. [#1009](https://github.com/microsoft/STL/pull/1009)
  * Enhanced our Code Format Validation check to detect lines exceeding 120 columns, and cleaned up a few occurrences in areas where clang-format had been suppressed. [#1214](https://github.com/microsoft/STL/pull/1214)
- Updated `_MSVC_STL_UPDATE`. [#897](https://github.com/microsoft/STL/pull/897) [#989](https://github.com/microsoft/STL/pull/989) [#1144](https://github.com/microsoft/STL/pull/1144)

# VS 2019 16.7
- Merged C++20 features:
  * [P0415R1](https://wg21.link/P0415R1) [#367](https://github.com/microsoft/STL/pull/367) `constexpr` For `<complex>` (Again)
  * [P0476R2](https://wg21.link/P0476R2) [#583](https://github.com/microsoft/STL/pull/583) `<bit>` `bit_cast`
  * [P0586R2](https://wg21.link/P0586R2) [#621](https://github.com/microsoft/STL/pull/621) Integer Comparison Functions
  * [P0674R1](https://wg21.link/P0674R1) [#309](https://github.com/microsoft/STL/pull/309) `make_shared()` For Arrays
    + [LWG-3005](https://wg21.link/lwg3005) Destruction order of arrays by `make_shared`/`allocate_shared` only recommended?
    + [LWG-3007](https://wg21.link/lwg3007) `allocate_shared` should rebind allocator to cv-unqualified `value_type` for construction
  * [P0718R2](https://wg21.link/P0718R2) [#601](https://github.com/microsoft/STL/pull/601) `atomic<shared_ptr<T>>`, `atomic<weak_ptr<T>>`
  * [P0722R3](https://wg21.link/P0722R3) [#692](https://github.com/microsoft/STL/pull/692) Efficient Sized `delete` For Variable Sized Classes (library support types)
  * [P1023R0](https://wg21.link/P1023R0) [#599](https://github.com/microsoft/STL/pull/599) `constexpr` For `std::array` Comparisons
  * [P1115R3](https://wg21.link/P1115R3) [#566](https://github.com/microsoft/STL/pull/566) `erase()`/`erase_if()` Return `size_type`
  * [P1831R1](https://wg21.link/P1831R1) [#634](https://github.com/microsoft/STL/pull/634) Deprecating `volatile` In The Standard Library
  * [P1871R1](https://wg21.link/P1871R1) [#607](https://github.com/microsoft/STL/pull/607) `disable_sized_sentinel_for`; renames `disable_sized_sentinel` to `disable_sized_sentinel_for`.
  * [P1956R1](https://wg21.link/P1956R1) [#524](https://github.com/microsoft/STL/pull/524) `<bit>` `has_single_bit()`, `bit_ceil()`, `bit_floor()`, `bit_width()`
  * [P1976R2](https://wg21.link/P1976R2) [#500](https://github.com/microsoft/STL/pull/500) Explicit Constructors For Fixed-Extent `span` From Dynamic-Extent Ranges
  * [P2116R0](https://wg21.link/P2116R0) [#587](https://github.com/microsoft/STL/pull/587) Removing `tuple`-Like Protocol Support From Fixed-Extent `span`
- Merged **partial** C++20 features:
  * [P0768R1](https://wg21.link/P0768R1) [#515](https://github.com/microsoft/STL/pull/515) Library Support For The Spaceship Comparison Operator `<=>`; includes `lexicographical_compare_three_way`.
  * [P0784R7](https://wg21.link/P0784R7) [#501](https://github.com/microsoft/STL/pull/501) Library Support For More `constexpr` Containers; includes `construct_at`.
  * [P0896R4](https://wg21.link/P0896R4) Ranges:
    + [#385](https://github.com/microsoft/STL/pull/385) function objects `ranges::equal_to`, `ranges::not_equal_to`, `ranges::less`, `ranges::less_equal`, `ranges::greater`, and `ranges::greater_equal`
    + [#734](https://github.com/microsoft/STL/pull/734) `ranges::subrange` and `ranges::view_interface`
    + [#759](https://github.com/microsoft/STL/pull/759) changes to `reverse_iterator` to better adapt C++20 iterators
    + [#787](https://github.com/microsoft/STL/pull/787) similar changes to `move_iterator`, implement `move_sentinel`
    + [#815](https://github.com/microsoft/STL/pull/815) algorithm `ranges::find_end`
    + [#821](https://github.com/microsoft/STL/pull/821) algorithm `ranges::find_first_of`
    + [#822](https://github.com/microsoft/STL/pull/822) algorithm `ranges::adjacent_find`
  * [P1135R6](https://wg21.link/P1135R6) The C++20 Synchronization Library; includes `atomic_flag::test` and lock-free integral types. [#684](https://github.com/microsoft/STL/pull/684)
  * [P1614R2](https://wg21.link/P1614R2) [#385](https://github.com/microsoft/STL/pull/385) Adding Spaceship `<=>` To The Library; includes concepts `three_way_comparable` and `three_way_comparable_with`, type trait `compare_three_way_result` (with `_t` variant), and function object `compare_three_way`.
- Merged LWG issue resolutions:
  * [LWG-3149](https://wg21.link/lwg3149) [#635](https://github.com/microsoft/STL/pull/635) `DefaultConstructible` should require default initialization
  * [LWG-3255](https://wg21.link/lwg3255) [#506](https://github.com/microsoft/STL/pull/506) `span`'s `array` constructor is too strict
  * [LWG-3320](https://wg21.link/lwg3320) [#548](https://github.com/microsoft/STL/pull/548) `span::cbegin/cend` methods produce different results than `std::[ranges::]cbegin/cend`
  * [LWG-3329](https://wg21.link/lwg3329) [#512](https://github.com/microsoft/STL/pull/512) `totally_ordered_with` both directly and indirectly requires `common_reference_with`
  * [LWG-3330](https://wg21.link/lwg3330) [#513](https://github.com/microsoft/STL/pull/513) Include `<compare>` from most library headers
  * [LWG-3390](https://wg21.link/lwg3390) [#567](https://github.com/microsoft/STL/pull/567) `make_move_iterator()` cannot be used to construct a `move_iterator` for a move-only iterator
- Merged **proposed** resolutions for LWG issues that were eventually accepted at the November 2020 virtual plenary meeting:
  * [LWG-3420](https://wg21.link/lwg3420) [#786](https://github.com/microsoft/STL/pull/786) _`cpp17-iterator`_ should check that the type looks like an iterator first
  * [LWG-3446](https://wg21.link/lwg3446) [#834](https://github.com/microsoft/STL/pull/834) `indirectly_readable_traits` ambiguity for types with both `value_type` and `element_type`
- Fixed bugs:
  * `operator/` and `operator%` for `chrono::duration` now properly SFINAE away when `common_type_t<Rep1, Rep2>` can't be formed. [#573](https://github.com/microsoft/STL/pull/573)
  * `<filesystem>` `directory_iterator` now properly handles `"."` and `".."` on network drives. [#494](https://github.com/microsoft/STL/pull/494)
  * `<filesystem>` `space()` no longer requires read permissions for every directory along the path in some cases, and resolves symbolic links. [#552](https://github.com/microsoft/STL/pull/552)
  * `<filesystem>` now considers `ERROR_BAD_NETPATH` as a "file does not exist" condition. [#616](https://github.com/microsoft/STL/pull/616)
  * `filesystem::path::path(const Source&)` is now properly removed from overload resolution when `Source` is a non-iterator with member `value_type` even in C++20 mode. [#631](https://github.com/microsoft/STL/pull/631)
  * The CMake release build now correctly uses the compiler flags in `VCLIBS_RELEASE_OPTIONS`. [#608](https://github.com/microsoft/STL/pull/610)
  * Enabled the implementation of [LWG-2899](https://wg21.link/lwg2899) in `/clr` mode now that the fix for the compiler bug triggered by such (VSO-1006185) has been released. [#417](https://github.com/microsoft/STL/pull/417)
  * Fixed a bug specific to Clang 10 in `<system_error>` and removed the `_SILENCE_CLANG_CONCEPTS_MESSAGE` barrier in `<concepts>` now that we've worked with Clang developers to ensure Clang 10 and the STL play well together with Concepts enabled. [#622](https://github.com/microsoft/STL/pull/622)
  * `__cpp_lib_int_pow2` is no longer incorrectly defined when the compiler lacks support for the intrinsics necessary to implement `has_single_bit`, `bit_ceil`, `bit_floor`, and `bit_width`. Also, `__cpp_lib_bitops` is no longer defined when the compiler is EDG-imitating-MSVC, so IntelliSense properly reflects the non-availability of operations not yet supported by MSVC. [#695](https://github.com/microsoft/STL/pull/695)
  * Fixed a 43-year-old bug in `boyer_moore_searcher` by implementing a 40-year-old fix. [#724](https://github.com/microsoft/STL/pull/724)
  * `std::function` now handles over-aligned types. [#698](https://github.com/microsoft/STL/pull/698)
  * `<cvt/sjis_0208>` now correctly recognizes bad second bytes. [#755](https://github.com/microsoft/STL/pull/755)
  * Fixed several bugs in `complex`'s Sufficient Additional Overloads. [#791](https://github.com/microsoft/STL/pull/791)
    + `arg(real)` now behaves like `arg(complex)`, instead of always returning `0`.
    + `conj(real)` now behaves like `conj(complex)`, returning an imaginary part of negative zero.
    + `proj(real)` now behaves like `proj(complex)`, mapping negative infinity to positive infinity.
    + `conj` and `proj` now return `complex`.
    + `norm` now upgrades integers to `double` before squaring, instead of after.
  * `<filesystem>` now consistently handles nonexistent network paths when the Windows API emits `ERROR_INVALID_NAME`. [#800](https://github.com/microsoft/STL/pull/800)
  * Fixed a race condition in the parallel `adjacent_find` algorithm that could cause it to return a result other than the first under heavy load. [#816](https://github.com/microsoft/STL/pull/816)
- Enhanced behavior:
  * Strengthened `noexcept` for `array` iterators, also improving the behavior of `span` construction from `array` iterators. [#627](https://github.com/microsoft/STL/pull/627)
  * Removed a `static_assert` in `<atomic>` that prevented certain (completely conforming) usage from compiling until users defined the macro `_ENABLE_ATOMIC_ALIGNMENT_FIX`. Note: MSVC's STL has generated correct code for such usage since VS 2015 Update 2, so this change doesn't degrade correctness in any way - it merely removes an annoying compilation roadblock that warned about potential ODR violations when mixing code compiled with ancient toolsets that generated incorrect code for such usage in the first place. [#723](https://github.com/microsoft/STL/pull/723)
  * Enabled `bit_cast` for IntelliSense now that front-end support is available. [#733](https://github.com/microsoft/STL/pull/733)
  * `complex`'s `real(T)` and `imag(T)` setters now properly return `void`. [#367](https://github.com/microsoft/STL/pull/367)
  * Fixed Clang warnings in STL headers (when they aren't suppressed by Clang's treatment of "system headers") and enhanced test coverage to remain clean. [#755](https://github.com/microsoft/STL/pull/755)
  * We now detect compiler support for `consteval` by testing `__cpp_consteval`. [#765](https://github.com/microsoft/STL/pull/765)
  * Fixed CUDA warnings/errors. [#772](https://github.com/microsoft/STL/pull/772)
- Improved performance:
  * Massively improved the performance of `<system_error>` by avoiding the need for synchronization when constructing error categories. [#529](https://github.com/microsoft/STL/pull/529)
  * Removed layers of calls to helpers and `forward()` in `invoke()`. [#585](https://github.com/microsoft/STL/pull/585)
  * Cached the result of `QueryPerformanceFrequency` in calls to `steady_clock::now()`. [#646](https://github.com/microsoft/STL/pull/646)
  * [#653](https://github.com/microsoft/STL/pull/653) attempted to avoid one division in `steady_clock::now()`. This caused a regression where `steady_clock::now()` overflowed after approximately 15 minutes, so it was reverted by [#972](https://github.com/microsoft/STL/pull/972). The revert was ported to VS 2019 16.7 Preview 5, separately from the commit order in GitHub.)
  * `bitset::all` now returns upon finding the first non-set bit. [#671](https://github.com/microsoft/STL/pull/671)
  * `gcd` now uses the same machinery as `countr_zero` instead of a hand-rolled bit counting loop. [#665](https://github.com/microsoft/STL/pull/665)
  * `atomic_thread_fence` now avoids unnecessary contention by using separate guard variables. [#740](https://github.com/microsoft/STL/pull/740)
  * `<algorithm>` now increments/decrements copies of iterators, which could be more efficient for certain user-defined iterators than adding/subtracting `1`. [#771](https://github.com/microsoft/STL/pull/771) [#803](https://github.com/microsoft/STL/pull/803)
  * `<mutex>` `call_once` uses `InitOnceBeginInitialize` and `InitOnceComplete` unconditionally now that we no longer support Windows XP, and avoids trips through `try` regions and `std::current_exception`. [#688](https://github.com/microsoft/STL/pull/688)
- Improved throughput:
  * `<array>` no longer includes `<algorithm>`, `<iterator>`, and `<tuple>`; this is a source-breaking change for projects that weren't strict about including what they use. [#482](https://github.com/microsoft/STL/pull/482)
  * Reworked the machinery for the `is_invocable` family of type traits, improving throughput. [#408](https://github.com/microsoft/STL/pull/408)
  * `~scoped_lock()` now uses fold expressions, instead of helper functions in `<tuple>` that weren't used by product code anywhere else. [#760](https://github.com/microsoft/STL/pull/760)
- Code cleanups:
  * Consistently use empty braces to construct tags like `_Meow{}`. [#497](https://github.com/microsoft/STL/pull/497)
  * Avoid declaring multiple variables on a single line. [#550](https://github.com/microsoft/STL/pull/550)
  * Removed comment now that `to_address()` is now totally `constexpr`. [#568](https://github.com/microsoft/STL/pull/568)
  * Consistently use `__cpp_lib_byte` to detect whether `std::byte` is available. [#577](https://github.com/microsoft/STL/pull/577)
  * Replaced `_STATIC_UNLESS_PURE` with `static`. (This was a macro workaround for a compiler bug that was fixed.) [#584](https://github.com/microsoft/STL/pull/584)
  * Removed `#if 1` `#endif` pair after [LWG-3150](https://cplusplus.github.io/LWG/issue3150) was accepted. [#638](https://github.com/microsoft/STL/pull/638)
  * Removed comments after [LWG-3201](https://cplusplus.github.io/LWG/issue3201) was accepted. [#640](https://github.com/microsoft/STL/pull/640)
  * Updated the STL's required compilers to Clang 10 and MSVC 19.26. [#708](https://github.com/microsoft/STL/pull/708)
  * Replaced some implicit conversions with explicit conversions to silence the new MSVC warning C5219 `implicit conversion from '%s' to '%s', possible loss of data`. [#730](https://github.com/microsoft/STL/pull/730)
  * Refactored some `for`-loops to follow the normal pattern. [#709](https://github.com/microsoft/STL/pull/709)
  * Removed the so-called `_ITERATOR_DEBUG_ARRAY_OVERLOADS` (see [#660](https://github.com/microsoft/STL/issues/660)). [#735](https://github.com/microsoft/STL/pull/735)
  * Silenced warnings for use of C++20 extensions in downlevel language modes when Clang believes the STL headers are not system headers. [#737](https://github.com/microsoft/STL/pull/737)
  * Removed and updated compiler bug workarounds. [#742](https://github.com/microsoft/STL/pull/742)
  * Fixed spelling mistakes. [#743](https://github.com/microsoft/STL/pull/743)
  * Improved build instructions: now the command-line build matches the IDE build, and respects `.gitignore`. [#764](https://github.com/microsoft/STL/pull/764)
  * Removed unused `_RAISE` macro. Modernized code to use `{}` for `index_sequence`, `nullptr`, and more C++ casts. Extracted assignments before comparisons. Used `unsigned int` consistently. [#764](https://github.com/microsoft/STL/pull/764)
  * Avoided shadowing `_Noinit` and removed an unnecessary `struct`. [#772](https://github.com/microsoft/STL/pull/772)
  * Removed redundant suppressions of warning C6294. [#794](https://github.com/microsoft/STL/pull/794)
  * Used more empty braces, added `_STD` to `system_category()` etc. calls, changed `<experimental/filesystem>` `error_code` handling to be consistent with Standard `<filesystem>`, removed an unnecessary `using`-directive in `<regex>`. [#827](https://github.com/microsoft/STL/pull/827)
- Infrastructure improvements:
  * Updated dependencies. [#620](https://github.com/microsoft/STL/pull/620) [#645](https://github.com/microsoft/STL/pull/645)
    + Updated build compiler to VS 2019 16.6 Preview 2.
    + Updated Clang to 10.0.0.
    + Updated CMake to 3.16.5.
    + Updated Ninja to 1.10.0.
    + Updated Python to 3.8.2.
    + Added CUDA 10.1 Update 2 (not yet used). [#682](https://github.com/microsoft/STL/pull/682)
  * Introduced CI testing using `lit`. [#520](https://github.com/microsoft/STL/pull/520)
    + Fully ported `libcxx` testsuite.
    + Partially ported `std` testsuite.
    + Partially ported `tr1` testsuite. [#652](https://github.com/microsoft/STL/pull/652)
    + Added testing instructions to the README. [#647](https://github.com/microsoft/STL/pull/647) [#783](https://github.com/microsoft/STL/pull/783)
    + Added `/BE` test coverage (for EDG-powered IntelliSense). [#682](https://github.com/microsoft/STL/pull/682)
    + Improved test infrastructure (speedups, timeouts, shuffling, etc.). [#769](https://github.com/microsoft/STL/pull/769)
    + Skipped `/clr` test coverage (as `/clr` support libraries aren't yet built). [#796](https://github.com/microsoft/STL/pull/796)
  * Updated the pull request template to reflect that testing is now online. [#644](https://github.com/microsoft/STL/pull/644)
  * `VCLIBS_SUFFIX` is now a CMake cache variable. [#649](https://github.com/microsoft/STL/pull/649)
  * Improved code format validation:
    + Reject long paths and paths containing spaces. [#699](https://github.com/microsoft/STL/pull/699)
    + Moved code format validation into a separate stage. [#682](https://github.com/microsoft/STL/pull/682)
    + Used `constexpr is_sorted()` in `validate.cpp`. [#650](https://github.com/microsoft/STL/pull/650)
  * Added a new "question" issue template to encourage folks to ask questions about the STL implementation. [#687](https://github.com/microsoft/STL/pull/687)
- Updated `_MSVC_STL_UPDATE`. [#637](https://github.com/microsoft/STL/pull/637) [#676](https://github.com/microsoft/STL/pull/676) [#793](https://github.com/microsoft/STL/pull/793)

# VS 2019 16.6
- Merged C++20 features:
  * [P0122R7](https://wg21.link/P0122R7) [#142](https://github.com/microsoft/STL/pull/142) [#474](https://github.com/microsoft/STL/pull/474) `<span>`
    + [P1024R3](https://wg21.link/P1024R3) Enhancing `span` Usability
    + [P1085R2](https://wg21.link/P1085R2) Removing `span` Comparisons
    + [P1227R2](https://wg21.link/P1227R2) Unsigned `span::size()`
    + [P1394R4](https://wg21.link/P1394R4) Range Constructor For `span`
    + [P1872R0](https://wg21.link/P1872R0) `span` Should Have `size_type`, Not `index_type`
    + [LWG-3101](https://wg21.link/lwg3101) `span`'s `Container` constructors need another constraint
    + [LWG-3102](https://wg21.link/lwg3102) Clarify `span` `iterator` and `const_iterator` behavior
    + [LWG-3103](https://wg21.link/lwg3103) Errors in taking subview of `span` should be ill-formed where possible
    + [LWG-3144](https://wg21.link/lwg3144) `span` does not have a `const_pointer` typedef
    + [LWG-3198](https://wg21.link/lwg3198) Bad constraint on `std::span::span()`
    + [LWG-3274](https://wg21.link/lwg3274) Missing feature test macro for `<span>`
    + [LWG-3369](https://wg21.link/lwg3369) `span`'s deduction-guide for built-in arrays doesn't work
  * [P0202R3](https://wg21.link/P0202R3) [#425](https://github.com/microsoft/STL/pull/425) `constexpr` For `<algorithm>` And `exchange()`
    + [LWG-3256](https://wg21.link/lwg3256) Feature testing macro for `constexpr` algorithms
  * [P0357R3](https://wg21.link/P0357R3) [#393](https://github.com/microsoft/STL/pull/393) Supporting Incomplete Types In `reference_wrapper`
  * [P0619R4](https://wg21.link/P0619R4) [#380](https://github.com/microsoft/STL/pull/380) Removing C++17-Deprecated Features In C++20
  * [P0879R0](https://wg21.link/P0879R0) [#425](https://github.com/microsoft/STL/pull/425) `constexpr` For Swapping Functions
  * [P0883R2](https://wg21.link/P0883R2) [#390](https://github.com/microsoft/STL/pull/390) Fixing Atomic Initialization
  * [P0935R0](https://wg21.link/P0935R0) [#415](https://github.com/microsoft/STL/pull/415) Eradicating Unnecessarily Explicit Default Constructors
  * [P1006R1](https://wg21.link/P1006R1) [#397](https://github.com/microsoft/STL/pull/397) `constexpr` For `pointer_traits<T*>::pointer_to()`
  * [P1165R1](https://wg21.link/P1165R1) [#467](https://github.com/microsoft/STL/pull/467) Consistently Propagating Stateful Allocators In `basic_string`'s `operator+()`
  * [P1423R3](https://wg21.link/P1423R3) [#470](https://github.com/microsoft/STL/pull/470) `char8_t` Backward Compatibility Remediation
  * [P1645R1](https://wg21.link/P1645R1) [#399](https://github.com/microsoft/STL/pull/399) `constexpr` For `<numeric>` Algorithms
  * [P1964R2](https://wg21.link/P1964R2) [#565](https://github.com/microsoft/STL/pull/565) Replacing `boolean` With _`boolean-testable`_
  * [P2091R0](https://wg21.link/P2091R0) [#565](https://github.com/microsoft/STL/pull/565) Fixing Issues With Range Access CPOs
  * [P2102R0](https://wg21.link/P2102R0) [#565](https://github.com/microsoft/STL/pull/565) Making "Implicit Expression Variations" More Explicit
- Merged **partial** C++20 features:
  * [P0768R1](https://wg21.link/P0768R1) Library Support For The Spaceship Comparison Operator `<=>`
    + [#402](https://github.com/microsoft/STL/pull/402) Deprecated `std::rel_ops`.
  * [P0896R4](https://wg21.link/P0896R4) Ranges:
    + [#389](https://github.com/microsoft/STL/pull/389) some Ranges concepts, including [P1456R1](https://wg21.link/P1456R1) Move-Only Views and [P1870R1](https://wg21.link/P1870R1) `safe_range`.
    + [#432](https://github.com/microsoft/STL/pull/432) [P2091R0](https://wg21.link/P2091R0) Issues With Range Access CPOs.
    + [#565](https://github.com/microsoft/STL/pull/565) algorithms `ranges::all_of`, `ranges::any_of`, `ranges::copy`, `ranges::copy_if`, `ranges::copy_n`, `ranges::count`, `ranges::count_if`, `ranges::equal`, `ranges::find`, `ranges::find_if`, `ranges::find_if_not`, `ranges::for_each`, `ranges::for_each_n`, `ranges::mismatch`, and `ranges::none_of`.
    + [#589](https://github.com/microsoft/STL/pull/589) changes to `std::back_insert_iterator`, `std::front_insert_iterator`, and `std::insert_iterator` necessary to model the Ranges iterator concepts.
- Merged LWG issue resolutions:
  * [LWG-3194](https://wg21.link/lwg3194) [#565](https://github.com/microsoft/STL/pull/565) `ConvertibleTo` prose does not match code
  * [LWG-3326](https://wg21.link/lwg3326) [#588](https://github.com/microsoft/STL/pull/588) `enable_view` has false positives
  * [LWG-3335](https://wg21.link/lwg3335) [#514](https://github.com/microsoft/STL/pull/514) Addition of `range_size_t` to `<ranges>`
  * [LWG-3356](https://wg21.link/lwg3356) [#404](https://github.com/microsoft/STL/pull/404) `__cpp_lib_nothrow_convertible` should be `__cpp_lib_is_nothrow_convertible`
  * [LWG-3379](https://wg21.link/lwg3379) [#565](https://github.com/microsoft/STL/pull/565) "`safe`" in several library names is misleading
- Added test suites (not yet running):
  * `tests/libcxx` [#394](https://github.com/microsoft/STL/pull/394) [#446](https://github.com/microsoft/STL/pull/446)
  * `tests/std` [#498](https://github.com/microsoft/STL/pull/498)
  * `tests/tr1` [#485](https://github.com/microsoft/STL/pull/485)
- Fixed bugs:
  * `complex` `acos()`, `acosh()`, and `asinh()` now return correct results. [#401](https://github.com/microsoft/STL/pull/401)
  * `complex` `pow()` is now overloaded correctly. [#383](https://github.com/microsoft/STL/pull/383)
  * Fixed `std::filesystem::remove()` on ReFS. [#407](https://github.com/microsoft/STL/pull/407)
  * Avoided using `iter[idx]` in all algorithms, because it's problematic with some unusual but Standard-conforming iterators. [#464](https://github.com/microsoft/STL/pull/464)
  * `<system_error>` now maps `ERROR_BROKEN_PIPE` to `errc::broken_pipe`. [#406](https://github.com/microsoft/STL/pull/406)
  * Fixed a compiler error when compiling with the Intel C++ Compiler, because it hadn't implemented C++20 conditional `explicit` in C++14/17 mode. [#424](https://github.com/microsoft/STL/pull/424)
    + *Note:* The Intel C++ Compiler remains unsupported by MSVC.
  * Fixed the visualizers for `atomic` and `atomic_flag`. [#315](https://github.com/microsoft/STL/issues/315)
- Improved performance:
  * Significantly improved performance of `string + null terminated` and `null terminated + string` `operator+` overloads in `<string>`. [#467](https://github.com/microsoft/STL/pull/467)
  * Reduced memory consumption of `system_category().message()`. [#457](https://github.com/microsoft/STL/pull/457)
  * Optimized `is_permutation()` and `operator==` for unordered multi-containers. [#423](https://github.com/microsoft/STL/pull/423)
- Improved throughput:
  * Significantly improved compile times for `<iterator>` and `<array>`. Note that this is a source-breaking change for user code that expected STL headers to include other headers in certain ways. [#355](https://github.com/microsoft/STL/pull/355)
- Code cleanups:
  * `src/syserror.cpp` now uses range-for and `static_cast`. [#481](https://github.com/microsoft/STL/pull/481)
  * Changed macro constants to `constexpr` variables. [#487](https://github.com/microsoft/STL/pull/487)
  * Cleaned up the implementation of `sort()`. [#449](https://github.com/microsoft/STL/pull/449)
  * Added `static_assert` `is_sorted()` for lookup tables. [#451](https://github.com/microsoft/STL/pull/451)
  * Removed compiler workarounds. [#410](https://github.com/microsoft/STL/pull/410) [#452](https://github.com/microsoft/STL/pull/452) [#453](https://github.com/microsoft/STL/pull/453) [#454](https://github.com/microsoft/STL/pull/454)
  * Added compiler workarounds. [#475](https://github.com/microsoft/STL/pull/475)
  * Updated the STL's required compiler to MSVC 19.25. [#430](https://github.com/microsoft/STL/pull/430)
  * Enabled clang-format for slightly more code. [#458](https://github.com/microsoft/STL/pull/458)
- Infrastructure improvements:
  * Fixed errors when building the STL with Boost 1.72. [#447](https://github.com/microsoft/STL/pull/447) [#428](https://github.com/microsoft/STL/pull/428)
  * Improved how the CI builds boost-math. [#450](https://github.com/microsoft/STL/pull/450)
- Updated `_MSVC_STL_UPDATE`. [#429](https://github.com/microsoft/STL/pull/429) [#486](https://github.com/microsoft/STL/pull/486)

# VS 2019 16.5
- Hello, world!
  * Announced this repo at [CppCon 2019](https://cppcon.org/).
  * Added initial documentation: readme, license, and roadmap.
  * Added initial CMake build scripts for Desktop-only msvcp.
  * Investigated continuous integration options, like GitHub Actions or Azure Pipelines. (Chose Azure Pipelines.)
  * Automated builds running in PRs.
  * Investigated test harness solutions, either building our own to more closely match the internal system in a reasonable way, or using libcxx's `lit`. (Chose to use `lit`.)
  * Began auditing test case source files from the `std` and `tr1` test suites.
  * Implemented [Custom Autolinks](https://github.com/microsoft/STL/wiki/Custom-Autolinks) in this repo.
- Merged C++20 features:
  * [P0325R4](https://wg21.link/P0325R4) [#135](https://github.com/microsoft/STL/pull/135) `to_array()`
  * [P0340R3](https://wg21.link/P0340R3) [#284](https://github.com/microsoft/STL/pull/284) SFINAE-Friendly `underlying_type`
  * [P0356R5](https://wg21.link/P0356R5) [#158](https://github.com/microsoft/STL/pull/158) `bind_front()`
    + [P1651R0](https://wg21.link/P1651R0) `bind_front()` Should Not Unwrap `reference_wrapper`
    + [LWG-3184](https://wg21.link/lwg3184) Inconsistencies in `bind_front` wording
  * [P0439R0](https://wg21.link/P0439R0) [#124](https://github.com/microsoft/STL/pull/124) `enum class memory_order`
  * [P0553R4](https://wg21.link/P0553R4) [#310](https://github.com/microsoft/STL/pull/310) `<bit>` Rotating And Counting Functions
  * [P0556R3](https://wg21.link/P0556R3) [#310](https://github.com/microsoft/STL/pull/310) `<bit>` `ispow2()`, `ceil2()`, `floor2()`, ~~`log2p1()`~~ `bit_length()`
    + [P1355R2](https://wg21.link/P1355R2) Narrow Contract For `ceil2()`
  * [P0595R2](https://wg21.link/P0595R2) [#353](https://github.com/microsoft/STL/pull/353) `is_constant_evaluated()`
  * [P0631R8](https://wg21.link/P0631R8) [#261](https://github.com/microsoft/STL/pull/261) `<numbers>` Math Constants
  * [P0655R1](https://wg21.link/P0655R1) [#201](https://github.com/microsoft/STL/pull/201) `visit<R>()`
  * [P0738R2](https://wg21.link/P0738R2) [#246](https://github.com/microsoft/STL/pull/246) `istream_iterator` Cleanup
  * [P0767R1](https://wg21.link/P0767R1) [#179](https://github.com/microsoft/STL/pull/179) Deprecating `is_pod`
  * [P0966R1](https://wg21.link/P0966R1) [#176](https://github.com/microsoft/STL/pull/176) `string::reserve()` Should Not Shrink
  * [P1209R0](https://wg21.link/P1209R0) [#236](https://github.com/microsoft/STL/pull/236) `erase_if()`, `erase()`
  * [P1227R2](https://wg21.link/P1227R2) [#130](https://github.com/microsoft/STL/pull/130) Signed `std::ssize()`
  * [P1357R1](https://wg21.link/P1357R1) [#127](https://github.com/microsoft/STL/pull/127) `is_bounded_array`, `is_unbounded_array`
  * [P1612R1](https://wg21.link/P1612R1) [#305](https://github.com/microsoft/STL/pull/305) Relocating `endian` To `<bit>`
  * [P1690R1](https://wg21.link/P1690R1) [#341](https://github.com/microsoft/STL/pull/341) Refining Heterogeneous Lookup For Unordered Containers
  * [P1902R1](https://wg21.link/P1902R1) [#353](https://github.com/microsoft/STL/pull/353) Missing Feature-Test Macros 2017-2019
  * [P1959R0](https://wg21.link/P1959R0) [#381](https://github.com/microsoft/STL/pull/381) Removing `weak_equality` And `strong_equality`
- Merged LWG issue resolutions:
  * [LWG-2899](https://wg21.link/lwg2899) [#193](https://github.com/microsoft/STL/pull/193) `is_(nothrow_)move_constructible` and `tuple`, `optional`, and `unique_ptr`
  * [LWG-3158](https://wg21.link/lwg3158) [#195](https://github.com/microsoft/STL/pull/195) `tuple(allocator_arg_t, const Alloc&)` should be conditionally explicit
  * [LWG-3199](https://wg21.link/lwg3199) [#353](https://github.com/microsoft/STL/pull/353) `istream >> bitset<0>` fails
  * [LWG-3257](https://wg21.link/lwg3257) [#353](https://github.com/microsoft/STL/pull/353) Missing feature testing macro update from P0858
  * [LWG-3266](https://wg21.link/lwg3266) [#353](https://github.com/microsoft/STL/pull/353) `to_chars(bool)` should be deleted
- Merged **proposed** resolutions for LWG issues (not yet accepted for the C++ Working Draft, but we've chosen to implement this speculatively):
  * [LWG-3268](https://wg21.link/lwg3268) [#151](https://github.com/microsoft/STL/pull/151) `memory_order::memory_order_meow` broken in C++20
- Fixed bugs:
  * Restored `swap(unique_ptr&, unique_ptr&)` which was mistakenly removed. [#170](https://github.com/microsoft/STL/pull/170)
  * When erasing an empty range in a `vector`, avoided self-move-assigning all elements. [#228](https://github.com/microsoft/STL/pull/228)
- Improved performance:
  * Fixed a codegen size regression in `atomic<integral>` and `atomic<pointer>`. [#227](https://github.com/microsoft/STL/pull/227)
- Code cleanups:
  * Removed unnecessary `public` keywords in `struct` inheritance. [#219](https://github.com/microsoft/STL/pull/219)
  * Used `iter[idx]` for clarity in `<algorithm>`. [#289](https://github.com/microsoft/STL/pull/289) (Note that this was reverted in VS 2019 16.6 by [#464](https://github.com/microsoft/STL/pull/464).)
- Updated `_MSVC_STL_UPDATE`. [#253](https://github.com/microsoft/STL/pull/253) [#358](https://github.com/microsoft/STL/pull/358)

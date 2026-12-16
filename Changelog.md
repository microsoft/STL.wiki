# Table of Contents
- [MSVC Build Tools 14.53 Preview](#msvc-build-tools-1453-preview)  - see the [VS 2026 Insiders Release Notes][]
- [MSVC Build Tools 14.52](#msvc-build-tools-1452) - latest production version, see the [VS 2026 Release Notes][]
- [MSVC Build Tools 14.51](#msvc-build-tools-1451)
- [MSVC Build Tools 14.50](#msvc-build-tools-1450)
- [VS 2022 Changelog][] - see the [VS 2022 Release History][]
- [VS 2019 Changelog][] - see the [VS 2019 Release History][]

[This C++ Team Blog post][preview_build_tools] explains how to use the newest build tools (i.e. compiler/linker/libraries):

- Install the Insiders IDE with the Preview Build Tools.
  * Warning: All other combinations of (Stable / Insiders) IDE x (Latest / Preview) Build Tools provide older build tools.
- Select the Preview Build Tools when setting up your environment.
  * Command Prompt: Pass `-vcvars_ver=preview` to `vcvarsall.bat`.
  * PowerShell: Pass `-Preview` to `Launch-VsDevShell.ps1`.
  * IDE/MSBuild: Set `MSVC Build Tools Version` to `Latest supported` and set `Use MSVC Build Tools Preview` to `Yes`.
- Verify that `cl.exe` prints its version number with "(PREVIEW)".
- C++23 features generally require the [`/std:c++23` or `/std:c++latest`][std_options] compiler options.

[VS 2026 Insiders Release Notes]: https://learn.microsoft.com/visualstudio/releases/2026/release-notes-insiders
[VS 2026 Release Notes]: https://learn.microsoft.com/visualstudio/releases/2026/release-notes
[VS 2022 Changelog]: https://github.com/microsoft/STL/wiki/VS-2022-Changelog
[VS 2019 Changelog]: https://github.com/microsoft/STL/wiki/VS-2019-Changelog
[VS 2022 Release History]: https://learn.microsoft.com/visualstudio/releases/2022/release-history
[VS 2019 Release History]: https://learn.microsoft.com/visualstudio/releases/2019/history
[std_options]: https://learn.microsoft.com/cpp/build/reference/std-specify-language-standard-version
[preview_build_tools]: https://devblogs.microsoft.com/cppblog/microsoft-c-msvc-build-tools-v14-51-preview-released-how-to-opt-in/

# MSVC Build Tools 14.53
<!-- When we create a GitHub release: COMMIT -->
<!-- This shipped in VS 2026 18.x. -->

## MSVC Build Tools 14.53 Preview
- Merged C++26 features:
  * [P3029R1](https://wg21.link/P3029R1) [#5692](https://github.com/microsoft/STL/pull/5692) Improving `mdspan` And `span` CTAD
  * [P4037R1](https://wg21.link/P4037R1) [#6422](https://github.com/microsoft/STL/pull/6422) Supporting `signed char` And `unsigned char` In `<random>`
- Improved C++20/23 modules support:
  * Added Clang support for C++23 [P2465R3](https://wg21.link/P2465R3) Standard Library Modules `std` And `std.compat`. [#5982](https://github.com/microsoft/STL/pull/5982)
    + Also supported when compiling in C++20 mode. This extension is portable to the major Standard Library implementations via an informal agreement between implementers (introduced for MSVC by [#3977](https://github.com/microsoft/STL/pull/3977) in the MSVC Build Tools 14.38 / VS 2022 17.8).
- Merged LWG issue resolutions:
  * [LWG-3353](https://cplusplus.github.io/LWG/issue3353) [#6600](https://github.com/microsoft/STL/pull/6600) `locale`'s copy assignment operator should return `locale&`
  * [LWG-3417](https://cplusplus.github.io/LWG/issue3417) [#6408](https://github.com/microsoft/STL/pull/6408) Missing `volatile` atomic deprecations
  * [LWG-3832](https://cplusplus.github.io/LWG/issue3832) [#6584](https://github.com/microsoft/STL/pull/6584) Missing change for `elements_view::`*`iterator`* in [LWG-3798](https://cplusplus.github.io/LWG/issue3798)
  * [LWG-3898](https://cplusplus.github.io/LWG/issue3898) [#6571](https://github.com/microsoft/STL/pull/6571) Possibly unintended preconditions for completion functions of `std::barrier`
  * [LWG-4072](https://cplusplus.github.io/LWG/issue4072) [#6424](https://github.com/microsoft/STL/pull/6424) `std::optional` comparisons: constrain harder
  * [LWG-4117](https://cplusplus.github.io/LWG/issue4117) [#6589](https://github.com/microsoft/STL/pull/6589) `generator::`*`iterator`* should provide `iterator_concept`
  * [LWG-4121](https://cplusplus.github.io/LWG/issue4121) [#6457](https://github.com/microsoft/STL/pull/6457) `ranges::to` constructs associative containers via `c.emplace(c.end(), *it)`
  * [LWG-4159](https://cplusplus.github.io/LWG/issue4159) [#6555](https://github.com/microsoft/STL/pull/6555) Uses-allocator construction mechanisms should be opted out for node handles
  * [LWG-4293](https://cplusplus.github.io/LWG/issue4293) [#6437](https://github.com/microsoft/STL/pull/6437) `span::subspan`/`first`/`last` chooses wrong constructor when `T` is `const`-qualified `bool`
  * [LWG-4397](https://cplusplus.github.io/LWG/issue4397) [#6598](https://github.com/microsoft/STL/pull/6598) Improve `span(R&& r)`
  * [LWG-4487](https://cplusplus.github.io/LWG/issue4487) [#6554](https://github.com/microsoft/STL/pull/6554) Is member `is_steady` of a *Cpp17Clock* type required to be usable in constant expressions?
- Fixed bugs:
  * Fixed `regex_replace()` to replace a final zero-length match at the end of the input string. [#6485](https://github.com/microsoft/STL/pull/6485)
  * Prepared to fix `<regex>` throwing `regex_error(error_complexity)` for patterns that demand a fair amount of backtracking. [#6612](https://github.com/microsoft/STL/pull/6612)
  * Fixed `chrono::month` and `chrono::weekday` arithmetic to avoid integer overflow for extreme inputs. [#6466](https://github.com/microsoft/STL/pull/6466)
  * Removed an optimization in `ranges::find` for the uncommon case of contiguous ranges with unreachable sentinels, after repeatedly encountering correctness issues in this extreme use of `memchr()`. [#6491](https://github.com/microsoft/STL/pull/6491)
    + This optimization was introduced by [#1810](https://github.com/microsoft/STL/pull/1810) in the MSVC Build Tools 14.30 / VS 2022 17.0.
  * Fixed Clang compiler errors when calling `find()` and `ranges::find` with elements that have defaulted equality comparisons. [#6298](https://github.com/microsoft/STL/pull/6298)
    + This fixed a regression that was introduced by [#5767](https://github.com/microsoft/STL/pull/5767) in the MSVC Build Tools 14.51.
  * Fixed a broken assertion message in `<syncstream>`'s implementation. [#6509](https://github.com/microsoft/STL/pull/6509)
  * Fixed bugs in parallel algorithms: [#6517](https://github.com/microsoft/STL/pull/6517)
    + Parallel `exclusive_scan()`, `inclusive_scan()`, `transform_exclusive_scan()`, and `transform_inclusive_scan()` had bogus code for handling different input and output element types, resulting in heap buffer overflows and incorrect results.
      - This fixed a regression that was introduced by [#4701](https://github.com/microsoft/STL/pull/4701) in VS 2022 17.12.
    + Parallel `set_intersection()` produced incorrect results.
    + Parallel `sort()` terminated under low memory conditions instead of falling back to the serial algorithm.
  * Fixed the x64 AVX2 vectorized implementations of `min_element()`, `max_element()`, `minmax_element()`, and their `ranges` counterparts to return correct results. [#6521](https://github.com/microsoft/STL/pull/6521) [#6536](https://github.com/microsoft/STL/pull/6536)
    + This fixed a regression that was introduced by [#4917](https://github.com/microsoft/STL/pull/4917) in VS 2022 17.13.
  * Fixed a bug affecting CUDA device code calling `copysign(float, float)`. [#6530](https://github.com/microsoft/STL/pull/6530)
    + This fixed a regression that was introduced by [#6157](https://github.com/microsoft/STL/pull/6157) in the MSVC Build Tools 14.51.
  * Fixed `/Zc:cmath`'s behavior when it replaces inclusions of `<math.h>` with the STL-internal `<__msvc_math.hpp>` powered by LLVM-libc: [#6619](https://github.com/microsoft/STL/pull/6619)
    + The header's idempotency has been relaxed to match the UCRT's behavior, so defining [`_USE_MATH_DEFINES`](https://learn.microsoft.com/cpp/c-runtime-library/math-constants) and including the header again will make the macro take effect. (The STL's `<cmath>` remains truly idempotent.)
    + The header now provides `abs(int)`, `abs(long)`, and `abs(long long)`, which is superior to the UCRT's behavior of providing only `abs(int)`.
- Improved performance:
  * Improved `<regex>` performance:
    + For greedy loops over fixed strings. [#6464](https://github.com/microsoft/STL/pull/6464) [#6486](https://github.com/microsoft/STL/pull/6486)
    + For greedy wildcard loops. [#6475](https://github.com/microsoft/STL/pull/6475) [#6531](https://github.com/microsoft/STL/pull/6531)
    + For greedy single-character loops. [#6499](https://github.com/microsoft/STL/pull/6499)
    + For greedy multi-character loops. [#6506](https://github.com/microsoft/STL/pull/6506)
    + For greedy loops of small or negated empty character classes. [#6540](https://github.com/microsoft/STL/pull/6540)
  * Added ARM64 SVE vectorized implementations of:
    + `unique()`, `unique_copy()`, `ranges::unique`, `ranges::unique_copy`. [#6462](https://github.com/microsoft/STL/pull/6462)
  * Added ARM64 SVE2 vectorized implementations of:
    + `find_first_of()`, `ranges::find_first_of`, `basic_string::find_first_of()`, and `basic_string_view::find_first_of()` for 1-byte and 2-byte elements. [#6468](https://github.com/microsoft/STL/pull/6468)
  * Slightly improved the performance of ARM64 SVE vectorized algorithms. [#6515](https://github.com/microsoft/STL/pull/6515)
  * Skipped dead scalar code, slightly improving the x64/x86 vectorized implementations of:
    + The `minmax_element()` and `minmax()` families, and their `ranges` counterparts. [#6537](https://github.com/microsoft/STL/pull/6537)
    + `search_n()` and `ranges::search_n`. [#6539](https://github.com/microsoft/STL/pull/6539)
  * Improved the performance of signed 128-bit multiplications. [#6406](https://github.com/microsoft/STL/pull/6406)
  * Improved `independent_bits_engine` performance by making some computation `constexpr`. [#6497](https://github.com/microsoft/STL/pull/6497)
  * Significantly improved `normal_distribution` performance by implementing Christopher D. McFarland's [modified ziggurat algorithm](https://arxiv.org/abs/1403.6870). [#6104](https://github.com/microsoft/STL/pull/6104)
- Enhanced behavior:
  * Updated the STL now that future leap seconds have been abolished, including the possibility of negative leap seconds: [#6507](https://github.com/microsoft/STL/pull/6507)
    + Removed never-exercised machinery for dynamically loading leap second info from the OS, handling negative leap seconds, and handling leap seconds in `file_clock`.
    + Changed `file_clock` to have `to_sys()`/`from_sys()` instead of `to_utc()`/`from_utc()`.
  * Simplified `variant`'s spaceship operator. [#6447](https://github.com/microsoft/STL/pull/6447)
  * Removed the non-Standard `future_error(error_code)` constructor. [#6510](https://github.com/microsoft/STL/pull/6510)
  * Improved `<mutex>`'s implementation to use the normal machinery for debug assertion dialogs instead of attempting to print messages to `stderr`. [#6511](https://github.com/microsoft/STL/pull/6511)
  * The `char_traits` primary template now `static_assert`s that it is only provided for the fundamental character types. [#6099](https://github.com/microsoft/STL/pull/6099)
- Improved test coverage:
  * Updated our LLVM submodule, including new tests. [#6469](https://github.com/microsoft/STL/pull/6469) [#6599](https://github.com/microsoft/STL/pull/6599)
  * Improved tests to be more careful about including headers in the proper Standard modes. [#6516](https://github.com/microsoft/STL/pull/6516)
  * Fixed minor issues in our Python test harness. [#6553](https://github.com/microsoft/STL/pull/6553) [#6585](https://github.com/microsoft/STL/pull/6585)
- Improved documentation:
  * Added and updated comments. [#6401](https://github.com/microsoft/STL/pull/6401) [#6482](https://github.com/microsoft/STL/pull/6482)
- Code cleanups:
  * Simplified the vectorized implementations of the `minmax_element()` family. [#6459](https://github.com/microsoft/STL/pull/6459) [#6472](https://github.com/microsoft/STL/pull/6472) [#6495](https://github.com/microsoft/STL/pull/6495)
  * Removed compiler bug workarounds. [#6474](https://github.com/microsoft/STL/pull/6474) [#6491](https://github.com/microsoft/STL/pull/6491) [#6514](https://github.com/microsoft/STL/pull/6514) [#6615](https://github.com/microsoft/STL/pull/6615)
  * Various cleanups (described in detail in the PRs, not repeated here). [#6501](https://github.com/microsoft/STL/pull/6501) [#6496](https://github.com/microsoft/STL/pull/6496) [#6503](https://github.com/microsoft/STL/pull/6503) [#6512](https://github.com/microsoft/STL/pull/6512)
  * Removed a long-unused internal `_Is_checked_helper`. [#6538](https://github.com/microsoft/STL/pull/6538)
- Infrastructure improvements:
  * Updated the CI to use [Dpdsv7](https://learn.microsoft.com/azure/virtual-machines/sizes/general-purpose/dpdsv7-series) (Azure Cobalt 200) VMs. [#6615](https://github.com/microsoft/STL/pull/6615)
  * Updated dependencies. [#6469](https://github.com/microsoft/STL/pull/6469) [#6491](https://github.com/microsoft/STL/pull/6491) [#6514](https://github.com/microsoft/STL/pull/6514) [#6615](https://github.com/microsoft/STL/pull/6615)
    + Updated MSVC Compiler to 19.53.37019 (now required).
    + Updated Python to 3.15.3 (now required).
    + Updated CUDA to 13.5.1 (now required).
    + Updated Google Benchmark to 1.10.0.
- Build system improvements:
  * Improved how CMake configures the STL's test coverage on ARM64. [#6384](https://github.com/microsoft/STL/pull/6384)
- Updated `_MSVC_STL_UPDATE`. [#6469](https://github.com/microsoft/STL/pull/6469) [#6498](https://github.com/microsoft/STL/pull/6498) [#6545](https://github.com/microsoft/STL/pull/6545)

# MSVC Build Tools 14.52
This shipped in VS 2026 18.12.

- The STL is **C++23 feature complete**.
- Merged C++23 features:
  * [P0533R9](https://wg21.link/P0533R9) [#6413](https://github.com/microsoft/STL/pull/6413) [#6430](https://github.com/microsoft/STL/pull/6430) [#6425](https://github.com/microsoft/STL/pull/6425) [#6434](https://github.com/microsoft/STL/pull/6434) [#6438](https://github.com/microsoft/STL/pull/6438) [#6446](https://github.com/microsoft/STL/pull/6446) [#6456](https://github.com/microsoft/STL/pull/6456) `constexpr` For `<cmath>` And `<cstdlib>`
    + Initially supported for MSVC only, under the compiler option `/Zc:cmath`. (Clang and EDG support will be enabled when the necessary compiler machinery becomes available.)
  * [P2674R1](https://wg21.link/P2674R1) [#6260](https://github.com/microsoft/STL/pull/6260) `is_implicit_lifetime`
    + Now implemented for EDG. Previously implemented for Clang by [#5445](https://github.com/microsoft/STL/pull/5445) and for MSVC by [#6095](https://github.com/microsoft/STL/pull/6095) in MSVC Build Tools 14.51.
- Merged LWG issue resolutions:
  * [LWG-2746](https://cplusplus.github.io/LWG/issue2746) [#6234](https://github.com/microsoft/STL/pull/6234) Inconsistency between requirements for `emplace` between `optional` and `variant`
  * [LWG-3599](https://cplusplus.github.io/LWG/issue3599) [#6268](https://github.com/microsoft/STL/pull/6268) The `const` overload of `lazy_split_view::begin` should be constrained by `const Pattern`
  * [LWG-3662](https://cplusplus.github.io/LWG/issue3662) [#6235](https://github.com/microsoft/STL/pull/6235) `basic_string::append/assign(NTBS, pos, n)` suboptimal
  * [LWG-3797](https://cplusplus.github.io/LWG/issue3797) [#6310](https://github.com/microsoft/STL/pull/6310) `elements_view` insufficiently constrained
  * [LWG-3831](https://cplusplus.github.io/LWG/issue3831) [#6227](https://github.com/microsoft/STL/pull/6227) Two-digit formatting of negative `year` is ambiguous
  * [LWG-3834](https://cplusplus.github.io/LWG/issue3834) [#6426](https://github.com/microsoft/STL/pull/6426) Missing `constexpr` for `std::intmax_t` math functions in `<cinttypes>`
  * [LWG-3891](https://cplusplus.github.io/LWG/issue3891) [#6233](https://github.com/microsoft/STL/pull/6233) [LWG-3870](https://cplusplus.github.io/LWG/issue3870) breaks `std::expected<cv T, E>`
  * [LWG-4026](https://cplusplus.github.io/LWG/issue4026) [#6274](https://github.com/microsoft/STL/pull/6274) Assignment operators of `std::expected` should propagate triviality
  * [LWG-4125](https://cplusplus.github.io/LWG/issue4125) [#6322](https://github.com/microsoft/STL/pull/6322) `move_iterator`'s default constructor should be constrained
  * [LWG-4218](https://cplusplus.github.io/LWG/issue4218) [#6324](https://github.com/microsoft/STL/pull/6324) Constraint recursion in `basic_const_iterator`'s relational operators due to ADL + [CWG-2369](https://cplusplus.github.io/CWG/issues/2369.html)
  * [LWG-4223](https://cplusplus.github.io/LWG/issue4223) [#6305](https://github.com/microsoft/STL/pull/6305) Deduction guides for maps are mishandling tuples and references
  * [LWG-4259](https://cplusplus.github.io/LWG/issue4259) [#6236](https://github.com/microsoft/STL/pull/6236) [P1148R0](https://wg21.link/P1148R0) changed the return values of searching functions of `std::basic_string` on some platforms
  * [LWG-4314](https://cplusplus.github.io/LWG/issue4314) [#6244](https://github.com/microsoft/STL/pull/6244) Missing move in `mdspan` layout `mapping::operator()`
  * [LWG-4324](https://cplusplus.github.io/LWG/issue4324) [#6238](https://github.com/microsoft/STL/pull/6238) `unique_ptr<void>::operator*` is not SFINAE-friendly
  * [LWG-4481](https://cplusplus.github.io/LWG/issue4481) [#6232](https://github.com/microsoft/STL/pull/6232) Disallow `chrono::duration<const T, P>`
  * [LWG-4497](https://cplusplus.github.io/LWG/issue4497) [#6228](https://github.com/microsoft/STL/pull/6228) `std::nullopt_t` should be comparable
  * [LWG-4506](https://cplusplus.github.io/LWG/issue4506) [#6225](https://github.com/microsoft/STL/pull/6225) `source_location` is explicitly unspecified if is `constexpr` or not
  * [LWG-4510](https://cplusplus.github.io/LWG/issue4510) [#6224](https://github.com/microsoft/STL/pull/6224) Ambiguity of `std::ranges::advance` and `std::ranges::next` when the difference type is also a sentinel type
  * [LWG-4511](https://cplusplus.github.io/LWG/issue4511) [#6231](https://github.com/microsoft/STL/pull/6231) Inconsistency between the deduction guide of `std::mdspan` taking `(data_handle_type, mapping_type, accessor_type)` and the corresponding constructor
- Fixed bugs:
  * Fixed `mdspan` to require its `element_type` to be an object type. [#6251](https://github.com/microsoft/STL/pull/6251)
  * Fixed `start_lifetime_as()` and `start_lifetime_as_array()` to be `export`ed from the Standard Library Modules. [#6254](https://github.com/microsoft/STL/pull/6254)
  * Fixed a stack buffer overflow in `chrono::parse()` with modified widths. [#6270](https://github.com/microsoft/STL/pull/6270) [#6280](https://github.com/microsoft/STL/pull/6280)
  * Fixed Special Math `ellint_2()` to return correct results when the angle is close to `2 * pi`. [#6346](https://github.com/microsoft/STL/pull/6346)
  * Fixed `piecewise_linear_distribution`'s behavior when consecutive weights are nearly equal. [#6350](https://github.com/microsoft/STL/pull/6350)
  * Fixed the ARM64/ARM64EC vectorized implementation of `wstring::find_first_of()` to avoid an infinite loop. [#6345](https://github.com/microsoft/STL/pull/6345)
    + This fixed a regression that was introduced by [#6141](https://github.com/microsoft/STL/pull/6141) in the MSVC Build Tools 14.51, and the fix was backported to that release.
  * Fixed the ARM64/ARM64EC vectorized implementation of the `minmax_element()` family to correctly handle very specific patterns of unsigned elements. [#6376](https://github.com/microsoft/STL/pull/6376)
    + This fixed a regression that was introduced by [#5949](https://github.com/microsoft/STL/pull/5949) in the MSVC Build Tools 14.51.
  * Fixed the x64/x86 and ARM64/ARM64EC vectorized implementations of `replace_copy()` to correctly handle the extremely unusual scenario of replacing `bool` elements with values greater than `1`. [#6381](https://github.com/microsoft/STL/pull/6381)
    + This fixed a regression that was introduced by [#5980](https://github.com/microsoft/STL/pull/5980) and [#6090](https://github.com/microsoft/STL/pull/6090) in the MSVC Build Tools 14.51.
- Improved performance:
  * Improved `<regex>` performance:
    + For lookahead assertions. [#6199](https://github.com/microsoft/STL/pull/6199)
    + For empty alternatives. [#6249](https://github.com/microsoft/STL/pull/6249)
    + For `regex_iterator`. [#6262](https://github.com/microsoft/STL/pull/6262)
    + For `?` quantifiers. [#6267](https://github.com/microsoft/STL/pull/6267)
    + For non-capturing groups. [#6359](https://github.com/microsoft/STL/pull/6359)
    + For `match_results`. [#6423](https://github.com/microsoft/STL/pull/6423)
    + For `regex` construction. [#6453](https://github.com/microsoft/STL/pull/6453)
  * Added ARM64 SVE vectorized implementations of:
    + `replace()` and `ranges::replace`. [#6195](https://github.com/microsoft/STL/pull/6195)
    + `remove()`, `remove_copy()`, `ranges::remove`, and `ranges::remove_copy`. [#6407](https://github.com/microsoft/STL/pull/6407)
    + `bitset`'s conversions to/from strings: [#6420](https://github.com/microsoft/STL/pull/6420)
      - `bitset::to_string()` and `operator<<(basic_ostream&, const bitset&)`.
      - `bitset`'s constructors from strings and `operator>>(basic_istream&, bitset&)`.
  * Improved the ARM64/ARM64EC vectorized implementations of:
    + `reverse()` and `ranges::reverse`. [#6275](https://github.com/microsoft/STL/pull/6275)
  * Improved the performance of 128-bit multiplications:
    + Significantly for ARM64/ARM64EC. [#6281](https://github.com/microsoft/STL/pull/6281)
    + Slightly for x86. [#6356](https://github.com/microsoft/STL/pull/6356)
  * Improved the performance of comparing `<random>` distributions. [#6454](https://github.com/microsoft/STL/pull/6454)
- Enhanced behavior:
  * Silenced a new compiler warning C4877 in the STL. [#6279](https://github.com/microsoft/STL/pull/6279)
- Improved test coverage:
  * Updated tests for upcoming compiler changes. [#6165](https://github.com/microsoft/STL/pull/6165)
  * Fixed CodeQL warnings in Python test scripts. [#6230](https://github.com/microsoft/STL/pull/6230)
  * Updated our LLVM submodule, including new tests. [#6265](https://github.com/microsoft/STL/pull/6265) [#6297](https://github.com/microsoft/STL/pull/6297) [#6385](https://github.com/microsoft/STL/pull/6385) [#6395](https://github.com/microsoft/STL/pull/6395)
  * Worked around more assertions in the `lerp()` test on ARM64. [#6266](https://github.com/microsoft/STL/pull/6266)
  * Improved slow tests to run faster. [#6455](https://github.com/microsoft/STL/pull/6455)
- Code cleanups:
  * Removed compiler bug workarounds. [#6197](https://github.com/microsoft/STL/pull/6197) [#6260](https://github.com/microsoft/STL/pull/6260) [#6282](https://github.com/microsoft/STL/pull/6282) [#6296](https://github.com/microsoft/STL/pull/6296) [#6346](https://github.com/microsoft/STL/pull/6346) [#6364](https://github.com/microsoft/STL/pull/6364) [#6419](https://github.com/microsoft/STL/pull/6419) [#6444](https://github.com/microsoft/STL/pull/6444) [#6460](https://github.com/microsoft/STL/pull/6460)
  * Removed alternate codepaths for App and OneCore builds. [#6190](https://github.com/microsoft/STL/pull/6190)
  * Removed an unnecessary escape hatch in `<random>`. [#6246](https://github.com/microsoft/STL/pull/6246)
  * Various cleanups (described in detail in the PRs, not repeated here). [#6256](https://github.com/microsoft/STL/pull/6256) [#6306](https://github.com/microsoft/STL/pull/6306)
  * `<regex>` cleanups. [#6261](https://github.com/microsoft/STL/pull/6261) [#6289](https://github.com/microsoft/STL/pull/6289) [#6441](https://github.com/microsoft/STL/pull/6441)
  * `<charconv>` cleanups. [#6440](https://github.com/microsoft/STL/pull/6440)
  * Removed comments that were citing proposed resolutions for LWG issues, now that those issues have been officially resolved by the November 2025 and March 2026 meetings. [#6358](https://github.com/microsoft/STL/pull/6358) [#6416](https://github.com/microsoft/STL/pull/6416)
  * Recorded that [P3235R3](https://wg21.link/P3235R3) "`std::print` More Types Faster With Less Memory" has been fully implemented. [#6377](https://github.com/microsoft/STL/issues/6377)
    + This was completed by [#5883](https://github.com/microsoft/STL/pull/5883) in the MSVC Build Tools 14.51.
  * Removed broken, inactive test code. [#6415](https://github.com/microsoft/STL/pull/6415)
  * Simplified how the vectorized implementations of the `minmax_element()` family handle signed versus unsigned elements. [#6450](https://github.com/microsoft/STL/pull/6450)
- Infrastructure improvements:
  * Updated the CI to use [Dpdsv6](https://learn.microsoft.com/azure/virtual-machines/sizes/general-purpose/dpdsv6-series) and [Fadsv7](https://learn.microsoft.com/azure/virtual-machines/sizes/compute-optimized/fadsv7-series) VMs with local temporary storage. [#6362](https://github.com/microsoft/STL/pull/6362) [#6370](https://github.com/microsoft/STL/pull/6370) [#6444](https://github.com/microsoft/STL/pull/6444)
  * Pinned GitHub Actions to full-length commit hashes instead of major version numbers. [#6409](https://github.com/microsoft/STL/pull/6409)
  * Updated dependencies. [#6197](https://github.com/microsoft/STL/pull/6197) [#6260](https://github.com/microsoft/STL/pull/6260) [#6296](https://github.com/microsoft/STL/pull/6296) [#6346](https://github.com/microsoft/STL/pull/6346) [#6362](https://github.com/microsoft/STL/pull/6362) [#6385](https://github.com/microsoft/STL/pull/6385) [#6419](https://github.com/microsoft/STL/pull/6419) [#6444](https://github.com/microsoft/STL/pull/6444) [#6460](https://github.com/microsoft/STL/pull/6460)
    + Updated MSVC Compiler to 19.52.36807 (now required).
    + Updated Clang to 22.1.3 (now required).
    + Updated CMake to 4.3.1 (now required).
    + Updated Python to 3.14.7 (now required).
    + Updated Windows 11 SDK to 10.0.28000 (now required for STL development, but not usage).
    + Updated CUDA to 13.4.2 (now required).
    + Updated Boost.Math to 1.92.0.
- Updated `_MSVC_STL_UPDATE`. [#6271](https://github.com/microsoft/STL/pull/6271) [#6301](https://github.com/microsoft/STL/pull/6301) [#6351](https://github.com/microsoft/STL/pull/6351) [#6393](https://github.com/microsoft/STL/pull/6393) [#6433](https://github.com/microsoft/STL/pull/6433)

# MSVC Build Tools 14.51
This shipped in VS 2026 18.6.

- Removed non-Standard features:
  * TR1, including the `std::tr1` namespace, the old `array::assign()` member function, the old `<random>` engines, and the old `<random>` distributions `uniform_int` and `uniform_real`.
 [#5763](https://github.com/microsoft/STL/pull/5763)
    + Deprecated since VS 2017 15.5 in December 2017.
  * `<hash_map>` and `<hash_set>`. [#5764](https://github.com/microsoft/STL/pull/5764)
    + Deprecated since VS 2015 in July 2015.
  * `<experimental/filesystem>`. [#5765](https://github.com/microsoft/STL/pull/5765)
    + Deprecated since VS 2019 16.3 in September 2019.
  * `stdext::checked_array_iterator` and `stdext::unchecked_array_iterator`. [#5817](https://github.com/microsoft/STL/pull/5817)
    + Deprecated since VS 2022 17.8 in November 2023 (for C++17 and later) and VS 2022 17.11 in August 2024 (unconditionally).
  * `basic_istream::ipfx()`/`isfx()` and `basic_ostream::opfx()`/`osfx()`. [#5834](https://github.com/microsoft/STL/pull/5834)
    + Deprecated since VS 2022 17.9 in February 2024 (for C++17 and later) and VS 2022 17.11 in August 2024 (unconditionally).
  * `locale::empty()`. [#5834](https://github.com/microsoft/STL/pull/5834)
    + Deprecated since VS 2022 17.14 in May 2025.
- Merged C++26 features:
  * [P3016R6](https://wg21.link/P3016R6) [#5847](https://github.com/microsoft/STL/pull/5847) Resolve Inconsistencies In `begin`/`end` For `valarray` And Braced Initializer Lists
  * [P3349R1](https://wg21.link/P3349R1) [#5683](https://github.com/microsoft/STL/pull/5683) Converting Contiguous Iterators To Pointers
  * [P3503R3](https://wg21.link/P3503R3) [#5630](https://github.com/microsoft/STL/pull/5630) Make Type-Erased Allocator Use In `promise` And `packaged_task` Consistent
  * [P3612R1](https://wg21.link/P3612R1) [#5848](https://github.com/microsoft/STL/pull/5848) Harmonize Proxy-Reference Operations
- Merged C++23 features:
  * [P0429R9](https://wg21.link/P0429R9) [#6071](https://github.com/microsoft/STL/pull/6071) `<flat_map>`
    + [P1222R4](https://wg21.link/P1222R4) `<flat_set>`
    + [P3567R2](https://wg21.link/P3567R2) `flat_meow` Fixes
  * [P2255R2](https://wg21.link/P2255R2) [#5537](https://github.com/microsoft/STL/pull/5537) [#6095](https://github.com/microsoft/STL/pull/6095) Type Traits To Detect References Binding To Temporaries
  * [P2590R2](https://wg21.link/P2590R2) [#6170](https://github.com/microsoft/STL/pull/6170) Explicit Lifetime Management
    + [P2679R2](https://wg21.link/P2679R2) Fixing `start_lifetime_as` And `start_lifetime_as_array`
    + Initially supported for MSVC only. (Clang and EDG support will be enabled when the necessary compiler builtins become available.)
  * [P2674R1](https://wg21.link/P2674R1) [#5445](https://github.com/microsoft/STL/pull/5445) [#6095](https://github.com/microsoft/STL/pull/6095) `is_implicit_lifetime`
    + Initially supported for MSVC and Clang only. (EDG support will be enabled when the necessary compiler builtins become available.)
- Merged C++20 Defect Reports:
  * [P3860R1](https://wg21.link/P3860R1) [#5846](https://github.com/microsoft/STL/pull/5846) Make `atomic_ref<T>` Convertible To `atomic_ref<const T>`
- Merged *partial* C++20 features:
  * [P0466R5](https://wg21.link/P0466R5) Layout-Compatibility And Pointer-Interconvertibility Traits
    + This feature was fully implemented for MSVC by [#1575](https://github.com/microsoft/STL/pull/1575) in VS 2019 16.10.
    + `is_layout_compatible` and `is_pointer_interconvertible_base_of` are now implemented for Clang, as the necessary compiler builtins recently became available. [#5621](https://github.com/microsoft/STL/pull/5621)
    + `is_pointer_interconvertible_with_class()` and `is_corresponding_member()` remain to be implemented for Clang, as the necessary compiler builtins are not yet available.
- Merged LWG issue resolutions:
  * [LWG-3090](https://cplusplus.github.io/LWG/issue3090) [#6050](https://github.com/microsoft/STL/pull/6050) What is \[time.duration.cons\]/4's "no overflow is induced in the conversion" intended to mean?
  * [LWG-3343](https://cplusplus.github.io/LWG/issue3343) [#5912](https://github.com/microsoft/STL/pull/5912) Ordering of calls to `unlock()` and `notify_all()` in *Effects* element of `notify_all_at_thread_exit()` should be reversed
  * [LWG-3436](https://cplusplus.github.io/LWG/issue3436) [#5920](https://github.com/microsoft/STL/pull/5920) `std::construct_at` should support arrays
  * [LWG-3617](https://cplusplus.github.io/LWG/issue3617) [#5921](https://github.com/microsoft/STL/pull/5921) `function`/`packaged_task` deduction guides and deducing `this`
    + This was originally implemented for MSVC by [#2966](https://github.com/microsoft/STL/pull/2966) in VS 2022 17.4. It's now implemented for Clang, after Clang 19 added complete support for [P0847R7](https://wg21.link/P0847R7) "Deducing `this`".
  * [LWG-4015](https://cplusplus.github.io/LWG/issue4015) [#6102](https://github.com/microsoft/STL/pull/6102) [LWG-3973](https://cplusplus.github.io/LWG/issue3973) broke `const` overloads of `std::optional` monadic operations
  * [LWG-4037](https://cplusplus.github.io/LWG/issue4037) [#6079](https://github.com/microsoft/STL/pull/6079) Static data members of `ctype_base` are not yet required to be usable in constant expressions
  * [LWG-4243](https://cplusplus.github.io/LWG/issue4243) [#5867](https://github.com/microsoft/STL/pull/5867) `as_bytes`/`as_writable_bytes` is broken with `span<volatile T>`
  * [LWG-4253](https://cplusplus.github.io/LWG/issue4253) [#5868](https://github.com/microsoft/STL/pull/5868) `basic_const_iterator` should provide `iterator_type`
  * [LWG-4257](https://cplusplus.github.io/LWG/issue4257) [#5895](https://github.com/microsoft/STL/pull/5895) Stream insertion for `chrono::local_time` should be constrained
  * [LWG-4266](https://cplusplus.github.io/LWG/issue4266) [#5880](https://github.com/microsoft/STL/pull/5880) `layout_stride::mapping` should treat empty mappings as exhaustive
  * [LWG-4272](https://cplusplus.github.io/LWG/issue4272) [#5900](https://github.com/microsoft/STL/pull/5900) For `rank == 0`, `layout_stride` is atypically convertible
  * [LWG-4274](https://cplusplus.github.io/LWG/issue4274) [#5893](https://github.com/microsoft/STL/pull/5893) The `chrono::hh_mm_ss` constructor is ill-formed for unsigned durations
  * [LWG-4294](https://cplusplus.github.io/LWG/issue4294) [#5869](https://github.com/microsoft/STL/pull/5869) `bitset(const CharT*)` constructor needs to be constrained
  * [LWG-4301](https://cplusplus.github.io/LWG/issue4301) [#5885](https://github.com/microsoft/STL/pull/5885) [#5940](https://github.com/microsoft/STL/pull/5940) `condition_variable{_any}::wait_{for, until}` should take timeout by value
  * [LWG-4312](https://cplusplus.github.io/LWG/issue4312) [#5904](https://github.com/microsoft/STL/pull/5904) Const and value category mismatch for `allocator_arg_t`/`allocator_arg` in the description of uses-allocator construction
  * [LWG-4366](https://cplusplus.github.io/LWG/issue4366) [#5896](https://github.com/microsoft/STL/pull/5896) Heterogeneous comparison of `expected` may be ill-formed
  * [LWG-4398](https://cplusplus.github.io/LWG/issue4398) [#5883](https://github.com/microsoft/STL/pull/5883) `enable_nonlocking_formatter_optimization` should be disabled for container adaptors
  * [LWG-4399](https://cplusplus.github.io/LWG/issue4399) [#5897](https://github.com/microsoft/STL/pull/5897) `enable_nonlocking_formatter_optimization` for `pair` and `tuple` needs `remove_cvref_t`
- Fixed bugs:
  * Massively overhauled `<regex>`:
    + Fixed `<regex>` to perform matching non-recursively, avoiding stack overflows and improving performance with additional optimizations. [#5703](https://github.com/microsoft/STL/pull/5703) [#5714](https://github.com/microsoft/STL/pull/5714) [#5734](https://github.com/microsoft/STL/pull/5734) [#5745](https://github.com/microsoft/STL/pull/5745) [#5762](https://github.com/microsoft/STL/pull/5762) [#5774](https://github.com/microsoft/STL/pull/5774) [#5790](https://github.com/microsoft/STL/pull/5790) [#5798](https://github.com/microsoft/STL/pull/5798) [#5818](https://github.com/microsoft/STL/pull/5818) [#5828](https://github.com/microsoft/STL/pull/5828) [#5835](https://github.com/microsoft/STL/pull/5835) [#5865](https://github.com/microsoft/STL/pull/5865) [#5889](https://github.com/microsoft/STL/pull/5889) [#5918](https://github.com/microsoft/STL/pull/5918) [#5939](https://github.com/microsoft/STL/pull/5939) [#5954](https://github.com/microsoft/STL/pull/5954) [#5961](https://github.com/microsoft/STL/pull/5961) [#6005](https://github.com/microsoft/STL/pull/6005) [#6022](https://github.com/microsoft/STL/pull/6022) [#6026](https://github.com/microsoft/STL/pull/6026) [#6055](https://github.com/microsoft/STL/pull/6055) [#6092](https://github.com/microsoft/STL/pull/6092) [#6127](https://github.com/microsoft/STL/pull/6127) [#6146](https://github.com/microsoft/STL/pull/6146) [#6147](https://github.com/microsoft/STL/pull/6147) [#6162](https://github.com/microsoft/STL/pull/6162) [#6164](https://github.com/microsoft/STL/pull/6164) [#6189](https://github.com/microsoft/STL/pull/6189) [#6191](https://github.com/microsoft/STL/pull/6191)
    + Fixed `<regex>` bugs when parsing repetitions in extremely unusual cases. [#5716](https://github.com/microsoft/STL/pull/5716)
    + Fixed `<regex>` to avoid throwing a `regex_error` when a repeated pattern contains a lookahead assertion. [#5793](https://github.com/microsoft/STL/pull/5793)
      - This fixed a regression that was introduced by [#5456](https://github.com/microsoft/STL/pull/5456) in the MSVC Build Tools 14.50, and the fix was backported to that release.
    + Fixed `<regex>` to perform matching correctly when a loop has a bounded number of repetitions and a context-dependent empty alternative. [#5820](https://github.com/microsoft/STL/pull/5820)
    + Fixed `<regex>` to properly update `match_results` for a default-constructed `basic_regex`. [#6185](https://github.com/microsoft/STL/pull/6185)
  * Fixed `basic_string::resize_and_overwrite()` to require the given operation to return an integer-like type. [#5695](https://github.com/microsoft/STL/pull/5695)
  * Added a compiler bug workaround for Clang x86, fixing 64-bit `atomic` behavior. [#5708](https://github.com/microsoft/STL/pull/5708)
  * Fixed the `vector<bool>` optimization for `copy()` to avoid a forbidden negative shift in a specific scenario. [#5726](https://github.com/microsoft/STL/pull/5726)
  * Fixed `independent_bits_engine` to avoid forbidden full shifts in specific scenarios. [#5740](https://github.com/microsoft/STL/pull/5740)
  * Fixed compiler errors in `vector` when programs are taking advantage of our non-Standard legacy support for mismatched allocator types (i.e. `vector<T, MyAlloc<U>>`, which is forbidden by the Standard). [#5729](https://github.com/microsoft/STL/pull/5729)
    + This fixed a regression that was introduced by [#4977](https://github.com/microsoft/STL/pull/4977) in VS 2022 17.13.
  * Fixed compiler warnings and errors in `basic_string` for allocators with unusual `size_type`s. [#5562](https://github.com/microsoft/STL/pull/5562) [#5775](https://github.com/microsoft/STL/pull/5775)
  * Fixed a crash in the x64/x86 vectorized implementations of `wstring::find_first_of()` and `wstring::find_last_of()` that was specific to searching for certain combinations of characters inside and outside the \[0, 255\] range. [#5758](https://github.com/microsoft/STL/pull/5758)
    + This fixed a regression that was introduced by [#5029](https://github.com/microsoft/STL/pull/5029) in VS 2022 17.14.
    + This fix was backported to VS 2022 17.14.20 and the MSVC Build Tools 14.50.
  * Fixed `std::pow(dbl, 2)` to return `dbl * dbl` as a special case, working around an accuracy issue in UCRT `::pow()` that affects ~0.04% of `double` values. [#5771](https://github.com/microsoft/STL/pull/5771)
    + This fixed a regression that was introduced by [#903](https://github.com/microsoft/STL/pull/903) in VS 2019 16.8.
    + For example, the square of 0.96211481342217475276612503876094706356525421142578125 (hexfloat `0x1.ec9a50154a6f9p-1`) is mathematically 0.9256649142063861358000347706773514725967013405547974870554600612150564220570458928705193102359771728515625, which cannot be exactly represented as a 64-bit `double`. UCRT `::pow(x, 2.0)` returns 0.92566491420638608023097049226635135710239410400390625 (hexfloat `0x1.d9f0c06b2463dp-1`), but `x * x` returns 0.9256649142063861912532729547820053994655609130859375 (hexfloat `0x1.d9f0c06b2463ep-1`). The `double` value of `x * x` is slightly closer to the mathematically exact square, therefore it is correctly rounded and should be returned.
  * Fixed `ranges::to`, allowing it to create unions. [#5794](https://github.com/microsoft/STL/pull/5794)
  * Fixed `stable_sort()`, `stable_partition()`, and `inplace_merge()` to handle over-aligned elements by default. [#5807](https://github.com/microsoft/STL/pull/5807)
  * Fixed `ranges::partition` to meet the Standard's complexity requirements for bidirectional non-common ranges. [#5887](https://github.com/microsoft/STL/pull/5887)
  * Fixed the `noexcept` specification of an internal helper function for debug checks of strict weak orderings, affecting extremely unusual comparison function objects with non-`bool` return types. [#5931](https://github.com/microsoft/STL/pull/5931)
  * Fixed various classes and functions to accept only cv-unqualified types as standard signed and unsigned integer types. [#5946](https://github.com/microsoft/STL/pull/5946)
  * Fixed compiler errors in `<chrono>` formatting for `duration`s with unsigned representation types. [#5947](https://github.com/microsoft/STL/pull/5947)
  * Fixed `piecewise_constant_distribution`, `piecewise_linear_distribution`, and their `param_type`s to avoid inheriting from `discrete_distribution` and its `param_type`. [#6032](https://github.com/microsoft/STL/pull/6032)
  * Fixed `<format>`'s handling of certain characters in non-Unicode code pages. [#6059](https://github.com/microsoft/STL/pull/6059)
  * Fixed `<locale>` to properly reject overlong UTF-8 forms. [#6060](https://github.com/microsoft/STL/pull/6060)
  * Fixed `filesystem::copy()` for junctions on x86. [#6064](https://github.com/microsoft/STL/pull/6064)
  * Fixed `filesystem::absolute()`'s behavior for empty paths to conform to the Standard. [#6132](https://github.com/microsoft/STL/pull/6132)
  * Fixed `filesystem::equivalent()` (and `filesystem::copy()` with `overwrite_existing`) to behave correctly on filesystems like FAT32 that don't support 128-bit file IDs. [#6187](https://github.com/microsoft/STL/pull/6187)
    + This fixed a regression that was introduced by [#5434](https://github.com/microsoft/STL/pull/5434) in the MSVC Build Tools 14.50.
  * Fixed `get_money()` and `put_money()` to enforce the Standard's type requirements for `long double` or `basic_string`. [#6072](https://github.com/microsoft/STL/pull/6072)
  * Fixed the STL to follow [P2615R1](https://wg21.link/P2615R1) Meaningful Exports, which forbids `extern "C++"` from being directly applied to an explicit specialization. [#6074](https://github.com/microsoft/STL/pull/6074)
  * Fixed compiler errors in `variant`'s copy assignment operator involving unusual types with `explicit` copy constructors. [#6086](https://github.com/microsoft/STL/pull/6086)
  * Fixed iostreams to avoid changing the global locale permanently when the locale name contains non-ASCII characters. [#5781](https://github.com/microsoft/STL/pull/5781) [#6179](https://github.com/microsoft/STL/pull/6179)
  * Fixed `<chrono>` to properly handle daylight saving time for time zones that used it in the past but later abolished it. [#6097](https://github.com/microsoft/STL/pull/6097)
  * Fixed compiler errors in `any`'s constructor involving unusual types. [#6114](https://github.com/microsoft/STL/pull/6114)
  * Fixed `numeric_limits<IntegralType>::traps`. [#5816](https://github.com/microsoft/STL/pull/5816)
  * Fixed a compiler error in `<complex>` with Clang 22. [#6137](https://github.com/microsoft/STL/pull/6137)
    + This involved the `_mm_fmsub_sd()` intrinsic.
  * Fixed `time_get::do_get()` to properly handle the conversion specifications:
    + `%c` and `%x`. [#6133](https://github.com/microsoft/STL/pull/6133)
    + `%%`. [#6140](https://github.com/microsoft/STL/pull/6140)
  * Fixed `num_put::do_put()` to avoid relying on `frexp()`'s unspecified behavior for infinity and NaN. [#6168](https://github.com/microsoft/STL/pull/6168)
- Improved performance:
  * Improved `<ranges>` performance by adding an optimized implementation of divide-ceiling for 128-bit integers. [#5637](https://github.com/microsoft/STL/pull/5637)
  * Updated `<complex>` to use Fused Multiply-Add (FMA) intrinsics for Clang. [#5721](https://github.com/microsoft/STL/pull/5721)
  * Optimized `sample()`, `shuffle()`, `ranges::sample`, and `ranges::shuffle` by using Daniel Lemire's algorithm [Fast Random Integer Generation in an Interval](https://arxiv.org/abs/1805.10941).
    + This was originally implemented for `uniform_int_distribution` by [#3012](https://github.com/microsoft/STL/pull/3012) in VS 2022 17.5.
  * Added x64/x86 vectorized implementations of:
    + `includes()` and `ranges::includes`. [#5590](https://github.com/microsoft/STL/pull/5590)
    + `replace_copy()` and `ranges::replace_copy`. [#5980](https://github.com/microsoft/STL/pull/5980)
  * Added ARM64/ARM64EC vectorized implementations of: [#6084](https://github.com/microsoft/STL/pull/6084)
    + `swap_ranges()` and `ranges::swap_ranges`. [#5819](https://github.com/microsoft/STL/pull/5819)
    + `rotate()` and `ranges::rotate`. [#5845](https://github.com/microsoft/STL/pull/5845)
    + `reverse()`, `reverse_copy()`, `ranges::reverse`, and `ranges::reverse_copy`. [#5870](https://github.com/microsoft/STL/pull/5870)
    + `min_element()`, `max_element()`, `minmax_element()`, `ranges::min_element`, `ranges::max_element`, and `ranges::minmax_element`. [#5949](https://github.com/microsoft/STL/pull/5949) [#6194](https://github.com/microsoft/STL/pull/6194)
    + `min()`, `max()`, `minmax()`, `ranges::min`, `ranges::max`, and `ranges::minmax`. [#5963](https://github.com/microsoft/STL/pull/5963)
    + `find()` and `ranges::find`. [#6003](https://github.com/microsoft/STL/pull/6003)
    + `is_sorted_until()` and `ranges::is_sorted_until`. [#6018](https://github.com/microsoft/STL/pull/6018)
    + `ranges::find_last`. [#6030](https://github.com/microsoft/STL/pull/6030)
    + `count()` and `ranges::count`. [#6049](https://github.com/microsoft/STL/pull/6049)
    + `adjacent_find()` and `ranges::adjacent_find`. [#6066](https://github.com/microsoft/STL/pull/6066)
    + `mismatch()` and `ranges::mismatch`. [#6075](https://github.com/microsoft/STL/pull/6075)
    + `includes()` and `ranges::includes`. [#6076](https://github.com/microsoft/STL/pull/6076)
    + `replace_copy()` and `ranges::replace_copy`. [#6090](https://github.com/microsoft/STL/pull/6090)
    + `find_first_of()` and `ranges::find_first_of`. [#6094](https://github.com/microsoft/STL/pull/6094) [#6115](https://github.com/microsoft/STL/pull/6115) [#6144](https://github.com/microsoft/STL/pull/6144)
      - Also `basic_string` and `basic_string_view`'s `find_first_of()` and `find_first_not_of()` member functions.
    + `search_n()` and `ranges::search_n`. [#6108](https://github.com/microsoft/STL/pull/6108)
    + `find_end()`, `search()`, `ranges::find_end`, and `ranges::search`. [#6139](https://github.com/microsoft/STL/pull/6139)
    + `basic_string` and `basic_string_view`'s `find_last_of()` and `find_last_not_of()` member functions. [#6141](https://github.com/microsoft/STL/pull/6141)
    + `remove()`, `remove_copy()`, `unique()`, `unique_copy()`, and their `ranges` counterparts. [#6143](https://github.com/microsoft/STL/pull/6143)
    + `bitset::to_string()` and `operator<<(basic_ostream&, const bitset&)`. [#6153](https://github.com/microsoft/STL/pull/6153)
    + `bitset`'s constructors from strings and `operator>>(basic_istream&, bitset&)`. [#6167](https://github.com/microsoft/STL/pull/6167)
  * Added ARM64 processor feature detection for future vectorized algorithms. [#6067](https://github.com/microsoft/STL/pull/6067)
  * Improved the x64/x86 vectorized implementations of:
    + `search_n()` and `ranges::search_n`. [#5544](https://github.com/microsoft/STL/pull/5544)
    + `mismatch()` and `ranges::mismatch`. [#5591](https://github.com/microsoft/STL/pull/5591)
    + `count()`, `find()`, `find_last()`, `remove()`, `remove_copy()`, `replace()`, and their `ranges` counterparts. [#5767](https://github.com/microsoft/STL/pull/5767)
    + `basic_string` and `basic_string_view`'s family of `find_meow_of()` member functions. [#6080](https://github.com/microsoft/STL/pull/6080)
  * Improved the vectorized algorithms for custom builds of the STL. [#6098](https://github.com/microsoft/STL/pull/6098)
  * Optimized `any::swap()` by avoiding unnecessary copies. [#5710](https://github.com/microsoft/STL/pull/5710)
  * Optimized `transform()` for `vector<bool>` with the unary function object `logical_not` and the binary function objects `logical_and`, `logical_or`, `equal_to`, `not_equal_to`, `less`, `less_equal`, `greater`, and `greater_equal`. [#5769](https://github.com/microsoft/STL/pull/5769) [#5796](https://github.com/microsoft/STL/pull/5796)
  * Optimized `all_of()`, `any_of()`, and `none_of()` for `vector<bool>` with the function objects `identity` and `logical_not`. [#5802](https://github.com/microsoft/STL/pull/5802)
  * Constructing a `move_only_function` from a `std::function` now avoids double-wrapping. [#5808](https://github.com/microsoft/STL/pull/5808) [#5919](https://github.com/microsoft/STL/pull/5919) [#5917](https://github.com/microsoft/STL/pull/5917) [#6031](https://github.com/microsoft/STL/pull/6031)
  * Optimized `steady_clock::now()` to more efficiently convert from a performance counter frequency of 24 MHz (commonly seen on ARM64 systems) to nanoseconds. [#5832](https://github.com/microsoft/STL/pull/5832)
  * Optimized `to_string()`, `to_wstring()`, and `to_chars()` for integers by printing digits in pairs. [#5691](https://github.com/microsoft/STL/pull/5691) [#6007](https://github.com/microsoft/STL/pull/6007)
  * The STL is now optimized for speed instead of size. [#6110](https://github.com/microsoft/STL/pull/6110)
  * Improved the all-bits-zero optimization in the `fill()` family. [#6145](https://github.com/microsoft/STL/pull/6145)
  * Improved the `uninitialized_copy()` algorithm family to call `memcpy()` instead of `memmove()` when possible, enabling certain compiler optimizations. [#6161](https://github.com/microsoft/STL/pull/6161)
- Enhanced behavior:
  * For C++20, enabled [P2404R3](https://wg21.link/P2404R3) Move-Only Types For Comparison Concepts. [#5928](https://github.com/microsoft/STL/pull/5928)
    + This was originally implemented for C++23 by [#3345](https://github.com/microsoft/STL/pull/3345) in VS 2022 17.6.
  * Unconditionally enabled [LWG-3187](https://cplusplus.github.io/LWG/issue3187) for uses-allocator construction.
    + This was originally implemented for C++20 by [#1668](https://github.com/microsoft/STL/pull/1668) in VS 2019 16.10.
  * Deprecated the non-Standard `<experimental/coroutine>`, `<experimental/generator>`, and `<experimental/resumable>` headers. [#5804](https://github.com/microsoft/STL/pull/5804)
  * Removed the confusing escape hatch macro `_ALLOW_RTCc_IN_STL`. The STL doesn't support the [`/RTCc`](https://learn.microsoft.com/cpp/build/reference/rtc-run-time-error-checks) compiler option because it rejects conformant code with runtime termination. Previously, the STL blocked `/RTCc` with a compiler error, but provided an escape hatch macro to suppress that compiler error (so that compile-time STL components, like `<type_traits>`, could theoretically be used). This escape hatch intentionally did nothing to the STL's conformant code that would attempt to avoid runtime termination, occasionally confusing users. Now that the escape hatch has been removed, users must remove the `/RTCc` compiler option. [#5906](https://github.com/microsoft/STL/pull/5906)
    + Note: The `/RTCs` and `/RTCu` compiler options (combined into `/RTC1`) are good and unaffected. They only complain about undefined behavior, and the STL is perfectly compatible with them.
  * Implemented compiler warnings when the Standard forbids user-defined specializations of Standard Library templates. [#5536](https://github.com/microsoft/STL/pull/5536) [#5937](https://github.com/microsoft/STL/pull/5937)
    + This uses the recently-implemented attributes `[[msvc::no_specializations("reason")]]` and `[[clang::no_specializations("reason")]]`.
  * Silenced spurious static analysis warnings in `vector<bool>::max_size()`. [#5707](https://github.com/microsoft/STL/pull/5707)
  * Silenced CodeQL warnings. [#5711](https://github.com/microsoft/STL/pull/5711)
  * Improved `<random>`'s engines and distributions to no longer derive from their non-Standard TR1 predecessors. [#5712](https://github.com/microsoft/STL/pull/5712)
  * Updated `tuple` to apply the resolution of [LWG-3677](https://wg21.link/lwg3677) "Is a *cv*-qualified `pair` specially handled in uses-allocator construction?". [#5669](https://github.com/microsoft/STL/pull/5669)
    + This was originally implemented for `pair` by [#3396](https://github.com/microsoft/STL/pull/3396) in VS 2022 17.7.
  * Updated `<format>` to handle Unicode 17. [#5571](https://github.com/microsoft/STL/pull/5571) [#5803](https://github.com/microsoft/STL/pull/5803)
  * Updated the Standard Library Modules, when used with the UCRT from the Windows 11 SDK 10.0.26100.6901 or newer, to remove a workaround that affected various `<ctime>` functions. [#5805](https://github.com/microsoft/STL/pull/5805)
  * Updated C++23 `move_only_function` to prepare for future interactions with C++26 features. [#5849](https://github.com/microsoft/STL/pull/5849)
  * Improved `is_clock_v` to perform stricter checks beyond the Standard's minimum requirements. [#5892](https://github.com/microsoft/STL/pull/5892)
  * Improved the accuracy of `poisson_distribution` and `binomial_distribution` by calling the UCRT's `lgamma()` function instead of highly inaccurate handwritten code. [#5891](https://github.com/microsoft/STL/pull/5891)
  * Improved `num_put::do_put()` to avoid any possibility of casting a negative `sprintf_s()` return value to `size_t`. [#5925](https://github.com/microsoft/STL/pull/5925)
  * Silenced the off-by-default [warning C4365](https://learn.microsoft.com/cpp/error-messages/compiler-warnings/compiler-warning-level-4-c4365) (signed/unsigned mismatch) when compiling `vector<bool>` with the highly unusual compiler option [`/J`](https://learn.microsoft.com/cpp/build/reference/j-default-char-type-is-unsigned). [#6013](https://github.com/microsoft/STL/pull/6013)
    + In general, the STL does not attempt to be clean with respect to off-by-default warnings, but we occasionally address them on a case-by-case basis.
  * Prevented non-Standard construction of the comparison category types `partial_ordering`, `weak_ordering`, and `strong_ordering`. [#5911](https://github.com/microsoft/STL/pull/5911)
  * Added ASan annotations to `optional<T>` for non-trivially-destructible `T`. [#6010](https://github.com/microsoft/STL/pull/6010)
  * Added compiler bug workarounds. [#6177](https://github.com/microsoft/STL/pull/6177)
  * Changed `unreachable()` to always fastfail in debug mode. [#6159](https://github.com/microsoft/STL/pull/6159)
- Improved debugger visualization:
  * Added a `c_str()` intrinsic function to `basic_string`'s visualizer, allowing conditional breakpoints like `strcmp(cat_name.c_str(), "Juliette Andromeda Meow") == 0`. [#5997](https://github.com/microsoft/STL/pull/5997)
  * Added visualizers for more comparison function objects. [#6016](https://github.com/microsoft/STL/pull/6016)
  * Improved visualizers for various iterators. [#6019](https://github.com/microsoft/STL/pull/6019)
  * Added visualizers for `<mdspan>` `extents`. [#6053](https://github.com/microsoft/STL/pull/6053)
- Improved test coverage:
  * Enabled ARM64EC test coverage for Clang. [#5717](https://github.com/microsoft/STL/pull/5717)
  * Removed `/analyze` from the libcxx test suite to reduce compiler memory consumption, as we have sufficient test coverage elsewhere. [#5724](https://github.com/microsoft/STL/pull/5724)
  * Fixed bogus tests for the most triumphant type trait functions `is_corresponding_member()` and `is_pointer_interconvertible_with_class()`. [#5730](https://github.com/microsoft/STL/pull/5730) [#5737](https://github.com/microsoft/STL/pull/5737)
  * Added test coverage for `constexpr` `vector<bool>`. [#5728](https://github.com/microsoft/STL/pull/5728)
  * Reactivated test coverage using Clang's Undefined Behavior Sanitizer (UBSan). [#5746](https://github.com/microsoft/STL/pull/5746)
  * Improved test coverage for `<filesystem>`. [#5749](https://github.com/microsoft/STL/pull/5749)
  * Added test coverage for `<filesystem>`'s long path support. [#5783](https://github.com/microsoft/STL/pull/5783) [#5799](https://github.com/microsoft/STL/pull/5799)
  * Added benchmarks for `<charconv>`'s floating-point `to_chars()`. [#5700](https://github.com/microsoft/STL/pull/5700)
  * Centralized test machinery for exercising code with varying levels of Instruction Set Architecture (ISA) extensions, and added assertions to verify that tests are being run on machines that actually support the highest level of ISA extensions being used. [#5874](https://github.com/microsoft/STL/pull/5874)
  * Updated our LLVM submodule, including new tests. [#5888](https://github.com/microsoft/STL/pull/5888) [#5955](https://github.com/microsoft/STL/pull/5955) [#6006](https://github.com/microsoft/STL/pull/6006) [#6058](https://github.com/microsoft/STL/pull/6058) [#6109](https://github.com/microsoft/STL/pull/6109)
  * Improved messages for syntax errors in expected test results. [#5948](https://github.com/microsoft/STL/pull/5948) [#6002](https://github.com/microsoft/STL/pull/6002)
  * Updated tests for upcoming compiler changes. [#5960](https://github.com/microsoft/STL/pull/5960) [#6111](https://github.com/microsoft/STL/pull/6111)
  * Added test coverage to ensure that various Standard headers (e.g. `<vector>`) provide the iterator range access functions (e.g. non-member `begin()` and `end()`). [#5968](https://github.com/microsoft/STL/pull/5968)
  * Categorized some test failures in the libcxx test suite. [#6073](https://github.com/microsoft/STL/pull/6073) [#6136](https://github.com/microsoft/STL/pull/6136)
  * Enabled tests after an x86-specific ASan bug was fixed. [#6083](https://github.com/microsoft/STL/pull/6083)
  * Added ARM64 ASan test coverage. [#6095](https://github.com/microsoft/STL/pull/6095) [#6157](https://github.com/microsoft/STL/pull/6157) [#6163](https://github.com/microsoft/STL/pull/6163)
  * Added test coverage for a `<regex>` regression that was fixed before it shipped. [#6122](https://github.com/microsoft/STL/pull/6122)
  * Updated test coverage to handle the [`/Zc:alignedNew-`](https://learn.microsoft.com/cpp/build/reference/zc-alignednew) compiler option, although without adding regular configurations for it. [#6087](https://github.com/microsoft/STL/pull/6087)
  * Added test coverage for vectorized algorithms that are only used when mixing x64 and ARM64EC object files. [#6107](https://github.com/microsoft/STL/pull/6107) [#6142](https://github.com/microsoft/STL/pull/6142) [#6182](https://github.com/microsoft/STL/pull/6182)
- Improved documentation:
  * Added and updated comments. [#6039](https://github.com/microsoft/STL/pull/6039) [#6043](https://github.com/microsoft/STL/pull/6043) [#6081](https://github.com/microsoft/STL/pull/6081) [#6160](https://github.com/microsoft/STL/pull/6160)
- Code cleanups:
  * Reduced code duplication for:
    + `<bit>` machinery. [#5696](https://github.com/microsoft/STL/pull/5696)
    + `vector<bool>` benchmarks. [#5732](https://github.com/microsoft/STL/pull/5732) [#5742](https://github.com/microsoft/STL/pull/5742)
    + `move_only_function`. [#5810](https://github.com/microsoft/STL/pull/5810)
  * Removed compiler bug workarounds. [#5717](https://github.com/microsoft/STL/pull/5717) [#5783](https://github.com/microsoft/STL/pull/5783) [#5809](https://github.com/microsoft/STL/pull/5809) [#6012](https://github.com/microsoft/STL/pull/6012) [#6095](https://github.com/microsoft/STL/pull/6095) [#6157](https://github.com/microsoft/STL/pull/6157)
  * Fixed a typo. [#5713](https://github.com/microsoft/STL/pull/5713)
  * Reworked internal macros to make it easier to add vectorized algorithms for ARM64. [#5801](https://github.com/microsoft/STL/pull/5801) [#6101](https://github.com/microsoft/STL/pull/6101)
  * Cleaned up the separately compiled implementations of vectorized algorithms:
    + Added `template` and `typename` keywords as required by the Standard. [#5743](https://github.com/microsoft/STL/pull/5743)
    + Removed unused functions. [#5744](https://github.com/microsoft/STL/pull/5744)
    + Avoided unnecessary unaligned memory accesses in `bitset`'s constructors from strings. [#5759](https://github.com/microsoft/STL/pull/5759)
    + Avoided unnecessary unaligned memory accesses in `swap_ranges()`, `ranges::swap_ranges`, `rotate()`, and `ranges::rotate`. [#5760](https://github.com/microsoft/STL/pull/5760)
    + Removed a bogus assumption (which was fortunately harmless). [#5761](https://github.com/microsoft/STL/pull/5761)
    + Added `const` and increased consistency for detecting 64-bit architectures. [#6089](https://github.com/microsoft/STL/pull/6089)
    + Added `[[nodiscard]]`. [#6192](https://github.com/microsoft/STL/pull/6192)
  * Various cleanups (described in detail in the PRs, not repeated here). [#5753](https://github.com/microsoft/STL/pull/5753) [#5922](https://github.com/microsoft/STL/pull/5922) [#5924](https://github.com/microsoft/STL/pull/5924) [#6183](https://github.com/microsoft/STL/pull/6183)
    + And [#5811](https://github.com/microsoft/STL/pull/5811) partially reverted by [#6188](https://github.com/microsoft/STL/pull/6188).
  * Simplified `<any>`'s implementation. [#5784](https://github.com/microsoft/STL/pull/5784)
  * Updated the STL's internal implementation to be compatible with .NET 8.0. [#5814](https://github.com/microsoft/STL/pull/5814)
  * Deleted dozens of files containing thousands of lines of unnecessary code for floating-point functions. [#5836](https://github.com/microsoft/STL/pull/5836) [#5959](https://github.com/microsoft/STL/pull/5959)
  * Avoided compiler warnings in the STL's separately compiled source files. [#5875](https://github.com/microsoft/STL/pull/5875) [#5876](https://github.com/microsoft/STL/pull/5876)
  * Removed comments that were citing proposed resolutions for LWG issues, now that those issues have been officially resolved by the November 2025 meeting. [#5909](https://github.com/microsoft/STL/pull/5909)
  * Simplified how `<chrono>` formatting validates modifier characters. [#5905](https://github.com/microsoft/STL/pull/5905)
  * Improved `zoned_time`'s constructors to be constrained with concepts instead of SFINAE. [#5907](https://github.com/microsoft/STL/pull/5907)
  * Used `if constexpr` to simplify:
    + Locale helper functions. [#5923](https://github.com/microsoft/STL/pull/5923)
    + `lock()` and `try_lock()`. [#5941](https://github.com/microsoft/STL/pull/5941)
  * Simplified `<atomic>`'s implementation by using `bit_cast()`. [#5973](https://github.com/microsoft/STL/pull/5973)
  * Changed `<cmath>`'s implementations of `lerp()` for `long double` to be consistent with other functions. [#6021](https://github.com/microsoft/STL/pull/6021)
  * Simplified internal macros for `[[nodiscard]]`. [#6061](https://github.com/microsoft/STL/pull/6061)
- Infrastructure improvements:
  * Added ARM64 runtime test coverage. [#5815](https://github.com/microsoft/STL/pull/5815)
  * Added ARM64EC runtime test coverage. [#5831](https://github.com/microsoft/STL/pull/5831)
  * Added a Configure Tests stage to Azure Pipelines, validating that test paths are properly listed in various files. [#5888](https://github.com/microsoft/STL/pull/5888)
  * Improved CI reliability by not building the benchmarks with Clang for x86. [#5704](https://github.com/microsoft/STL/pull/5704)
    + This avoids a sporadic crash in lld-link.exe.
  * Updated the CI to print a histogram of test run times and a list of the slowest running tests. [#5878](https://github.com/microsoft/STL/pull/5878)
  * Updated the CI to use a limited number of compute-optimized [Fasv7](https://learn.microsoft.com/azure/virtual-machines/sizes/compute-optimized/fasv7-series) VMs. [#6106](https://github.com/microsoft/STL/pull/6106)
  * Updated dependencies. [#5717](https://github.com/microsoft/STL/pull/5717) [#5783](https://github.com/microsoft/STL/pull/5783) [#5879](https://github.com/microsoft/STL/pull/5879) [#5888](https://github.com/microsoft/STL/pull/5888) [#5955](https://github.com/microsoft/STL/pull/5955) [#6011](https://github.com/microsoft/STL/pull/6011) [#6058](https://github.com/microsoft/STL/pull/6058) [#6095](https://github.com/microsoft/STL/pull/6095) [#6157](https://github.com/microsoft/STL/pull/6157)
    + Updated MSVC Compiler to 19.51.36122 (now required).
    + Updated Clang to 20.1.8 (now required).
    + Updated CMake to 4.2.3 (now required).
    + Updated Python to 3.14.3 (now required).
    + Updated Boost.Math to 1.90.0.
    + Updated Google Benchmark to 1.9.5.
    + Updated CUDA to 13.2 (now required).
- Build system improvements:
  * Added compiler and linker options to the GitHub CMake build system, fixing divergence with the MSVC-internal MSBuild build system. [#5652](https://github.com/microsoft/STL/pull/5652)
  * The STL now clearly rejects attempts to build a preset or test a build whose architecture doesn't match the Developer Command Prompt (which is x86-native, but very slightly different from the x86 Native Tools Command Prompt where enforcement was previously validated). [#5731](https://github.com/microsoft/STL/pull/5731)
- Updated `_MSVC_STL_UPDATE`. [#5709](https://github.com/microsoft/STL/pull/5709) [#5752](https://github.com/microsoft/STL/pull/5752) [#5822](https://github.com/microsoft/STL/pull/5822) [#5930](https://github.com/microsoft/STL/pull/5930) [#5985](https://github.com/microsoft/STL/pull/5985) [#6063](https://github.com/microsoft/STL/pull/6063) [#6126](https://github.com/microsoft/STL/pull/6126) [#6193](https://github.com/microsoft/STL/pull/6193)

# MSVC Build Tools 14.50
This shipped in VS 2026 18.0.

- The STL no longer supports targeting Windows 7 / Server 2008 R2, Windows 8 / Server 2012, and Windows 8.1 / Server 2012 R2:
  * Improved the performance of `system_clock::now()` and `atomic::wait()` by directly calling APIs that were added in Windows 8. [#5432](https://github.com/microsoft/STL/pull/5432) [#5496](https://github.com/microsoft/STL/pull/5496)
  * Improved the performance of STL Hardening by using the MSVC [`__fastfail`](https://learn.microsoft.com/cpp/intrinsics/fastfail) intrinsic that was added in Windows 8, and the Clang [`__builtin_verbose_trap`](https://clang.llvm.org/docs/LanguageExtensions.html#builtin-verbose-trap) intrinsic. [#5433](https://github.com/microsoft/STL/pull/5433) [#5458](https://github.com/microsoft/STL/pull/5458)
  * Simplified the `<filesystem>` implementation by unconditionally calling APIs that were added in Windows 8. [#5434](https://github.com/microsoft/STL/pull/5434)
  * Windows 10 / Server 2016 are our minimum supported operating systems. [#5510](https://github.com/microsoft/STL/pull/5510)
- The STL no longer supports targeting 32-bit ARM. [#5594](https://github.com/microsoft/STL/pull/5594)
- Merged C++26 features:
  * [P0472R3](https://wg21.link/P0472R3) [#5382](https://github.com/microsoft/STL/pull/5382) Put `monostate` In `<utility>`
  * [P3223R2](https://wg21.link/P3223R2) [#5604](https://github.com/microsoft/STL/pull/5604) Making `istream::ignore()` Less Surprising
- Merged *partial* C++26 features:
  * [P3697R1](https://wg21.link/P3697R1) [#5650](https://github.com/microsoft/STL/pull/5650) Minor Additions To Standard Library Hardening
- Merged LWG issue resolutions:
  * [LWG-2503](https://cplusplus.github.io/LWG/issue2503) [#5535](https://github.com/microsoft/STL/pull/5535) `multiline` option should be added to `syntax_option_type`
    + For us, this is a `regex` behavioral change, so we added an escape hatch. By default, we define `_REGEX_LEGACY_MULTILINE_MODE` to `0`, which requests Standard behavior:
      - For ECMAScript, matching is non-multiline by default, but `regex_constants::multiline` can be requested.
      - For POSIX grammars, matching is non-multiline, and `regex_constants::multiline` is ignored; see [N5008](https://wg21.link/N5008) \[tab:re.synopt\].
    + Defining `_REGEX_LEGACY_MULTILINE_MODE` to `1` requests legacy behavior:
      - For all grammars, matching is multiline, and `regex_constants::multiline` is redundant.
  * [LWG-4186](https://cplusplus.github.io/LWG/issue4186) [#5444](https://github.com/microsoft/STL/pull/5444) `regex_traits::transform_primary` mistakenly detects `typeid` of a function
  * [LWG-4222](https://cplusplus.github.io/LWG/issue4222) [#5602](https://github.com/microsoft/STL/pull/5602) `expected` constructor from a single value missing a constraint
  * [LWG-4242](https://cplusplus.github.io/LWG/issue4242) [#5603](https://github.com/microsoft/STL/pull/5603) `ranges::distance` does not work with volatile iterators
- Merged *proposed* resolutions for LWG issues (not yet accepted for the C++ Working Draft, but we've chosen to implement this speculatively):
  * [LWG-4270](https://cplusplus.github.io/LWG/issue4270) [#5572](https://github.com/microsoft/STL/pull/5572) Diagnose misuse of `std::projected::operator*`
  * [LWG-4273](https://cplusplus.github.io/LWG/issue4273) [#5578](https://github.com/microsoft/STL/pull/5578) Standard execution policy types should be conventional tag class types
  * [LWG-4303](https://cplusplus.github.io/LWG/issue4303) [#5603](https://github.com/microsoft/STL/pull/5603) `std::decay_t` in the specification of `ranges::distance` is problematic
- Fixed bugs:
  * Fixed `regex`'s behavior:
    + For the `basic` and `grep` grammars to properly handle `^` caret characters. [#5165](https://github.com/microsoft/STL/pull/5165)
    + For the `basic` and `grep` grammars to properly handle `$` dollar characters. [#5362](https://github.com/microsoft/STL/pull/5362)
    + For the `basic` and `grep` grammars to make backreferences to unmatched capture groups fail to match anything, instead of matching the empty string `""`. [#5376](https://github.com/microsoft/STL/pull/5376)
    + For the `basic` and `grep` grammars to properly handle backslashes inside square-bracket character classes. [#5523](https://github.com/microsoft/STL/pull/5523)
    + For POSIX grammars to allow a `]` right square bracket at the beginning of a character range. [#5364](https://github.com/microsoft/STL/pull/5364)
    + For POSIX grammars to avoid resetting matched capture groups. [#5377](https://github.com/microsoft/STL/pull/5377)
    + For the `ECMAScript` grammar's `(?!pattern)` negative lookahead assertions to make capture groups within them always match nothing after the assertions succeed. [#5366](https://github.com/microsoft/STL/pull/5366)
    + For the `ECMAScript` grammar's `\b` word boundary assertion to not match the empty string `""` (and inversely for the `\B` negative word boundary assertion). [#5375](https://github.com/microsoft/STL/pull/5375)
    + For the `ECMAScript` grammar's `\c` escapes to require the following ControlLetter to be an ASCII alphabetic character. [#5524](https://github.com/microsoft/STL/pull/5524)
      - That is, only `\ca` through `\cz` and `\cA` through `\cZ` are allowed.
    + For the `ECMAScript` grammar to reset all capture groups to "unmatched" at the start of each repetition of a loop. [#5456](https://github.com/microsoft/STL/pull/5456)
    + For the `ECMAScript` grammar to reject bogus groups by throwing a `regex_error` with the code `regex_constants::error_badrepeat`, removing the non-Standard code `regex_constants::error_syntax` that was previously used. [#5542](https://github.com/microsoft/STL/pull/5542)
      - That is, only non-capture groups `(?:meow)` and positive/negative lookahead assertions `(?=meow)`/`(?!meow)` are allowed; other characters following `(?` are bogus. Notably, the C++ Standard doesn't support the lookbehind assertions `(?<=meow)`/`(?<!meow)` that were added in later versions of ECMAScript.
    + For the `ECMAScript`, `basic`, `grep`, and `awk` grammars to properly handle escape sequences. [#5380](https://github.com/microsoft/STL/pull/5380)
      - POSIX grammars now accept `\]` as an identity escape for a right square bracket. [#5399](https://github.com/microsoft/STL/pull/5399)
    + For capture groups to follow ECMAScript's depth-first and POSIX's leftmost-longest matching rules. [#5218](https://github.com/microsoft/STL/pull/5218)
      - Removed unnecessary code for POSIX's leftmost-longest rule, reducing stack space consumption. [#5405](https://github.com/microsoft/STL/pull/5405)
    + For empty matches to follow ECMAScript's and POSIX's slightly different rules. [#5494](https://github.com/microsoft/STL/pull/5494)
    + For negated character class escapes (`\D` for non-digits, `\S` for non-whitespace, `\W` for non-words) inside square-bracket character classes when matching against Unicode characters. [#5403](https://github.com/microsoft/STL/pull/5403) [#5487](https://github.com/microsoft/STL/pull/5487)
      - This completes a series of fixes started by [#5160](https://github.com/microsoft/STL/pull/5160) and [#5214](https://github.com/microsoft/STL/pull/5214) in VS 2022 17.14.
    + For combinations of character class escapes inside square-bracket character classes (like `[\w\s]` for words and whitespace) when matching against Unicode characters. [#5438](https://github.com/microsoft/STL/pull/5438)
    + For character ranges with `regex_constants::collate` to follow the locale's collation order. [#5238](https://github.com/microsoft/STL/pull/5238)
    + For collating symbols and equivalence classes. [#5392](https://github.com/microsoft/STL/pull/5392) [#5444](https://github.com/microsoft/STL/pull/5444)
    + For small character ranges containing U+00FF and U+0100. [#5437](https://github.com/microsoft/STL/pull/5437)
    + For `regex_constants::icase` and `regex_constants::collate` to translate each character exactly once before any comparisons. [#5553](https://github.com/microsoft/STL/pull/5553)
    + For extremely unusual user-defined character types. [#5592](https://github.com/microsoft/STL/pull/5592) [#5675](https://github.com/microsoft/STL/pull/5675)
    + To avoid requiring non-Standard typedefs in custom regex traits classes. [#5671](https://github.com/microsoft/STL/pull/5671)
  * Fixed `collate<wchar_t>` to follow the locale's collation order when compiling with [`/Zc:wchar_t-`](https://learn.microsoft.com/cpp/build/reference/zc-wchar-t-wchar-t-is-native-type) (making `wchar_t` a non-Standard typedef for `unsigned short`) and linking to the STL dynamically (with `/MD` or `/MDd`). [#5361](https://github.com/microsoft/STL/pull/5361)
  * Fixed how `collate::do_transform()` handles wrongly encoded input. [#5431](https://github.com/microsoft/STL/pull/5431)
  * Fixed `collate::do_hash()` to return equal hashes for strings that collate as equivalent. [#5469](https://github.com/microsoft/STL/pull/5469)
  * Fixed `ranges::enable_view` to correctly report `false` for `ranges::view_interface` itself. [#5369](https://github.com/microsoft/STL/pull/5369) [#5407](https://github.com/microsoft/STL/pull/5407)
  * Fixed `<filesystem>` status functions to avoid failing for invalid paths when the current directory is a network path. [#5381](https://github.com/microsoft/STL/pull/5381)
  * Fixed compiler errors in `repeat_view`'s piecewise constructor for certain scenarios. [#5388](https://github.com/microsoft/STL/pull/5388)
  * Fixed compiler errors in `constexpr` `copy()` for `vector<bool>`. [#5347](https://github.com/microsoft/STL/pull/5347)
    + This fixed a regression that was introduced by [#3353](https://github.com/microsoft/STL/pull/3353) in VS 2022 17.9.
  * Fixed the `barrier` constructor's exception specification to be conditionally "strengthened", instead of unconditionally. [#5398](https://github.com/microsoft/STL/pull/5398)
  * Fixed heap-use-after-free bugs in our undocumented/quasi-supported `_HAS_EXCEPTIONS=0` mode when constructing `system_error`, `chrono::ambiguous_local_time`, and `chrono::nonexistent_local_time`. [#5406](https://github.com/microsoft/STL/pull/5406)
  * Fixed compiler errors when passing `volatile` ranges to `basic_string`'s `from_range` constructor and `append_range()`, `assign_range()`, `insert_range()`, and `replace_with_range()` member functions. [#5409](https://github.com/microsoft/STL/pull/5409)
  * Fixed `nth_element()` and `ranges::nth_element` to have worst-case linear complexity, instead of quadratic. [#5100](https://github.com/microsoft/STL/pull/5100)
  * Fixed compiler errors when passing iterators with unusual integer-class difference types to vectorized algorithms. [#5471](https://github.com/microsoft/STL/pull/5471)
  * Fixed `destroy()`, `destroy_at()`, `destroy_n()`, `ranges::destroy`, `ranges::destroy_at`, and `ranges::destroy_n` to destroy objects during constant evaluation even when they're trivially destructible. [#5449](https://github.com/microsoft/STL/pull/5449)
  * Fixed `num_get::do_get()` for `bool` to properly handle bad digit groupings. [#5476](https://github.com/microsoft/STL/pull/5476)
  * Fixed `thread::hardware_concurrency()` to correctly report the total number of logical processors when more than 64 are available, for both single-socket and multi-socket machines. [#5459](https://github.com/microsoft/STL/pull/5459)
  * Fixed `<mdspan>`'s `layout_stride::mapping<E>::is_exhaustive()` to correctly handle unusual extents. [#5477](https://github.com/microsoft/STL/pull/5477)
  * Fixed `reverse_copy()` and `ranges::reverse_copy` being improperly vectorized for `pair<T&, U&>` on x86 (where such `pair`s are 8 bytes). [#5528](https://github.com/microsoft/STL/pull/5528)
    + This fixed a regression that was introduced by [#804](https://github.com/microsoft/STL/pull/804) in VS 2019 16.8.
  * Fixed `chrono::zoned_time` to provide a fallback time zone abbreviation (of the form `"-05"` or `"+0530"`) when the system's code page can't represent the localized abbreviation that would normally be returned. [#5558](https://github.com/microsoft/STL/pull/5558)
  * Fixed `counting_semaphore::try_acquire_for()` to consistently use `steady_clock`. [#5575](https://github.com/microsoft/STL/pull/5575)
  * Silenced a static analysis warning C6510 emitted by the extremely unusual scenario of `basic_string<char_like_struct>`. [#5563](https://github.com/microsoft/STL/pull/5563)
  * Fixed compiler errors involving incomplete types in `<chrono>`. [#5629](https://github.com/microsoft/STL/pull/5629)
  * Fixed occurrences of Clang 21's new `-Wcharacter-conversion` warning in `<locale>` by avoiding implicit conversions between `charN_t` types. [#5653](https://github.com/microsoft/STL/pull/5653)
  * Fixed integer overflow in `stable_sort()` and `ranges::stable_sort` when sorting huge inputs on x86. [#5677](https://github.com/microsoft/STL/pull/5677)
    + This affected 32-bit architectures with over a billion 1-byte elements. 64-bit architectures were immune.
    + This fix was backported to VS 2022 17.14.20.
  * Fixed `filesystem::temp_directory_path(error_code&)` to return an empty `filesystem::path` when an error is encountered. [#5570](https://github.com/microsoft/STL/pull/5570)
- Improved performance:
  * Improved performance for `regex` matching:
    + When a `regex` starts with a `?` question mark quantifier or several alternatives, by avoiding quadratic complexity. [#5457](https://github.com/microsoft/STL/pull/5457)
    + When a `regex` starts with a `+` plus quantifier (or `{min,}` or `{min,max}` quantifiers requiring at least 1 repetition). [#5509](https://github.com/microsoft/STL/pull/5509)
    + When a `regex` contains no capture groups, by avoiding unnecessary allocations. [#5518](https://github.com/microsoft/STL/pull/5518)
    + For all `regex` patterns, by not generating unnecessary "if" nodes with a single branch. [#5539](https://github.com/microsoft/STL/pull/5539)
    + When a `regex` starts with positive/negative word boundary assertions `\b`/`\B` and lookahead assertions `(?=meow)`/`(?!meow)`. [#5576](https://github.com/microsoft/STL/pull/5576)
    + By calling `std::search()` internally. [#5586](https://github.com/microsoft/STL/pull/5586)
    + By avoiding unnecessary work in `regex_constants::collate` mode. [#5672](https://github.com/microsoft/STL/pull/5672)
  * Started using `[[msvc::no_unique_address]]` as a space optimization in several C++23 components. [#4960](https://github.com/microsoft/STL/pull/4960)
  * Added x64/x86 vectorized implementations of:
    + `basic_string::find_first_not_of()` and `basic_string::find_last_not_of()` for one character. [#5102](https://github.com/microsoft/STL/pull/5102)
    + `basic_string::find_first_not_of()` and `basic_string::find_last_not_of()` for multiple characters. [#5206](https://github.com/microsoft/STL/pull/5206)
    + `adjacent_find()` and `ranges::adjacent_find`. [#5331](https://github.com/microsoft/STL/pull/5331)
    + `unique()` and `ranges::unique`. [#5092](https://github.com/microsoft/STL/pull/5092) [#5363](https://github.com/microsoft/STL/pull/5363)
    + `search_n()` and `ranges::search_n` for small values of n. [#5352](https://github.com/microsoft/STL/pull/5352)
    + `remove_copy()`, `ranges::remove_copy`, `unique_copy()`, and `ranges::unique_copy`. [#5355](https://github.com/microsoft/STL/pull/5355)
    + `is_sorted_until()` and `ranges::is_sorted_until`. [#5420](https://github.com/microsoft/STL/pull/5420) [#5540](https://github.com/microsoft/STL/pull/5540)
    + `search()`, `ranges::search`, `default_searcher`, `find_end()`, and `ranges::find_end`, for 4-byte and 8-byte elements. [#5484](https://github.com/microsoft/STL/pull/5484) [#5519](https://github.com/microsoft/STL/pull/5519)
      - They were vectorized for 1-byte and 2-byte elements in VS 2022 17.13.
    + `rotate()` and `ranges::rotate`. [#5502](https://github.com/microsoft/STL/pull/5502) [#5525](https://github.com/microsoft/STL/pull/5525)
  * Improved the x64/x86 vectorized implementations of:
    + `reverse_copy()` and `ranges::reverse_copy`. [#5493](https://github.com/microsoft/STL/pull/5493)
  * Improved the performance of `ranges::find` for 2-byte elements on ARM64, matching `find()`'s behavior. [#5628](https://github.com/microsoft/STL/pull/5628)
  * Used Clang's builtin `__is_trivially_equality_comparable` to improve the performance of `equal()`, `ranges::equal`, and many vectorized algorithms for more types. [#5527](https://github.com/microsoft/STL/pull/5527)
  * Optimized `search_n()` and `ranges::search_n` for n=1 to internally call `find()` and `ranges::find`. [#5346](https://github.com/microsoft/STL/pull/5346)
  * Improved codegen for `has_single_bit()`, especially when `popcount()` intrinsics are unconditionally available. [#5367](https://github.com/microsoft/STL/pull/5367) [#5534](https://github.com/microsoft/STL/pull/5534)
    + For example, x86/x64 with [`/arch:AVX`](https://learn.microsoft.com/cpp/build/reference/arch-x64) and ARM64 can unconditionally use `popcount()` intrinsics.
  * Optimized `poisson_distribution`'s constructor by avoiding unnecessary work. [#5411](https://github.com/microsoft/STL/pull/5411)
  * Implemented an exponential speedup (yes, literally) for `minstd_rand` and `minstd_rand0`'s `discard()` member function. [#5412](https://github.com/microsoft/STL/pull/5412)
  * Improved `linear_congruential_engine` performance by using our modern internal implementation of 128-bit integers. [#5436](https://github.com/microsoft/STL/pull/5436) [#5473](https://github.com/microsoft/STL/pull/5473)
  * Significantly improved performance for `chrono::tzdb::locate_zone()` by using binary searches for time zone names. [#5548](https://github.com/microsoft/STL/pull/5548)
  * Improved `std::includes()` to have the same performance as `ranges::includes`. [#5543](https://github.com/microsoft/STL/pull/5543) [#5595](https://github.com/microsoft/STL/pull/5595)
  * Improved the performance of `count()` for `vector<bool>`. [#5640](https://github.com/microsoft/STL/pull/5640)
- Enhanced behavior:
  * Used a new Clang compiler intrinsic to implement `is_scoped_enum`. [#5358](https://github.com/microsoft/STL/pull/5358)
  * Added debug checks for overlapping ranges in `replace_copy()`, `replace_copy_if()`, `reverse_copy()`, `rotate_copy()`, and their `ranges` counterparts. [#5495](https://github.com/microsoft/STL/pull/5495)
  * Improved `<mdspan>`'s debug checks in `layout_stride::mapping<E>`'s constructor. [#5505](https://github.com/microsoft/STL/pull/5505)
  * Avoided compiler warnings in `vector<bool>::max_size()` with the compiler's upcoming implementation of Defect Report [P2280R4](https://wg21.link/P2280R4). [#5550](https://github.com/microsoft/STL/pull/5550) [#5566](https://github.com/microsoft/STL/pull/5566)
  * Updated several checks for precondition violations and impossible situations to use the STL's usual error reporting mechanism. [#5560](https://github.com/microsoft/STL/pull/5560)
  * Improved `regex` parsing to detect excessive recursion (caused by extreme numbers of non-capturing groups or lookahead assertions) and throw a `regex_error` with the code `regex_constants::error_stack`. [#5588](https://github.com/microsoft/STL/pull/5588)
  * Changed `<regex>` matching to use heap allocations for saved match state, slightly reducing stack pressure. [#5682](https://github.com/microsoft/STL/pull/5682)
  * Silenced CodeQL warnings. [#5625](https://github.com/microsoft/STL/pull/5625)
  * Silenced a new compiler warning C5291 throughout the STL. [#5645](https://github.com/microsoft/STL/pull/5645)
- Improved debugger visualization:
  * Fixed an off-by-one mistake in the displayed year for `system_clock::time_point`. [#5389](https://github.com/microsoft/STL/pull/5389)
  * Updated the visualizer for `system_clock::time_point` to recognize the synonymous but slightly different type name emitted by Clang. [#5390](https://github.com/microsoft/STL/pull/5390)
- Improved test coverage:
  * Updated our LLVM submodule, including new tests. [#5349](https://github.com/microsoft/STL/pull/5349) [#5467](https://github.com/microsoft/STL/pull/5467) [#5688](https://github.com/microsoft/STL/pull/5688)
  * Changed the benchmark build from `/O2 /Ob1` to [`/O2 /Ob2`](https://learn.microsoft.com/cpp/build/reference/ob-inline-function-expansion), producing more realistic and useful results. [#5370](https://github.com/microsoft/STL/pull/5370)
  * Added benchmarks for:
    + `fill()` and `fill_n()`. [#5400](https://github.com/microsoft/STL/pull/5400)
    + `reverse()` and `reverse_copy()`. [#5493](https://github.com/microsoft/STL/pull/5493)
    + The `count()` optimization for `vector<bool>`. [#5684](https://github.com/microsoft/STL/pull/5684)
  * Improved the consistency of how `normal_distribution` is used in benchmarks and tests. [#5404](https://github.com/microsoft/STL/pull/5404)
  * Increased the consistency of several benchmarks by adding allocators to control alignment. [#5443](https://github.com/microsoft/STL/pull/5443)
  * Updated the benchmarks to support being built with Clang. [#5533](https://github.com/microsoft/STL/pull/5533)
  * Updated an `iter_rvalue_reference_t` test in response to a compiler change. [#5378](https://github.com/microsoft/STL/pull/5378)
  * Fixed sporadic test failures by avoiding excessive compiler memory consumption. [#5383](https://github.com/microsoft/STL/pull/5383)
  * Improved the runtime performance of the major test for vectorized algorithms. [#5425](https://github.com/microsoft/STL/pull/5425)
  * Added more test coverage for `search_n()` and `ranges::search_n`. [#5439](https://github.com/microsoft/STL/pull/5439) [#5440](https://github.com/microsoft/STL/pull/5440)
  * Updated the test harness to properly detect the locale name `"Czech_Czechia.1250"`. [#5480](https://github.com/microsoft/STL/pull/5480)
  * Updated `source_location` test coverage to handle upcoming changes in the EDG front-end used for IntelliSense. [#5551](https://github.com/microsoft/STL/pull/5551)
  * Categorized the remaining `<regex>` test failures in the libcxx suite. [#5587](https://github.com/microsoft/STL/pull/5587)
  * Avoided/suppressed compiler warnings in tests. [#5654](https://github.com/microsoft/STL/pull/5654) [#5655](https://github.com/microsoft/STL/pull/5655) [#5656](https://github.com/microsoft/STL/pull/5656) [#5657](https://github.com/microsoft/STL/pull/5657) [#5676](https://github.com/microsoft/STL/pull/5676)
  * Worked around assertions in the `lerp()` test on ARM64. [#5687](https://github.com/microsoft/STL/pull/5687)
- Improved documentation:
  * Clarified our machine-searchable SPDX-License-Identifier comments to properly describe how we used [Ryu](https://github.com/ulfjack/ryu) to implement `<charconv>`. [#5401](https://github.com/microsoft/STL/pull/5401)
  * Fixed confusing comments around the control macro for vectorizing algorithms with floating-point types. [#5417](https://github.com/microsoft/STL/pull/5417)
- Code cleanups:
  * Simplified the control flow in `ranges::search_n`. [#5343](https://github.com/microsoft/STL/pull/5343)
  * Simplified the implementation of `regex` quantifiers. [#5253](https://github.com/microsoft/STL/pull/5253)
  * Removed comments that were citing proposed resolutions for LWG issues, now that those issues have been officially resolved by the November 2024 and June 2025 meetings. [#5360](https://github.com/microsoft/STL/pull/5360) [#5584](https://github.com/microsoft/STL/pull/5584)
  * Removed compiler bug workarounds. [#5410](https://github.com/microsoft/STL/pull/5410) [#5580](https://github.com/microsoft/STL/pull/5580) [#5634](https://github.com/microsoft/STL/pull/5634) [#5661](https://github.com/microsoft/STL/pull/5661) [#5674](https://github.com/microsoft/STL/pull/5674)
  * Significantly cleaned up the implementation of x64/x86 vectorized algorithms. [#5429](https://github.com/microsoft/STL/pull/5429) [#5450](https://github.com/microsoft/STL/pull/5450) [#5485](https://github.com/microsoft/STL/pull/5485) [#5532](https://github.com/microsoft/STL/pull/5532)
  * Removed an unnecessarily verbose internal macro. [#5475](https://github.com/microsoft/STL/pull/5475)
  * Removed unnecessary code for constant evaluation in `char_traits::assign()`. [#5488](https://github.com/microsoft/STL/pull/5488)
  * Various cleanups (described in detail in the PRs, not repeated here). [#5498](https://github.com/microsoft/STL/pull/5498) [#5500](https://github.com/microsoft/STL/pull/5500) [#5541](https://github.com/microsoft/STL/pull/5541) [#5565](https://github.com/microsoft/STL/pull/5565) [#5636](https://github.com/microsoft/STL/pull/5636)
  * Restructured code to `if constexpr (condition) { ... } else { ... }`, improving clarity and avoiding unreachable code. [#5643](https://github.com/microsoft/STL/pull/5643)
  * Simplified how `<chrono>` initializes a `tm` struct. [#5662](https://github.com/microsoft/STL/pull/5662)
- Infrastructure improvements:
  * Added ARM64EC stages to Azure Pipelines. [#5492](https://github.com/microsoft/STL/pull/5492) [#5517](https://github.com/microsoft/STL/pull/5517) [#5521](https://github.com/microsoft/STL/pull/5521)
    + Including an Early Build, benchmarks, and tests.
  * Improved code format validation to report line numbers in error messages. [#5559](https://github.com/microsoft/STL/pull/5559)
  * Updated dependencies. [#5370](https://github.com/microsoft/STL/pull/5370) [#5410](https://github.com/microsoft/STL/pull/5410) [#5478](https://github.com/microsoft/STL/pull/5478) [#5512](https://github.com/microsoft/STL/pull/5512) [#5530](https://github.com/microsoft/STL/pull/5530) [#5580](https://github.com/microsoft/STL/pull/5580) [#5641](https://github.com/microsoft/STL/pull/5641) [#5659](https://github.com/microsoft/STL/pull/5659) [#5674](https://github.com/microsoft/STL/pull/5674)
    + Updated build compiler to VS 2022 17.14.12 Preview 1.
    + Updated CMake to 3.31 (now required).
    + Updated Google Benchmark to 1.9.4.
    + Updated Python to 3.13.6.
    + Updated to Windows 11 SDK 26100. This is now required for building and testing the STL, but not for using it.
- Updated `_MSVC_STL_UPDATE` and `_MSVC_STL_VERSION`. [#5385](https://github.com/microsoft/STL/pull/5385) [#5464](https://github.com/microsoft/STL/pull/5464) [#5568](https://github.com/microsoft/STL/pull/5568) [#5633](https://github.com/microsoft/STL/pull/5633) [#5664](https://github.com/microsoft/STL/pull/5664)

<!-- Avoid breaking links. -->
<a name="vs-2022-1714"></a>
<a name="vs-2022-1713"></a>
<a name="vs-2022-1712"></a>
<a name="vs-2022-1711"></a>
<a name="vs-2022-1710"></a>
<a name="vs-2022-179"></a>
<a name="vs-2022-178"></a>
<a name="vs-2022-177"></a>
<a name="vs-2022-176"></a>
<a name="vs-2022-175"></a>
<a name="vs-2022-174"></a>
<a name="vs-2022-173"></a>
<a name="vs-2022-172"></a>
<a name="vs-2022-171"></a>
<a name="vs-2022-170"></a>
<a name="vs-2019-1611"></a>
<a name="vs-2019-1610"></a>
<a name="vs-2019-169"></a>
<a name="vs-2019-168"></a>
<a name="vs-2019-167"></a>
<a name="vs-2019-166"></a>
<a name="vs-2019-165"></a>

# Older Versions
- [VS 2022 Changelog][]
- [VS 2019 Changelog][]

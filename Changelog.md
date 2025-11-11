# Table of Contents
- [MSVC Build Tools 14.51 Insiders](#msvc-build-tools-1451-insiders) - see the [VS 2026 Insiders Release Notes][]
- [MSVC Build Tools 14.50](#msvc-build-tools-1450) - latest production version, see the [VS 2026 Release Notes][]
- [VS 2022 17.14](#vs-2022-1714) - see the [VS 2022 Release Notes][]
- [VS 2022 17.13](#vs-2022-1713)
- [VS 2022 17.12](#vs-2022-1712)
- [VS 2022 Changelog][]
- [VS 2019 Changelog][]

C++23 features generally require the [`/std:c++23preview` or `/std:c++latest`][std_options] compiler options.

[VS 2026 Insiders Release Notes]: https://learn.microsoft.com/en-us/visualstudio/releases/2026/release-notes-insiders
[VS 2026 Release Notes]: https://learn.microsoft.com/en-us/visualstudio/releases/2026/release-notes
[VS 2022 Release Notes]: https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-notes
[VS 2022 Changelog]: https://github.com/microsoft/STL/wiki/VS-2022-Changelog
[VS 2019 Changelog]: https://github.com/microsoft/STL/wiki/VS-2019-Changelog
[std_options]: https://learn.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version?view=msvc-170

# MSVC Build Tools 14.51
<!-- When we create a GitHub release: COMMIT -->
<!-- This shipped in VS 2026 18.x. -->

## MSVC Build Tools 14.51 Insiders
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
- Merged C++26 features:
  * [P3349R1](https://wg21.link/P3349R1) [#5683](https://github.com/microsoft/STL/pull/5683) Converting Contiguous Iterators To Pointers
  * [P3503R3](https://wg21.link/P3503R3) [#5630](https://github.com/microsoft/STL/pull/5630) Make Type-Erased Allocator Use In `promise` And `packaged_task` Consistent
- Merged C++23 features:
  * [P2255R2](https://wg21.link/P2255R2) [#5537](https://github.com/microsoft/STL/pull/5537) Type Traits To Detect References Binding To Temporaries
    + Initially supported for Clang only.
  * [P2674R1](https://wg21.link/P2674R1) [#5445](https://github.com/microsoft/STL/pull/5445) `is_implicit_lifetime`
    + Initially supported for Clang only.
- Merged *partial* C++20 features:
  * [P0466R5](https://wg21.link/P0466R5) Layout-Compatibility And Pointer-Interconvertibility Traits
    + This feature was fully implemented for MSVC by [#1575](https://github.com/microsoft/STL/pull/1575) in VS 2019 16.10.
    + `is_layout_compatible` and `is_pointer_interconvertible_base_of` are now implemented for Clang, as the necessary compiler builtins recently became available. [#5621](https://github.com/microsoft/STL/pull/5621)
    + `is_pointer_interconvertible_with_class()` and `is_corresponding_member()` remain to be implemented for Clang, as the necessary compiler builtins are not yet available.
- Fixed bugs:
  * Fixed `<regex>` to perform matching non-recursively, avoiding stack overflows. [#5703](https://github.com/microsoft/STL/pull/5703) [#5714](https://github.com/microsoft/STL/pull/5714) [#5734](https://github.com/microsoft/STL/pull/5734) [#5745](https://github.com/microsoft/STL/pull/5745) [#5762](https://github.com/microsoft/STL/pull/5762) [#5774](https://github.com/microsoft/STL/pull/5774) [#5790](https://github.com/microsoft/STL/pull/5790) [#5798](https://github.com/microsoft/STL/pull/5798) [#5818](https://github.com/microsoft/STL/pull/5818) [#5828](https://github.com/microsoft/STL/pull/5828)
  * Fixed `<regex>` bugs when parsing repetitions in extremely unusual cases. [#5716](https://github.com/microsoft/STL/pull/5716)
  * Fixed `<regex>` to avoid throwing a `regex_error` when a repeated pattern contains a lookahead assertion. [#5793](https://github.com/microsoft/STL/pull/5793)
    + This fixed a regression that was introduced by [#5456](https://github.com/microsoft/STL/pull/5456) in the MSVC Build Tools 14.50.
  * Fixed `<regex>` to perform matching correctly when a loop has a bounded number of repetitions and a context-dependent empty alternative. [#5820](https://github.com/microsoft/STL/pull/5820)
  * Fixed `basic_string::resize_and_overwrite()` to require the given operation to return an integer-like type. [#5695](https://github.com/microsoft/STL/pull/5695)
  * Added a compiler bug workaround for Clang x86, fixing 64-bit `atomic` behavior. [#5708](https://github.com/microsoft/STL/pull/5708)
  * Fixed the `vector<bool>` optimization for `copy()` to avoid a forbidden negative shift in a specific scenario. [#5726](https://github.com/microsoft/STL/pull/5726)
  * Fixed `independent_bits_engine` to avoid forbidden full shifts in specific scenarios. [#5740](https://github.com/microsoft/STL/pull/5740)
  * Fixed compiler errors in `vector` when programs are taking advantage of our non-Standard legacy support for mismatched allocator types (i.e. `vector<T, MyAlloc<U>>`, which is forbidden by the Standard). [#5729](https://github.com/microsoft/STL/pull/5729)
    + This fixed a regression that was introduced by [#4977](https://github.com/microsoft/STL/pull/4977) in VS 2022 17.13.
  * Fixed compiler warnings and errors in `basic_string` for allocators with unusual `size_type`s. [#5562](https://github.com/microsoft/STL/pull/5562) [#5775](https://github.com/microsoft/STL/pull/5775)
  * Fixed a crash in the vectorized implementations of `wstring::find_first_of()` and `wstring::find_last_of()` that was specific to searching for certain combinations of characters inside and outside the \[0, 255\] range. [#5758](https://github.com/microsoft/STL/pull/5758)
    + This fixed a regression that was introduced by [#5029](https://github.com/microsoft/STL/pull/5029) in VS 2022 17.14.
    + This fix was backported to VS 2022 17.14.20 and the MSVC Build Tools 14.50.
  * Fixed `std::pow(dbl, 2)` to return `dbl * dbl` as a special case, working around an accuracy issue in UCRT `::pow()` that affects ~0.04% of `double` values. [#5771](https://github.com/microsoft/STL/pull/5771)
    + This fixed a regression that was introduced by [#903](https://github.com/microsoft/STL/pull/903) in VS 2019 16.8.
    + For example, the square of 0.96211481342217475276612503876094706356525421142578125 (hexfloat `0x1.ec9a50154a6f9p-1`) is mathematically 0.9256649142063861358000347706773514725967013405547974870554600612150564220570458928705193102359771728515625, which cannot be exactly represented as a 64-bit `double`. UCRT `::pow(x, 2.0)` returns 0.92566491420638608023097049226635135710239410400390625 (hexfloat `0x1.d9f0c06b2463dp-1`), but `x * x` returns 0.9256649142063861912532729547820053994655609130859375 (hexfloat `0x1.d9f0c06b2463ep-1`). The `double` value of `x * x` is slightly closer to the mathematically exact square, therefore it is correctly rounded and should be returned.
  * Fixed `ranges::to`, allowing it to create unions. [#5794](https://github.com/microsoft/STL/pull/5794)
  * Fixed `stable_sort()`, `stable_partition()`, and `inplace_merge()` to handle over-aligned elements by default. [#5807](https://github.com/microsoft/STL/pull/5807)
- Improved performance:
  * Improved `<ranges>` performance by adding an optimized implementation of divide-ceiling for 128-bit integers. [#5637](https://github.com/microsoft/STL/pull/5637)
  * Updated `<complex>` to use Fused Multiply-Add (FMA) intrinsics for Clang. [#5721](https://github.com/microsoft/STL/pull/5721)
  * Optimized `sample()`, `shuffle()`, `ranges::sample`, and `ranges::shuffle` by using Daniel Lemire's algorithm [Fast Random Integer Generation in an Interval](https://arxiv.org/abs/1805.10941).
    + This was originally implemented for `uniform_int_distribution` by [#3012](https://github.com/microsoft/STL/pull/3012) in VS 2022 17.5.
  * Added x64/x86 vectorized implementations of:
    + `includes()` and `ranges::includes`. [#5590](https://github.com/microsoft/STL/pull/5590)
  * Added ARM64 vectorized implementations of:
    + `swap_ranges()` and `ranges::swap_ranges`. [#5819](https://github.com/microsoft/STL/pull/5819)
  * Improved the x64/x86 vectorized implementations of:
    + `search_n()` and `ranges::search_n`. [#5544](https://github.com/microsoft/STL/pull/5544)
    + `mismatch()` and `ranges::mismatch`. [#5591](https://github.com/microsoft/STL/pull/5591)
    + `count()`, `find()`, `find_last()`, `remove()`, `remove_copy()`, `replace()`, and their `ranges` counterparts. [#5767](https://github.com/microsoft/STL/pull/5767)
  * Optimized `any::swap()` by avoiding unnecessary copies. [#5710](https://github.com/microsoft/STL/pull/5710)
  * Optimized `transform()` for `vector<bool>` with the unary function object `logical_not` and the binary function objects `logical_and`, `logical_or`, `equal_to`, and `not_equal_to`. [#5769](https://github.com/microsoft/STL/pull/5769)
- Enhanced behavior:
  * Deprecated the non-Standard `<experimental/coroutine>`, `<experimental/generator>`, and `<experimental/resumable>` headers. [#5804](https://github.com/microsoft/STL/pull/5804)
  * Implemented compiler warnings when the Standard forbids user-defined specializations of Standard Library templates. [#5536](https://github.com/microsoft/STL/pull/5536)
    + This uses the recently-implemented attributes `[[msvc::no_specializations("reason")]]` and `[[clang::no_specializations("reason")]]`.
  * Silenced spurious static analysis warnings in `vector<bool>::max_size()`. [#5707](https://github.com/microsoft/STL/pull/5707)
  * Silenced CodeQL warnings. [#5711](https://github.com/microsoft/STL/pull/5711)
  * Improved `<random>`'s engines and distributions to no longer derive from their non-Standard TR1 predecessors. [#5712](https://github.com/microsoft/STL/pull/5712)
  * Updated `tuple` to apply the resolution of [LWG-3677](https://wg21.link/lwg3677) "Is a *cv*-qualified `pair` specially handled in uses-allocator construction?". [#5669](https://github.com/microsoft/STL/pull/5669)
    + This was originally implemented for `pair` by [#3396](https://github.com/microsoft/STL/pull/3396) in VS 2022 17.7.
  * Updated `<format>` to handle Unicode 17. [#5571](https://github.com/microsoft/STL/pull/5571) [#5803](https://github.com/microsoft/STL/pull/5803)
- Improved test coverage:
  * Enabled ARM64EC test coverage for Clang. [#5717](https://github.com/microsoft/STL/pull/5717)
  * Removed `/analyze` from the libcxx test suite to reduce compiler memory consumption, as we have sufficient test coverage elsewhere. [#5724](https://github.com/microsoft/STL/pull/5724)
  * Fixed bogus tests for the most triumphant type trait functions `is_corresponding_member()` and `is_pointer_interconvertible_with_class()`. [#5730](https://github.com/microsoft/STL/pull/5730) [#5737](https://github.com/microsoft/STL/pull/5737)
  * Added test coverage for `constexpr` `vector<bool>`. [#5728](https://github.com/microsoft/STL/pull/5728)
  * Reactivated test coverage using Clang's Undefined Behavior Sanitizer (UBSan). [#5746](https://github.com/microsoft/STL/pull/5746)
  * Improved test coverage for `<filesystem>`. [#5749](https://github.com/microsoft/STL/pull/5749)
  * Added test coverage for `<filesystem>`'s long path support. [#5783](https://github.com/microsoft/STL/pull/5783) [#5799](https://github.com/microsoft/STL/pull/5799)
  * Added benchmarks for `<charconv>`'s floating-point `to_chars()`. [#5700](https://github.com/microsoft/STL/pull/5700)
- Code cleanups:
  * Reduced code duplication for:
    + `<bit>` machinery. [#5696](https://github.com/microsoft/STL/pull/5696)
    + `vector<bool>` benchmarks. [#5732](https://github.com/microsoft/STL/pull/5732) [#5742](https://github.com/microsoft/STL/pull/5742)
    + `move_only_function`. [#5810](https://github.com/microsoft/STL/pull/5810)
  * Removed compiler bug workarounds. [#5717](https://github.com/microsoft/STL/pull/5717) [#5783](https://github.com/microsoft/STL/pull/5783) [#5809](https://github.com/microsoft/STL/pull/5809)
  * Fixed a typo. [#5713](https://github.com/microsoft/STL/pull/5713)
  * Reworked internal macros to make it easier to add vectorized algorithms for ARM64. [#5801](https://github.com/microsoft/STL/pull/5801)
  * Cleaned up the separately compiled implementations of vectorized algorithms:
    + Added `template` and `typename` keywords as required by the Standard. [#5743](https://github.com/microsoft/STL/pull/5743)
    + Removed unused functions. [#5744](https://github.com/microsoft/STL/pull/5744)
    + Avoided unnecessary unaligned memory accesses in `bitset`'s constructors from strings. [#5759](https://github.com/microsoft/STL/pull/5759)
    + Avoided unnecessary unaligned memory accesses in `swap_ranges()`, `ranges::swap_ranges`, `rotate()`, and `ranges::rotate`. [#5760](https://github.com/microsoft/STL/pull/5760)
    + Removed a bogus assumption (which was fortunately harmless). [#5761](https://github.com/microsoft/STL/pull/5761)
  * Various cleanups (described in detail in the PRs, not repeated here). [#5753](https://github.com/microsoft/STL/pull/5753)
  * Simplified `<any>`'s implementation. [#5784](https://github.com/microsoft/STL/pull/5784)
  * Updated the STL's internal implementation to be compatible with .NET 8.0. [#5814](https://github.com/microsoft/STL/pull/5814)
  * Avoided internal usage of a deprecated type trait. [#5811](https://github.com/microsoft/STL/pull/5811)
- Infrastructure improvements:
  * Added ARM64 runtime test coverage. [#5815](https://github.com/microsoft/STL/pull/5815)
  * Improved CI reliability by not building the benchmarks with Clang for x86. [#5704](https://github.com/microsoft/STL/pull/5704)
    + This avoids a sporadic crash in lld-link.exe.
  * Updated dependencies. [#5717](https://github.com/microsoft/STL/pull/5717) [#5783](https://github.com/microsoft/STL/pull/5783)
    + Updated MSVC Compiler to 19.50.35702 (now required).
    + Updated Clang to 20.1.8 (now required).
    + Updated CMake to 4.1.1 (now required).
    + Updated Python to 3.14.0 (now required).
    + Updated Boost.Math to 1.89.0.
- Build system improvements:
  * Added compiler and linker options to the GitHub CMake build system, fixing divergence with the MSVC-internal MSBuild build system. [#5652](https://github.com/microsoft/STL/pull/5652)
  * The STL now clearly rejects attempts to build a preset or test a build whose architecture doesn't match the Developer Command Prompt (which is x86-native, but very slightly different from the x86 Native Tools Command Prompt where enforcement was previously validated). [#5731](https://github.com/microsoft/STL/pull/5731)
- Updated `_MSVC_STL_UPDATE`. [#5709](https://github.com/microsoft/STL/pull/5709) [#5752](https://github.com/microsoft/STL/pull/5752) [#5822](https://github.com/microsoft/STL/pull/5822)

# MSVC Build Tools 14.50
<!-- When we create a GitHub release: 37d575ede5ade50ad95b857f22ed7f1be4b1f2df -->
This shipped in VS 2026 18.0.

- The STL no longer supports targeting Windows 7 / Server 2008 R2, Windows 8 / Server 2012, and Windows 8.1 / Server 2012 R2:
  * Improved the performance of `system_clock::now()` and `atomic::wait()` by directly calling APIs that were added in Windows 8. [#5432](https://github.com/microsoft/STL/pull/5432) [#5496](https://github.com/microsoft/STL/pull/5496)
  * Improved the performance of STL Hardening by using the MSVC [`__fastfail`](https://learn.microsoft.com/en-us/cpp/intrinsics/fastfail?view=msvc-170) intrinsic that was added in Windows 8, and the Clang [`__builtin_verbose_trap`](https://clang.llvm.org/docs/LanguageExtensions.html#builtin-verbose-trap) intrinsic. [#5433](https://github.com/microsoft/STL/pull/5433) [#5458](https://github.com/microsoft/STL/pull/5458)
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
  * Fixed `collate<wchar_t>` to follow the locale's collation order when compiling with [`/Zc:wchar_t-`](https://learn.microsoft.com/en-us/cpp/build/reference/zc-wchar-t-wchar-t-is-native-type?view=msvc-170) (making `wchar_t` a non-Standard typedef for `unsigned short`) and linking to the STL dynamically (with `/MD` or `/MDd`). [#5361](https://github.com/microsoft/STL/pull/5361)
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
  * Fixed `reverse_copy()` and `ranges::reverse_copy` being improperly vectorized for `pair<T&, U&>` on 32-bit targets (where such `pair`s are 8 bytes). [#5528](https://github.com/microsoft/STL/pull/5528)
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
  * Added vectorized implementations of:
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
  * Improved the vectorized implementations of:
    + `reverse_copy()` and `ranges::reverse_copy`. [#5493](https://github.com/microsoft/STL/pull/5493)
    + `find()` and `ranges::find` for ARM64EC. [#5597](https://github.com/microsoft/STL/pull/5597)
  * Improved the performance of `ranges::find` for 2-byte elements on ARM64, matching `find()`'s behavior. [#5628](https://github.com/microsoft/STL/pull/5628)
  * Used Clang's builtin `__is_trivially_equality_comparable` to improve the performance of `equal()`, `ranges::equal`, and many vectorized algorithms for more types. [#5527](https://github.com/microsoft/STL/pull/5527)
  * Optimized `search_n()` and `ranges::search_n` for n=1 to internally call `find()` and `ranges::find`. [#5346](https://github.com/microsoft/STL/pull/5346)
  * Improved codegen for `has_single_bit()`, especially when `popcount()` intrinsics are unconditionally available. [#5367](https://github.com/microsoft/STL/pull/5367) [#5534](https://github.com/microsoft/STL/pull/5534)
    + For example, x86/x64 with [`/arch:AVX`](https://learn.microsoft.com/en-us/cpp/build/reference/arch-x64?view=msvc-170) and ARM64 can unconditionally use `popcount()` intrinsics.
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
  * Changed the benchmark build from `/O2 /Ob1` to [`/O2 /Ob2`](https://learn.microsoft.com/en-us/cpp/build/reference/ob-inline-function-expansion?view=msvc-170), producing more realistic and useful results. [#5370](https://github.com/microsoft/STL/pull/5370)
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
  * Significantly cleaned up the implementation of vectorized algorithms. [#5429](https://github.com/microsoft/STL/pull/5429) [#5450](https://github.com/microsoft/STL/pull/5450) [#5485](https://github.com/microsoft/STL/pull/5485) [#5532](https://github.com/microsoft/STL/pull/5532)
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

# VS 2022 17.14
- Merged C++26 features:
  * [P3323R1](https://wg21.link/P3323R1) [#5213](https://github.com/microsoft/STL/pull/5213) Forbid `atomic<cv T>`, Specify `atomic_ref<cv T>`
- Merged *partial* C++26 features:
  * [P3471R4](https://wg21.link/P3471R4) [#5274](https://github.com/microsoft/STL/pull/5274) Standard Library Hardening
    + Currently disabled by default.
    + This can be enabled (for any Standard mode) by defining `_MSVC_STL_HARDENING` to `1` project-wide.
    + As [C++26 Contracts](https://github.com/microsoft/STL/issues/5286) are not yet implemented, this defaults to calling [`__fastfail()`](https://learn.microsoft.com/en-us/cpp/intrinsics/fastfail?view=msvc-170) for hardened precondition violations.
- Related behavior enhancement:
  * Implemented "destructor tombstones" to mitigate use-after-free mistakes. [#5318](https://github.com/microsoft/STL/pull/5318)
    + Currently disabled by default.
    + This can be enabled by defining `_MSVC_STL_DESTRUCTOR_TOMBSTONES` to `1` project-wide.
- Merged LWG issue resolutions:
  * [LWG-3133](https://cplusplus.github.io/LWG/issue3133) [#5157](https://github.com/microsoft/STL/pull/5157) Modernizing numeric type requirements
  * [LWG-3886](https://cplusplus.github.io/LWG/issue3886) [#5232](https://github.com/microsoft/STL/pull/5232) Monad mo' problems (in `optional` and `expected`)
  * [LWG-3899](https://cplusplus.github.io/LWG/issue3899) [#5303](https://github.com/microsoft/STL/pull/5303) `co_yield`ing elements of an lvalue `generator` is unnecessarily inefficient
  * [LWG-3900](https://cplusplus.github.io/LWG/issue3900) [#5150](https://github.com/microsoft/STL/pull/5150) The `allocator_arg_t` overloads of `generator::promise_type::operator new` should not be constrained
  * [LWG-3918](https://cplusplus.github.io/LWG/issue3918) [#5135](https://github.com/microsoft/STL/pull/5135) [#5170](https://github.com/microsoft/STL/pull/5170) `std::uninitialized_move/_n` and guaranteed copy elision
  * [LWG-3956](https://cplusplus.github.io/LWG/issue3956) [#5334](https://github.com/microsoft/STL/pull/5334) `chrono::parse` uses `from_stream` as a customization point
  * [LWG-4014](https://cplusplus.github.io/LWG/issue4014) [#5132](https://github.com/microsoft/STL/pull/5132) [LWG-3809](https://cplusplus.github.io/LWG/issue3809) changes behavior of some existing `std::subtract_with_carry_engine` code
  * [LWG-4027](https://cplusplus.github.io/LWG/issue4027) [#5221](https://github.com/microsoft/STL/pull/5221) *`possibly-const-range`* should prefer returning `const R&`
  * [LWG-4084](https://cplusplus.github.io/LWG/issue4084) [#5151](https://github.com/microsoft/STL/pull/5151) `std::fixed` ignores `std::uppercase`
  * [LWG-4112](https://cplusplus.github.io/LWG/issue4112) [#5152](https://github.com/microsoft/STL/pull/5152) *`has-arrow`* should require `operator->()` to be `const`-qualified
  * [LWG-4119](https://cplusplus.github.io/LWG/issue4119) [#5220](https://github.com/microsoft/STL/pull/5220) `generator::promise_type::yield_value(ranges::elements_of<R, Alloc>)`'s nested `generator` may be ill-formed
  * [LWG-4124](https://cplusplus.github.io/LWG/issue4124) [#5155](https://github.com/microsoft/STL/pull/5155) Cannot format `zoned_time` with resolution coarser than seconds
  * [LWG-4135](https://cplusplus.github.io/LWG/issue4135) [#5131](https://github.com/microsoft/STL/pull/5131) The helper lambda of `std::erase` for `list` should specify return type as `bool`
  * [LWG-4140](https://cplusplus.github.io/LWG/issue4140) [#5129](https://github.com/microsoft/STL/pull/5129) Useless default constructors for bit reference types
  * [LWG-4144](https://cplusplus.github.io/LWG/issue4144) [#5201](https://github.com/microsoft/STL/pull/5201) Disallow `unique_ptr<T&, D>`
  * [LWG-4169](https://cplusplus.github.io/LWG/issue4169) [#5128](https://github.com/microsoft/STL/pull/5128) `std::atomic<T>`'s default constructor should be constrained
  * [LWG-4172](https://cplusplus.github.io/LWG/issue4172) [#5337](https://github.com/microsoft/STL/pull/5337) `unique_lock` self-move-assignment is broken
- Merged *proposed* resolutions for LWG issues (not yet accepted for the C++ Working Draft, but we've chosen to implement this speculatively):
  * [LWG-3424](https://cplusplus.github.io/LWG/issue3424) [#5232](https://github.com/microsoft/STL/pull/5232) `optional::value_or` should never return a *cv*-qualified type
- Fixed bugs:
  * Fixed `system_category().message()` to prefer US English, followed by the system locale, with an ultimate fallback of [`FormatMessageA`](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-formatmessagea#parameters)'s behavior for `dwLanguageId == 0`. [#5104](https://github.com/microsoft/STL/pull/5104)
    + This is consistent with `generic_category().message()` (which always returns US English in our implementation) and has the best chance of returning something intelligible instead of `"unknown error"` or `"???"`.
    + This fixed a regression that was introduced by [#2669](https://github.com/microsoft/STL/pull/2669) in VS 2022 17.3.
  * Fixed `regex`'s behavior:
    + To reject bogus character class ranges like `R"([\d-e])"`. [#5158](https://github.com/microsoft/STL/pull/5158)
    + For negated character class escapes (`\D` for non-digits, `\S` for non-whitespace, `\W` for non-words) when matching against Unicode characters:
      - Outside square-bracket character classes. [#5160](https://github.com/microsoft/STL/pull/5160)
      - Inside square-bracket character classes (partially fixed). [#5214](https://github.com/microsoft/STL/pull/5214)
    + For character ranges in case-insensitive mode. [#5164](https://github.com/microsoft/STL/pull/5164)
    + For the `basic` grammar to parse a single digit for backreferences. [#5167](https://github.com/microsoft/STL/pull/5167)
    + For its internal buffers to grow geometrically. [#5175](https://github.com/microsoft/STL/pull/5175)
    + For the special character `.` (dot). [#5192](https://github.com/microsoft/STL/pull/5192)
    + For its constructor to accept (null, zero) arguments. [#5211](https://github.com/microsoft/STL/pull/5211)
  * Fixed `filesystem::equivalent()` to return correct results when shared folders are involved. [#5130](https://github.com/microsoft/STL/pull/5130)
  * Fixed `chrono::weekday`'s constructor to avoid integer overflow for extreme inputs. [#5156](https://github.com/microsoft/STL/pull/5156)
  * Fixed `push_range()` for `stack`, `queue`, and `priority_queue` to forward the range to `c.append_range()` when possible, exactly as depicted in the Standard. [#5168](https://github.com/microsoft/STL/pull/5168)
  * Fixed code to call `ranges::begin` and `ranges::end` exactly as depicted in the Standard:
    + `ranges::to`. [#5173](https://github.com/microsoft/STL/pull/5173)
    + `range_formatter`. [#5178](https://github.com/microsoft/STL/pull/5178)
  * Fixed compiler errors in `range_formatter` involving highly unusual contiguous ranges. [#5187](https://github.com/microsoft/STL/pull/5187)
  * Fixed heterogeneous lookup for unordered containers to follow the Standard, allowing braced initializer lists to be used as arguments. [#5208](https://github.com/microsoft/STL/pull/5208)
  * Fixed compiler errors in `views::counted` involving highly unusual types. [#5223](https://github.com/microsoft/STL/pull/5223)
  * Fixed integer overflow in `this_thread::sleep_for()` with extremely small units (e.g. picoseconds). [#5237](https://github.com/microsoft/STL/pull/5237)
  * Fixed `basic_string::reserve()`'s ASan annotations to detect writes to its unused capacity. [#5252](https://github.com/microsoft/STL/pull/5252)
  * Fixed how `<format>` handles field width for alternate form general floating-point. [#5261](https://github.com/microsoft/STL/pull/5261)
  * Fixed compiler errors when constructing a `basic_ispanstream` from a modifiable `basic_string`. [#5309](https://github.com/microsoft/STL/pull/5309)
    + This fixed a regression that was introduced by [#4938](https://github.com/microsoft/STL/pull/4938) in VS 2022 17.13.
  * Fixed compiler errors when using `<format>` in a CUDA project, by adding a compiler bug workaround. [#5335](https://github.com/microsoft/STL/pull/5335)
  * Fixed compiler errors when converting between different specializations of `basic_const_iterator`. [#5325](https://github.com/microsoft/STL/pull/5325)
- Improved performance:
  * Added vectorized implementations of:
    + `basic_string::find()` for a character. [#5101](https://github.com/microsoft/STL/pull/5101)
  * Improved the vectorized implementations of:
    + `basic_string::find_first_of()` and `basic_string::find_last_of()`. [#5029](https://github.com/microsoft/STL/pull/5029)
  * `regex_traits::translate()` is now an identity function, as required by the Standard, instead of an expensive locale operation. [#5209](https://github.com/microsoft/STL/pull/5209)
  * The STL now takes advantage of compiler support for C++23 [P1169R4](https://wg21.link/P1169R4) `static operator()` in earlier Standard modes, slightly improving codegen. [#5284](https://github.com/microsoft/STL/pull/5284) [#5312](https://github.com/microsoft/STL/pull/5312)
  * Optimized the `minstd_rand` and `minstd_rand0` random number engines by avoiding constant divisions. [#5256](https://github.com/microsoft/STL/pull/5256)
  * Slightly improved `move_only_function`'s constructors to do less work when setting the object to be empty. [#5328](https://github.com/microsoft/STL/pull/5328)
- Enhanced behavior:
  * `std::expected`, `std::unexpected`, and all STL exception types are now marked `[[nodiscard]]`. [#5174](https://github.com/microsoft/STL/pull/5174)
    + This affects all user-defined functions returning these types by value. It also affects any directly constructed temporaries that are immediately discarded.
  * Deprecated the non-Standard `locale::empty()` static member function. [#5197](https://github.com/microsoft/STL/pull/5197)
  * Changed the STL to avoid using `is_trivial`, which is being deprecated in C++26. [#5202](https://github.com/microsoft/STL/pull/5202)
  * Improved the STL's debug checks with better messages and fewer branches. [#5270](https://github.com/microsoft/STL/pull/5270)
- Improved debugger visualization:
  * Improved the visualizers for `basic_string_view` and its iterators by suppressing irrelevant pointer values. [#5176](https://github.com/microsoft/STL/pull/5176)
  * Dramatically simplified how the visualizers for `basic_string` and its iterators are implemented. [#5177](https://github.com/microsoft/STL/pull/5177)
- Improved test coverage:
  * Simplified the test harness by dropping `ctest`. Now we always directly invoke `stl-lit.py`. [#5169](https://github.com/microsoft/STL/pull/5169)
  * Improved the test harness to warn only once when a compiler is missing. [#5199](https://github.com/microsoft/STL/pull/5199)
  * Categorized libcxx test failures. [#5231](https://github.com/microsoft/STL/pull/5231)
  * Updated our LLVM submodule, including new tests. [#5235](https://github.com/microsoft/STL/pull/5235)
  * Added test coverage for the ASan annotations in `basic_string::reserve()` and `vector::reserve()`. [#5241](https://github.com/microsoft/STL/pull/5241)
  * Skipped `libcxx` tests in response to a new compiler warning C5321, which warns when the resolution to [CWG-1656](https://cplusplus.github.io/CWG/issues/1656.html) affects a `u8` string literal. [#5283](https://github.com/microsoft/STL/pull/5283)
- Code cleanups:
  * Removed compiler bug workarounds. [#5186](https://github.com/microsoft/STL/pull/5186) [#5247](https://github.com/microsoft/STL/pull/5247) [#5257](https://github.com/microsoft/STL/pull/5257) [#5284](https://github.com/microsoft/STL/pull/5284) [#5335](https://github.com/microsoft/STL/pull/5335)
  * Removed usage of `[[likely]]` and `[[unlikely]]`, which are discouraged by the compiler team. [#5255](https://github.com/microsoft/STL/pull/5255)
  * Various cleanups (described in detail in the PRs, not repeated here). [#5336](https://github.com/microsoft/STL/pull/5336)
- Infrastructure improvements:
  * Updated dependencies. [#5186](https://github.com/microsoft/STL/pull/5186) [#5247](https://github.com/microsoft/STL/pull/5247) [#5257](https://github.com/microsoft/STL/pull/5257) [#5284](https://github.com/microsoft/STL/pull/5284) [#5335](https://github.com/microsoft/STL/pull/5335)
    + Updated build compiler to VS 2022 17.14 Preview 2 (now required).
    + Updated Clang to 19.1.5 (now required).
    + Updated Google Benchmark to 1.9.1.
    + Updated Python to 3.13.2.
    + Updated VMs to compute-optimized [F32as_v6](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/compute-optimized/fasv6-series).
- Updated `_MSVC_STL_UPDATE`. [#5162](https://github.com/microsoft/STL/pull/5162) [#5217](https://github.com/microsoft/STL/pull/5217) [#5264](https://github.com/microsoft/STL/pull/5264) [#5323](https://github.com/microsoft/STL/pull/5323)

# VS 2022 17.13
- Merged C++23 features:
  * [P2502R2](https://wg21.link/P2502R2) [#4953](https://github.com/microsoft/STL/pull/4953) `<generator>`: Synchronous Coroutine Generator For Ranges
    + [P2787R1](https://wg21.link/P2787R1) `pmr::generator`
- Merged C++23 Defect Reports:
  * [P3107R5](https://wg21.link/P3107R5) [#4821](https://github.com/microsoft/STL/pull/4821) Permit An Efficient Implementation Of `<print>`
    + [P3235R3](https://wg21.link/P3235R3) `std::print` More Types Faster With Less Memory
- Fixed bugs:
  * Fixed an infinite loop in `deque::shrink_to_fit()`. [#4955](https://github.com/microsoft/STL/pull/4955)
    + This fixed a regression that was introduced by [#4091](https://github.com/microsoft/STL/pull/4091) in VS 2022 17.10.
  * Fixed compiler errors when constructing highly unusual `unique_ptr`s (storing fancy pointers) from unspeakably evil relics of the forgotten past. [#4922](https://github.com/microsoft/STL/pull/4922)
  * Fixed compiler errors when calling `ranges::inplace_merge` with certain combinations of elements, projections, and comparisons. [#4927](https://github.com/microsoft/STL/pull/4927)
  * Fixed compiler errors in `basic_ispanstream`'s constructor and `basic_ispanstream::span()` taking `ReadOnlyRange&&` with highly unusual types. [#4938](https://github.com/microsoft/STL/pull/4938)
  * Fixed compiler errors in the highly unusual scenario of calling `basic_string` and `basic_string_view`'s `find_first_of()` family of member functions for program-defined "unicorn" character types. [#4951](https://github.com/microsoft/STL/pull/4951)
  * Fixed compiler errors when constructing `optional` from highly unusual types. [#4961](https://github.com/microsoft/STL/pull/4961)
  * Fixed sequence container emplacement functions (e.g. `vector::emplace_back()`) to avoid emitting "warning C5046: Symbol involving type with internal linkage not defined" for highly unusual types. [#4963](https://github.com/microsoft/STL/pull/4963) [#4980](https://github.com/microsoft/STL/pull/4980)
    + This also fixed ODR violations when mixing C++14 with C++17-and-later translation units calling sequence container emplacement functions for any types.
  * Fixed ODR violations when mixing C++17 with C++20-and-later translation units calling `list/forward_list::remove/remove_if/unique()`. [#4975](https://github.com/microsoft/STL/pull/4975)
  * Fixed compiler errors in `variant`'s converting constructor and converting assignment operator for certain types. [#4966](https://github.com/microsoft/STL/pull/4966)
  * Fixed `bitset`'s streaming operator `operator>>(basic_istream<CharT, Traits>&, bitset<N>&)` to use the stream's `Traits` to compare characters. [#4970](https://github.com/microsoft/STL/pull/4970)
  * Fixed `basic_string` and `list`'s internal constructors to avoid disrupting highly unusual scenarios. [#4976](https://github.com/microsoft/STL/pull/4976)
  * Fixed compiler errors when constructing a `packaged_task` from a move-only function object. [#4946](https://github.com/microsoft/STL/pull/4946)
  * For Clang `/fp:fast`, fixed `<cmath>` and `<limits>` to avoid emitting `-Wnan-infinity-disabled` warnings, except when `numeric_limits::infinity()`/`quiet_NaN()`/`signaling_NaN()` are specifically called. [#4990](https://github.com/microsoft/STL/pull/4990)
  * Fixed `ranges::copy_n` to properly handle negative values of n (as a no-op) when activating our `memmove()` optimization. [#5046](https://github.com/microsoft/STL/pull/5046)
    + Also fixed our `memmove()` optimization (used by `copy_n()`, `ranges::copy_n`, and more) to avoid emitting compiler warnings with certain iterators.
  * Fixed `filesystem::directory_entry::refresh()` to avoid sporadically failing for nonexistent network paths on Windows 11 24H2. [#5077](https://github.com/microsoft/STL/pull/5077)
  * Fixed `basic_istream::get()` and `basic_istream::getline()` to never write a null terminator into zero-sized buffers, and to always write a null terminator otherwise. [#5073](https://github.com/microsoft/STL/pull/5073)
  * Fixed `assign_range()` for sequence containers to `static_assert` that the container elements are assignable from the range's reference type. [#5086](https://github.com/microsoft/STL/pull/5086)
  * Fixed compiler errors in various ranges algorithms when used with `views::iota` in certain scenarios. [#5091](https://github.com/microsoft/STL/pull/5091)
- Improved performance:
  * Added vectorized implementations of:
    + `basic_string::find_first_of()`. [#4744](https://github.com/microsoft/STL/pull/4744)
    + `basic_string::find_last_of()`. [#4934](https://github.com/microsoft/STL/pull/4934)
    + `basic_string::find()` for a substring. [#5048](https://github.com/microsoft/STL/pull/5048)
    + `basic_string::rfind()` for a substring. [#5057](https://github.com/microsoft/STL/pull/5057)
    + `basic_string::rfind()` for a single character. [#5087](https://github.com/microsoft/STL/pull/5087)
    + `search()`, `ranges::search`, and `default_searcher`, for 1-byte and 2-byte elements. [#4745](https://github.com/microsoft/STL/pull/4745)
    + `find_end()` and `ranges::find_end`, for 1-byte and 2-byte elements. [#4943](https://github.com/microsoft/STL/pull/4943) [#5041](https://github.com/microsoft/STL/pull/5041) [#5042](https://github.com/microsoft/STL/pull/5042)
    + `bitset`'s constructors from strings. [#4839](https://github.com/microsoft/STL/pull/4839)
    + `remove()` and `ranges::remove`. [#4987](https://github.com/microsoft/STL/pull/4987)
  * Improved the vectorized implementations of:
    + `ranges::minmax`, now activated for 1-byte and 2-byte elements. [#4913](https://github.com/microsoft/STL/pull/4913)
    + The `minmax_element()` and `minmax()` algorithm families. [#4917](https://github.com/microsoft/STL/pull/4917) [#5016](https://github.com/microsoft/STL/pull/5016)
  * Helped the compiler auto-vectorize:
    + `swap()` and `ranges::swap` for arrays. [#4991](https://github.com/microsoft/STL/pull/4991)
    + `adjacent_difference()`. [#4958](https://github.com/microsoft/STL/pull/4958) [#5061](https://github.com/microsoft/STL/pull/5061) [#5079](https://github.com/microsoft/STL/pull/5079) [#5097](https://github.com/microsoft/STL/pull/5097)
  * `ranges` algorithms now unwrap output iterators, avoiding unnecessary checking. [#5015](https://github.com/microsoft/STL/pull/5015) [#5027](https://github.com/microsoft/STL/pull/5027)
  * Optimized `bitset`'s streaming operators. [#5008](https://github.com/microsoft/STL/pull/5008)
  * Optimized the newline-printing overloads `println(FILE*)`, `println(ostream&)`, and nullary `println()`. [#4672](https://github.com/microsoft/STL/pull/4672)
  * Updated `array` and `vector`'s spaceship comparison operators to take advantage of the vectorized implementation of `lexicographical_compare_three_way()`. [#5078](https://github.com/microsoft/STL/pull/5078)
  * Extended the "key extraction" optimization in the unique associative containers (both ordered and unordered) to handle more types. [#5050](https://github.com/microsoft/STL/pull/5050)
  * Optimized `filesystem::symlink_status()` by avoiding unnecessary Windows API calls. [#5071](https://github.com/microsoft/STL/pull/5071)
- Improved throughput:
  * Improved C++23 throughput by not including all of `<ostream>` (which drags in `<format>`) unless the Standard requires it. [#4936](https://github.com/microsoft/STL/pull/4936)
  * Improved C++23 throughput of `<queue>`, `<stack>`, `<stacktrace>`, and `<thread>` by not including all of `<format>`. [#5003](https://github.com/microsoft/STL/pull/5003)
  * Moved `system_clock`, `high_resolution_clock`, and `chrono_literals` from a commonly-included internal header to `<chrono>`. [#5105](https://github.com/microsoft/STL/pull/5105)
    + This has source-breaking impact. If you see compiler errors complaining that it doesn't recognize `chrono` types like `system_clock` or UDLs like `1729ms`, you need to include `<chrono>` specifically, instead of assuming that headers like `<thread>` will drag it in.
- Enhanced behavior:
  * Changed an internal `pair` constructor to be `private`. [#4979](https://github.com/microsoft/STL/pull/4979)
  * Fixed a CodeQL warning by replacing a squirrelly `memcpy()` call in the `filesystem` implementation (that was intentionally performing a read overrun) with two cromulent `memcpy()` calls. [#4933](https://github.com/microsoft/STL/pull/4933)
  * Silenced CodeQL warnings. [#4942](https://github.com/microsoft/STL/pull/4942) [#4985](https://github.com/microsoft/STL/pull/4985) [#5072](https://github.com/microsoft/STL/pull/5072)
  * Added a visualizer for `system_clock::time_point`. [#5005](https://github.com/microsoft/STL/pull/5005)
  * Changed some `vector` machinery to use scope guards instead of `throw;`, making debugging easier when exceptions are thrown. [#4977](https://github.com/microsoft/STL/pull/4977)
  * Improved `regex_error::what()`'s message for `regex_constants::error_badbrace`. [#5025](https://github.com/microsoft/STL/pull/5025)
  * Improved `optional<T>::swap()`'s `static_assert` messages when `T` isn't both move constructible and swappable. [#5065](https://github.com/microsoft/STL/pull/5065)
  * Removed `locale::id`'s non-Standard constructor from `size_t` and implicit conversion operator to `size_t`. [#5067](https://github.com/microsoft/STL/pull/5067)
    + For user-visible headers, at least. They remain dllexported for binary compatibility.
  * Improved `mutex` assertions to distinguish "unlock of unowned mutex" from "unlock of mutex not owned by the current thread". [#5099](https://github.com/microsoft/STL/pull/5099)
- Improved test coverage:
  * Updated tests to work with Clang 18. [#4932](https://github.com/microsoft/STL/pull/4932) [#4937](https://github.com/microsoft/STL/pull/4937)
  * Fixed sporadic failures in a `timed_mutex` test. [#4973](https://github.com/microsoft/STL/pull/4973)
  * Extended CUDA test coverage beyond C++14, adding C++17 and C++20. [#4974](https://github.com/microsoft/STL/pull/4974)
  * When Python `psutil` is installed, the test harness now supports a `priority` parameter, defaulting to `idle`. [#5032](https://github.com/microsoft/STL/pull/5032)
  * Increased the consistency of the `swap_ranges()` benchmark by adding allocators to control alignment. [#5043](https://github.com/microsoft/STL/pull/5043)
  * Updated our LLVM submodule, including new tests. [#5038](https://github.com/microsoft/STL/pull/5038)
  * Divided the increasingly large test for vectorized algorithms into smaller parts, extracting `mismatch()`, `lexicographical_compare()`, and `lexicographical_compare_three_way()` into a separate test. [#5063](https://github.com/microsoft/STL/pull/5063)
- Code cleanups:
  * Removed compiler bug workarounds. [#4939](https://github.com/microsoft/STL/pull/4939) [#4944](https://github.com/microsoft/STL/pull/4944) [#4947](https://github.com/microsoft/STL/pull/4947) [#5017](https://github.com/microsoft/STL/pull/5017) [#5103](https://github.com/microsoft/STL/pull/5103)
  * Explicitly marked `packaged_task`'s defaulted move constructor and move assignment operator as `noexcept`. [#4940](https://github.com/microsoft/STL/pull/4940)
  * Various cleanups (described in detail in the PRs, not repeated here). [#4945](https://github.com/microsoft/STL/pull/4945) [#5014](https://github.com/microsoft/STL/pull/5014) [#5058](https://github.com/microsoft/STL/pull/5058)
  * Refactored internal usage of the *`tuple-like`* and *`pair-like`* concepts. [#4983](https://github.com/microsoft/STL/pull/4983)
  * Used `if constexpr` to simplify ~~eldritch horrors from beyond spacetime~~ locale facets. [#5001](https://github.com/microsoft/STL/pull/5001)
  * Simplified control flow in `basic_string::find_first_not_of()`/`find_last_not_of()`. [#5006](https://github.com/microsoft/STL/pull/5006)
  * Refactored the vectorized implementation of `bitset::to_string()`. [#5013](https://github.com/microsoft/STL/pull/5013)
  * Replaced SFINAE with concepts in C++20-and-later code. [#5044](https://github.com/microsoft/STL/pull/5044)
- Improved documentation:
  * Removed an inaccurate comment in `list`'s move assignment operator. [#5024](https://github.com/microsoft/STL/pull/5024)
- Infrastructure improvements:
  * Updated dependencies. [#4947](https://github.com/microsoft/STL/pull/4947) [#5017](https://github.com/microsoft/STL/pull/5017) [#5082](https://github.com/microsoft/STL/pull/5082)
    + Updated build compiler to VS 2022 17.13 Preview 1 (and 17.12 is now required).
    + Updated Clang to 18.1.8 (now required).
    + Updated CMake to 3.30 (now required).
    + Updated Python to 3.13.0 (now required).
    + Updated the PR/CI system to Windows Server 2025.
- Build system improvements:
  * Removed a workaround in the benchmark build. [#4928](https://github.com/microsoft/STL/pull/4928)
- Updated `_MSVC_STL_UPDATE`. [#4926](https://github.com/microsoft/STL/pull/4926) [#4994](https://github.com/microsoft/STL/pull/4994) [#5064](https://github.com/microsoft/STL/pull/5064)

# VS 2022 17.12
- Merged C++26 features:
  * [P0952R2](https://wg21.link/P0952R2) [#4740](https://github.com/microsoft/STL/pull/4740) [#4850](https://github.com/microsoft/STL/pull/4850) A New Specification For `generate_canonical()`
  * [P2407R5](https://wg21.link/P2407R5) [#4743](https://github.com/microsoft/STL/pull/4743) Freestanding Library: Partial Classes
  * [P2833R2](https://wg21.link/P2833R2) [#4743](https://github.com/microsoft/STL/pull/4743) Freestanding Library: `inout` `expected` `span`
  * [P2968R2](https://wg21.link/P2968R2) [#4777](https://github.com/microsoft/STL/pull/4777) Make `std::ignore` A First-Class Object
  * [P2997R1](https://wg21.link/P2997R1) [#4816](https://github.com/microsoft/STL/pull/4816) Removing The Common Reference Requirement From The Indirectly Invocable Concepts
- Merged C++23 features:
  * [P2286R8](https://wg21.link/P2286R8) Formatting Ranges, completed by:
    + Implemented *`range-default-formatter`*. [#4716](https://github.com/microsoft/STL/pull/4716)
    + Implemented `formatter` for the container adaptors `stack`, `queue`, and `priority_queue`. [#4825](https://github.com/microsoft/STL/pull/4825)
- Merged LWG issue resolutions:
  * [LWG-3944](https://cplusplus.github.io/LWG/issue3944) [#4784](https://github.com/microsoft/STL/pull/4784) Formatters converting sequences of `char` to sequences of `wchar_t`
  * [LWG-4061](https://cplusplus.github.io/LWG/issue4061) [#4758](https://github.com/microsoft/STL/pull/4758) Should `std::basic_format_context` be default-constructible/copyable/movable?
  * [LWG-4074](https://cplusplus.github.io/LWG/issue4074) [#4814](https://github.com/microsoft/STL/pull/4814) *`compatible-joinable-ranges`* is underconstrained
  * [LWG-4083](https://cplusplus.github.io/LWG/issue4083) [#4786](https://github.com/microsoft/STL/pull/4786) `views::as_rvalue` should reject non-input ranges
  * [LWG-4096](https://cplusplus.github.io/LWG/issue4096) [#4785](https://github.com/microsoft/STL/pull/4785) `views::iota(views::iota(0))` should be rejected
  * [LWG-4098](https://cplusplus.github.io/LWG/issue4098) [#4815](https://github.com/microsoft/STL/pull/4815) `views::adjacent<0>` should reject non-forward ranges
  * [LWG-4106](https://cplusplus.github.io/LWG/issue4106) [#4757](https://github.com/microsoft/STL/pull/4757) `basic_format_args` should not be default-constructible
- Merged *proposed* resolutions for LWG issues (not yet accepted for the C++ Working Draft, but we've chosen to implement this speculatively):
  * [LWG-4139](https://cplusplus.github.io/LWG/issue4139) [#4902](https://github.com/microsoft/STL/pull/4902) \[time.zone.leap\] recursive constraint in `<=>`
- Fixed bugs:
  * Fixed static analysis warning [C26818](https://learn.microsoft.com/en-us/cpp/code-quality/c26818?view=msvc-170) "Switch statement does not cover all cases. Consider adding a 'default' label (es.79)." [#4715](https://github.com/microsoft/STL/pull/4715)
    + *Note:* The STL has always attempted to be `/W4 /analyze` clean, but does not yet attempt to be clean with respect to all additional static analysis rulesets.
  * Fixed `atomic_ref::is_lock_free()` on x64 to return `true` for 1, 2, 4, 8, and 16 bytes only. [#4729](https://github.com/microsoft/STL/pull/4729)
  * Fixed `uniform_real_distribution<RealType>{min, max}` to stay within the inclusive-exclusive range `[min, max)` and never generate the `max` value exactly. [#4740](https://github.com/microsoft/STL/pull/4740)
  * Fixed `filesystem::weakly_canonical()` to avoid failing on Windows 11 24H2 in certain scenarios. [#4844](https://github.com/microsoft/STL/pull/4844)
  * Fixed `condition_variable_any::wait_for()` to consistently use `steady_clock`. [#4755](https://github.com/microsoft/STL/pull/4755)
  * Removed a broken and useless visualizer for `ranges::view_interface`. [#4835](https://github.com/microsoft/STL/pull/4835)
  * Fixed the visualizer for `move_iterator` to use the updated name of its internal data member. [#4836](https://github.com/microsoft/STL/pull/4836)
    + This fixed a regression that was introduced by [#1080](https://github.com/microsoft/STL/pull/1080) in VS 2019 16.8.
  * Fixed `expected` to conditionally delete its copy constructor and copy assignment operator as depicted in the Standard, which affects overload resolution in unusual scenarios. [#4837](https://github.com/microsoft/STL/pull/4837)
  * Fixed `time_put`/`put_time()` to avoid crashing for:
    + Unknown conversion specifiers. (Now they're copied unchanged.) [#4840](https://github.com/microsoft/STL/pull/4840)
    + Out-of-range `tm` fields. (Now they're replaced with a `?` character.) [#4883](https://github.com/microsoft/STL/pull/4883)
  * Fixed compiler errors in `ranges::inplace_merge` and `ranges::minmax` in unusual scenarios. [#4841](https://github.com/microsoft/STL/pull/4841)
  * Fixed truncation warnings when:
    + Using `conjunction` and `disjunction` with non-`bool_constant` arguments. [#4846](https://github.com/microsoft/STL/pull/4846)
    + Calling algorithms with contiguous iterators whose difference types are narrower than `ptrdiff_t`. [#4898](https://github.com/microsoft/STL/pull/4898)
  * Improved `array::size()` and `<mdspan>` static analysis annotations, fixing warnings in some scenarios. [#4856](https://github.com/microsoft/STL/pull/4856)
  * Fixed `lexicographical_compare_three_way()` to enforce the Standard's mandate that the comparison returns a comparison category type. [#4878](https://github.com/microsoft/STL/pull/4878)
  * Fixed compiler errors in the parallel scan algorithms `inclusive_scan()`, `exclusive_scan()`, `transform_inclusive_scan()`, and `transform_exclusive_scan()` when the intermediate and output types are different. [#4701](https://github.com/microsoft/STL/pull/4701)
  * Fixed the vectorized implementation of floating-point `ranges::min`, `ranges::max`, and `ranges::minmax` to return correct results for negative zeros. [#4734](https://github.com/microsoft/STL/pull/4734)
  * Fixed Clang compiler errors for certain `constexpr` `variant` scenarios by adding a compiler bug workaround. [#4903](https://github.com/microsoft/STL/pull/4903)
  * Fixed compiler errors when using `<random>` machinery (e.g. `generate_canonical()`, `uniform_real_distribution`) via Standard Library Modules or Standard Library Header Units by adding compiler bug workarounds. [#4906](https://github.com/microsoft/STL/pull/4906)
  * Fixed compiler errors when using `<format>` machinery in user-defined modules by adding compiler bug workarounds. [#4919](https://github.com/microsoft/STL/pull/4919)
  * Fixed `<format>` to avoid crashing when formatting floating-point values with large precisions combined with the `#` (alternate form) or `L` (locale-specific form) options. [#4907](https://github.com/microsoft/STL/pull/4907)
- Improved performance:
  * Overhauled `condition_variable` and `condition_variable_any`, improving their performance and simplifying their implementation. [#4720](https://github.com/microsoft/STL/pull/4720)
    + As a result, `condition_variable`, `timed_mutex`, and `recursive_timed_mutex` are now trivially destructible.
  * Improved the performance of `search()`, `find_end()`, and their `ranges` forms by removing calls to `memcmp()` that were surprisingly harmful. [#4654](https://github.com/microsoft/STL/pull/4654) [#4753](https://github.com/microsoft/STL/pull/4753)
  * Improved the ARM64 performance of `popcount()` by using new compiler intrinsics. [#4695](https://github.com/microsoft/STL/pull/4695) [#4733](https://github.com/microsoft/STL/pull/4733)
  * Further improved the vectorized implementations of:
    + The `minmax_element()` and `minmax()` algorithm families. [#4659](https://github.com/microsoft/STL/pull/4659) [#4739](https://github.com/microsoft/STL/pull/4739)
  * Slightly improved the performance of `ranges::min`, `ranges::max`, and `ranges::minmax` for certain iterator types. [#4775](https://github.com/microsoft/STL/pull/4775)
  * On x86, the STL is now built with `/arch:SSE2` (which is the default) instead of `/arch:IA32`. [#4741](https://github.com/microsoft/STL/pull/4741)
    + See [`/arch` (x86)](https://learn.microsoft.com/en-us/cpp/build/reference/arch-x86?view=msvc-170) on Microsoft Learn.
  * Used Clang builtins to improve the performance of `<cmath>`'s floating-point comparison functions for mixed types. [#4648](https://github.com/microsoft/STL/pull/4648)
  * On x64, `atomic_ref<16 bytes>` now always uses the cmpxchg16b instruction. [#4751](https://github.com/microsoft/STL/pull/4751)
  * Streaming a small `bitset` to a `basic_ostream` now avoids dynamically allocating memory. [#4818](https://github.com/microsoft/STL/pull/4818)
  * Slightly improved performance for Clang ARM64 `<atomic>`. [#4870](https://github.com/microsoft/STL/pull/4870)
  * Updated `char_traits<wchar_t/char16_t>::compare/find/length`, `find`, and `ranges::find` to call `wmemcmp/wmemchr/wcslen` when possible, which will improve performance after a future UCRT header update. [#4873](https://github.com/microsoft/STL/pull/4873) [#4894](https://github.com/microsoft/STL/pull/4894)
  * Optimized equality comparisons for empty `string`s and `string_view`s. [#4904](https://github.com/microsoft/STL/pull/4904)
- Improved throughput:
  * Improved `<queue>` and `<stack>` throughput by dragging in fewer headers. [#4707](https://github.com/microsoft/STL/pull/4707)
- Enhanced behavior:
  * [P0608R3](https://wg21.link/P0608R3) Improving `variant`'s Converting Constructor/Assignment is now unconditionally active (i.e. in C++17 mode and above), instead of being restricted to C++20 mode and above. [#4713](https://github.com/microsoft/STL/pull/4713)
    + This C++20 behavioral change was originally implemented by [#1629](https://github.com/microsoft/STL/pull/1629) in VS 2019 16.10. While it can have source-breaking impact, it generally has highly desirable effects.
  * Changed the machinery for copying `map`/`set` nodes to use scope guards instead of `throw;`, making debugging easier when exceptions are thrown. [#4749](https://github.com/microsoft/STL/pull/4749)
  * Added debug checks to `gcd()` and `lcm()` for precondition violations. [#4776](https://github.com/microsoft/STL/pull/4776)
  * Added "lifetimebound" attributes to `min`, `max`, `clamp`, `ranges::min`, `ranges::max`, and `ranges::clamp`, allowing MSVC code analysis and Clang `-Wdangling` to detect dangling references in improper usage. [#4838](https://github.com/microsoft/STL/pull/4838)
  * Updated the precondition check in `vector::pop_back()` to be guarded by `_CONTAINER_DEBUG_LEVEL`. [#4849](https://github.com/microsoft/STL/pull/4849)
  * Renamed the parameters of `views::iota` and `views::repeat` to provide better IDE guidance. [#4908](https://github.com/microsoft/STL/pull/4908)
  * Simplified internal locale facet machinery to use class-specific `operator new` and `operator delete` overloads in both release and debug mode. [#4916](https://github.com/microsoft/STL/pull/4916)
- Improved debugger visualization:
  * Inserted the debug visualizer changes from [#3848](https://github.com/microsoft/STL/pull/3848), [#4274](https://github.com/microsoft/STL/pull/4274), [#4835](https://github.com/microsoft/STL/pull/4835), and [#4836](https://github.com/microsoft/STL/pull/4836) in the VS repo so they'll finally ship.
- Improved test coverage:
  * Updated LLVM-derived test coverage for `<any>`, `<optional>`, and `<variant>`. [#4713](https://github.com/microsoft/STL/pull/4713)
  * Properly tested the resolution of [LWG-4053](https://cplusplus.github.io/LWG/issue4053) "Unary call to `std::views::repeat` does not decay the argument". [#4748](https://github.com/microsoft/STL/pull/4748)
  * Improved the benchmarks for `bitset::to_string()`. [#4817](https://github.com/microsoft/STL/pull/4817)
  * Updated our LLVM submodule, including new tests. [#4862](https://github.com/microsoft/STL/pull/4862) [#4910](https://github.com/microsoft/STL/pull/4910)
  * Re-enabled tests that were previously skipped in the `libcxx` test suite. [#4721](https://github.com/microsoft/STL/pull/4721) [#4732](https://github.com/microsoft/STL/pull/4732) [#4911](https://github.com/microsoft/STL/pull/4911)
  * Skipped tests that were sporadically failing due to incorrect timing assumptions. [#4885](https://github.com/microsoft/STL/pull/4885)
  * Added compiler bug workarounds. [#4895](https://github.com/microsoft/STL/pull/4895)
  * Tested the resolution of [LWG-4105](https://cplusplus.github.io/LWG/issue4105) "`ranges::ends_with`'s *Returns* misses difference casting". [#4897](https://github.com/microsoft/STL/pull/4897)
  * Updated tests to work with Clang 19. [#4912](https://github.com/microsoft/STL/pull/4912)
  * Avoided unnecessary usage of `rand()`, which is considered harmful. [#4921](https://github.com/microsoft/STL/pull/4921)
- Code cleanups:
  * Removed compiler bug workarounds. [#4725](https://github.com/microsoft/STL/pull/4725) [#4782](https://github.com/microsoft/STL/pull/4782) [#4889](https://github.com/microsoft/STL/pull/4889)
  * Various cleanups (described in detail in the PRs, not repeated here). [#4724](https://github.com/microsoft/STL/pull/4724) [#4900](https://github.com/microsoft/STL/pull/4900) [#4920](https://github.com/microsoft/STL/pull/4920)
  * Replaced SFINAE with concepts in C++20-and-later code. [#4718](https://github.com/microsoft/STL/pull/4718) [#4819](https://github.com/microsoft/STL/pull/4819)
  * Removed a significant amount of unused code calling `GetCurrentPackageId`. [#4742](https://github.com/microsoft/STL/pull/4742)
  * Simplified how `ranges::equal` compares sizes. [#4864](https://github.com/microsoft/STL/pull/4864)
- Reverted change:
  * Removed then temporarily restored support for targeting Windows 7 and Server 2008 R2. This will be permanently removed in the future. [#4742](https://github.com/microsoft/STL/pull/4742) [#4857](https://github.com/microsoft/STL/pull/4857)
- Infrastructure improvements:
  * The STL now clearly rejects attempts to:
    - Build a preset whose architecture doesn't match the compiler command prompt. [#4709](https://github.com/microsoft/STL/pull/4709)
    - Test a build whose architecture doesn't match the compiler command prompt. [#4717](https://github.com/microsoft/STL/pull/4717)
  * Updated dependencies. [#4725](https://github.com/microsoft/STL/pull/4725) [#4824](https://github.com/microsoft/STL/pull/4824) [#4889](https://github.com/microsoft/STL/pull/4889)
    + Updated build compiler to VS 2022 17.12 Preview 1 (and 17.11 is now required).
    + Updated CMake to 3.29 (now required).
    + Updated Ninja to 1.12.1.
    + Updated Python to 3.12.5.
    + Updated Google Benchmark to 1.8.5. [#4851](https://github.com/microsoft/STL/pull/4851)
- Build system improvements:
  * Added [`/Zc:preprocessor`](https://learn.microsoft.com/en-us/cpp/build/reference/zc-preprocessor?view=msvc-170) to build the STL with the conformant preprocessor. [#4886](https://github.com/microsoft/STL/pull/4886)
  * Improved how CMake searches for the clang-format executable. [#4888](https://github.com/microsoft/STL/pull/4888)
- Updated `_MSVC_STL_UPDATE`. [#4706](https://github.com/microsoft/STL/pull/4706) [#4708](https://github.com/microsoft/STL/pull/4708) [#4754](https://github.com/microsoft/STL/pull/4754) [#4872](https://github.com/microsoft/STL/pull/4872)

<!-- Avoid breaking links. -->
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

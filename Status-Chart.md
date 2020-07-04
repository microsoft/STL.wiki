# Link

See [microsoft.github.io/STL/](https://microsoft.github.io/STL/) for our status chart, updated weekly.

(This is powered by [Chart.js](https://www.chartjs.org/), so we're unable to embed it directly within this wiki.)

# Explanation

This chart has two vertical axes. For all lines, fewer is better.

* Left axis:
  * [Open bugs.](https://github.com/microsoft/STL/issues?q=is%3Aopen+is%3Aissue+label%3Abug) Note: we're still porting bugs from our Microsoft-internal database to GitHub.
  * [Skipped tests in the libcxx test suite.](https://github.com/microsoft/STL/blob/master/tests/libcxx/skipped_tests.txt) There are many reasons for skipped tests: STL bugs, test bugs, compiler bugs, missing STL features, missing compiler features, etc. Note: to avoid double-counting, this chart excludes skipped tests due to missing STL features.
* Right axis:
  * C++17 STL features remaining to be implemented. This reached zero when we implemented [`<charconv>`, C++17's final boss](https://www.reddit.com/r/cpp/comments/dgj89g/cppcon_2019_stephan_t_lavavej_floatingpoint/).
  * [C++20 STL features remaining to be implemented.](https://github.com/microsoft/STL/issues?q=is%3Aopen+is%3Aissue+label%3Acxx20) This increases when more features are voted into the Working Paper at [WG21 meetings](https://isocpp.org/std/meetings-and-participation).
  * [LWG issue resolutions remaining to be implemented.](https://github.com/microsoft/STL/issues?q=is%3Aopen+is%3Aissue+label%3ALWG+-label%3AvNext+-label%3Ablocked) This also increases after each WG21 meeting.

We don't count "patch papers" as extra work when one paper adds a feature and another paper modifies that feature before we've implemented it.

This chart weights features equally, instead of weighting by usefulness for users or difficulty for implementers.

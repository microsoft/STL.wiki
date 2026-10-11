This repo supports [custom autolinks](https://docs.github.com/en/github/writing-on-github/autolinked-references-and-urls), which work in GitHub conversations like issues and pull requests, but not the repo's own files. Anyone can use them simply by mentioning a special prefix, followed by a number.

# Examples

|            Pattern | Notes | Example |
|--------------------|-------|---------|
| CMake-&lt;num&gt;  | CMake bugs                   | [CMake-24249](https://gitlab.kitware.com/cmake/cmake/-/issues/24249) |
| CWG-&lt;num&gt;    | Core Working Group issues    | [CWG-2628](https://cplusplus.github.io/CWG/issues/2628.html) |
| DevCom-&lt;num&gt; | Developer Community bugs     | [DevCom-724444](https://developercommunity.visualstudio.com/t/724444) |
| EDG-&lt;num&gt;    | EDG bugs                     | [EDG-267](https://github.com/edgcpp/compiler/issues/267) |
| LLVM-&lt;num&gt;   | Clang/LLVM/libcxx bugs       | [LLVM-41915](https://llvm.org/PR41915) |
| LLVM-D&lt;num&gt;  | Clang/LLVM/libcxx patches    | [LLVM-D73138](https://reviews.llvm.org/D73138) |
| LWG-&lt;num&gt;    | Library Working Group issues | [LWG-3080](https://cplusplus.github.io/LWG/issue3080) |
| WG21-N&lt;num&gt;  | WG21 N-numbered documents    | [WG21-N4190](https://wg21.link/N4190) |
| WG21-P&lt;num&gt;  | WG21 P-numbered proposals    | [WG21-P1209](https://wg21.link/P1209) |

GitHub's custom autolink syntax now supports alphanumeric identifiers, so you can cite R-numbered revisions like [WG21-P0896R0](https://wg21.link/P0896R0) or [WG21-P0896R4](https://wg21.link/P0896R4).

# Search Engines

You can add custom "search engines" to your browser settings for quickly accessing cited issues.

| Search Engine       | Keyword   | Query URL                                            |
|---------------------|-----------|------------------------------------------------------|
| CMake               | `cmake`   | `https://gitlab.kitware.com/cmake/cmake/-/issues/%s` |
| Developer Community | `devcom`  | `https://developercommunity.visualstudio.com/t/%s`   |
| EDG Bugs            | `edg`     | `https://github.com/edgcpp/compiler/issues/%s`       |
| LLVM Bugs           | `llvm`    | `https://llvm.org/PR%s`                              |
| LWG Issues          | `lwg`     | `https://cplusplus.github.io/LWG/issue%s`            |
| CWG Issues          | `cwg`     | `https://cplusplus.github.io/CWG/issues/%s.html`     |
| microsoft/STL       | `gh`      | `https://github.com/microsoft/STL/issues/%s`         |
| WG21 Papers         | `wg21`    | `https://wg21.link/%s`                               |

Then you can type `lwg 3080` into your address bar. You can choose arbitrary Search Engine and Keyword names; e.g. you might want to use `stl` instead of `gh`.

# Microsoft-internal

We also have custom autolinks to Microsoft-internal bugs and pull requests, like VSO-&lt;num&gt;, MSVC-PR-&lt;num&gt;, VS-PR-&lt;num&gt;, OS-&lt;num&gt;, and ArchivedOS-&lt;num&gt;.

| Search Engine | Keyword   | Query URL                                                         |
|---------------|-----------|-------------------------------------------------------------------|
| MSVC PRs      | `msvc-pr` | `https://devdiv.visualstudio.com/DevDiv/_git/msvc/pullrequest/%s` |
| VSO Bugs      | `vso`     | `https://devdiv.visualstudio.com/DevDiv/_workitems/edit/%s`       |
| VS PRs        | `vs-pr`   | `https://devdiv.visualstudio.com/DevDiv/_git/VS/pullrequest/%s`   |
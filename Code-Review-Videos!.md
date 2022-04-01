# Overview
The maintainers of the repo have been hosting "Code Review Meetings" where a member of the team reviews an open Pull
Request in a Microsoft Teams meeting. In attendance are other members of the STL team and often individuals from other
MSVC-related teams (such as the MSVC compiler team).  The purpose of these meetings is to provide insight into the
reviewing process for the STL, share communal knowledge and background, and answer questions.

We've received some feedback from contributors that there is a desire for live coding/reviewing to provide some insight
into how maintainers fix issues, plan features, check for bugs, etc.  In response, we've decided to make the recordings
of some of these Code Review Meetings public!  They will be posted on YouTube on the
[Microsoft Visual Studio official channel][], and can be found in [this playlist][].

[Microsoft Visual Studio official channel]: https://www.youtube.com/user/VisualStudio
[this playlist]: https://youtube.com/playlist?list=PLReL099Y5nRffygixwNJhENbYxhuJL6Ei

# Videos
| Pull Request for Review | Review Date | YouTube Video Link |
|           :--           |     :-:     |        :-:         |
| [#1546][]: Prepare the `constexpr` machinery<br>needed for `string` and `vector`                            | 2021-01-14 | https://youtu.be/FUzrnHEiFI0 |
| [#1564][]: `<syncstream>`: implement<br>`basic_syncbuf` and `basic_osyncstream`                             | 2021-01-28 | https://youtu.be/dajUiLUeIas |
| [#1564][] (part 2): `<syncstream>`: implement<br>`basic_syncbuf` and `basic_osyncstream`                    | 2021-02-04 | https://youtu.be/bVi1xjo5RbY |
| [#1629][]: `<variant>`: [P0608R2][] Improving<br>`variant`'s converting constructor/assignment              | 2021-02-11 | https://youtu.be/OyJVxNSyp70 |
| [#1502][]: [P0980R1][] `constexpr` `std::string`                                                            | 2021-02-18 | https://youtu.be/cwES3Keg58s |
| [#1671][]: `<chrono>`: C++20 clocks,<br>`clock_cast`, `tzdb::leap_seconds`                                  | 2021-03-04 | https://youtu.be/WX3OmVu4lAs |
| [#1723][]: Loading `time_zone` and `time_zone_link` names                                                   | 2021-03-11 | https://youtu.be/MODhhr7m-5s |
| [#1772][]: More optimizations for contiguous iterators                                                      | 2021-03-25 | https://youtu.be/mxD76vhsbkA |
| [#1834][]: `<format>` assumes strings<br>are encoded in the active code page                                | 2021-04-15 | https://youtu.be/T4uzpkjMJX4 |
| [#1771][]: Cleanup `vector` a bit                                                                           | 2021-04-29 | https://youtu.be/lN21eGSJfdU |
| [#1877][]: Conditionally Borrowed Ranges                                                                    | 2021-05-13 | https://youtu.be/kuW9IB63MDU |
| [#1810][]: Optimizations for unreachable sentinels                                                          | 2021-05-20 | https://youtu.be/QwAuibCoxmg |
| [#1131][]: Specialize `find` and `count` for `vector<bool>`                                                 | 2021-06-03 | https://youtu.be/AFQsXKL5pEY |
| [#1994][]: Implement [P1425R4][] iterator<br>range constructors for `stack` and `queue`                     | 2021-06-17 | https://youtu.be/txh3c7n9-M8 |
| [#1588][]: `<chrono>`: make `system_clock::now()` and<br>`file_clock` aware of Windows leap second handling | 2021-06-24 | https://youtu.be/c7DT28TV0AY |
| [#2019][]: `<functional>`: Implement `invoke_r`                                                             | 2021-07-08 | https://youtu.be/uEqP6Lg91vY |
| [#2029][]: Implement [P0448R4][] `spanstream`                                                               | 2021-07-22 | https://youtu.be/-5lp8Ak4SG4 |
| [#2038][]: Implement [P2328R1][] `join_view`<br>Should Join All Views Of Ranges                             | 2021-07-29 | https://youtu.be/SnA5-aNES78 |
| [#2029][] (part 2): Implement [P0448R4][] `spanstream`                                                      | 2021-08-05 | https://youtu.be/DUYym8072Zc |
| [#2032][]: [P1518R2][] Stop Overconstraining<br>Allocators In Container Deduction Guides                    | 2021-08-19 | https://youtu.be/I3QIr7ho3qc |
| [#2158][]: Extend `memcpy`, `memmove`,<br>and `memcmp` optimizations                                        | 2021-09-02 | https://youtu.be/aQ4isF4f0bY |
| More reviews...                                                                                             | ...        | Coming soon...               |
| [#2619][]: Implement [P2441R2][] `views::join_with`                                                         | 2022-03-31 | Coming soon...               |

[#1131]: https://github.com/microsoft/STL/pull/1131
[#1502]: https://github.com/microsoft/STL/pull/1502
[#1546]: https://github.com/microsoft/STL/pull/1546
[#1564]: https://github.com/microsoft/STL/pull/1564
[#1588]: https://github.com/microsoft/STL/pull/1588
[#1629]: https://github.com/microsoft/STL/pull/1629
[#1671]: https://github.com/microsoft/STL/pull/1671
[#1723]: https://github.com/microsoft/STL/pull/1723
[#1771]: https://github.com/microsoft/STL/pull/1771
[#1772]: https://github.com/microsoft/STL/pull/1772
[#1810]: https://github.com/microsoft/STL/pull/1810
[#1834]: https://github.com/microsoft/STL/pull/1834
[#1877]: https://github.com/microsoft/STL/pull/1877
[#1994]: https://github.com/microsoft/STL/pull/1994
[#2019]: https://github.com/microsoft/STL/pull/2019
[#2029]: https://github.com/microsoft/STL/pull/2029
[#2032]: https://github.com/microsoft/STL/pull/2032
[#2038]: https://github.com/microsoft/STL/pull/2038
[#2158]: https://github.com/microsoft/STL/pull/2158
[#2619]: https://github.com/microsoft/STL/pull/2619

[P0448R4]: https://wg21.link/P0448R4
[P0608R2]: https://wg21.link/P0608R2
[P0980R1]: https://wg21.link/P0980R1
[P1425R4]: https://wg21.link/P1425R4
[P1518R2]: https://wg21.link/P1518R2
[P2328R1]: https://wg21.link/P2328R1
[P2441R2]: https://wg21.link/P2441R2

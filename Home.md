Version 0.2
- Enable C++14 in the project
- Add external library for logging (spdlog)
- Faster compilation of external projects by disabling updates
- Add variables to track external projects and dependencies properly
- Use gcc-4.9 for travis
- Add memory checking using valgrind when running unit tests
- Activate running hfcca and cpplint from travis
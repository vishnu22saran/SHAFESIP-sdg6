# Industry-Style C++ Project Workflow (`v2`)

A 13-slide presentation (`Industry_Style_CPP_Project_Workflow-v2_2.pptx`) showing how software engineering teams transition from single-file classroom C++ assignments to collaborative, cross-platform, production-ready applications.

## Overview

Real-world C++ teams rely on repeatable structure, automation, and memory safety rather than ad-hoc compilation. This deck breaks down a 6-step engineering workflow from initial design to release.

## What's Inside

- **The Big Picture:** Why monolithic files break down in teams and how clear layout, cross-platform builds, and early bug detection scale.
- **Project Structure:** Standard folder layout using `include/` (`.hpp` headers), `src/` (`.cpp` implementations), `tests/` (GoogleTest/Catch2), `build/` (Git-ignored binaries), and `.github/workflows/` (CI automation).
- **Step 1 — Design & Safe Memory:** Interface-first planning, RAII, `std::unique_ptr`, `std::string_view`, and avoiding manual `new`/`delete`.
- **Step 2 — Smart Building:** Out-of-source `CMakeLists.txt` builds for Windows, Linux, and macOS with strict compiler warnings (`-Wall -Wextra -Werror`).
- **Step 3 — Safe Coding Workflow:** Isolated Git feature branches, small focused commits, and keeping `main` stable.
- **Step 4 — Automated Safety Guards:** `clang-format`, `clang-tidy`, AddressSanitizer (ASan), and UndefinedBehaviorSanitizer (UBSan).
- **Step 5 — Verification:** Test coverage pyramid, edge-case testing, regression protection, and running suites via `ctest`.
- **Step 6 — Teamwork & Shipping:** Pull requests, GitHub Actions CI, and human peer review.
- **Comparison & Takeaways:** Side-by-side contrast of college assignments vs. industry projects, plus four habits to adopt immediately.

## Suggested Repository Topics

`cpp` `modern-cpp` `cmake` `raii` `clang-tidy` `clang-format` `sanitizers` `unit-testing` `github-actions` `workflow`

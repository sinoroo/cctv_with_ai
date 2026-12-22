---
description: Run the full 4K RTSP CCTV VMS AI harness workflow (Architect -> Media/UI -> QA Build).
---

Execute the following multi-agent harness pipeline for the user's request ($ARGUMENTS):
1. Delegate to `@architect` to design or update `src/core/` interfaces and `CMakeLists.txt`.
2. Delegate in parallel to `@media-engineer` (RTSP/FFmpeg/recording) and `@ui-engineer` (Qt6 QML layouts).
3. Delegate to `@qa-build` to run `cmake --build build` and report any compiler or memory issues.
4. If build fails, route the exact error lines back to the responsible agent (up to 3 retries).

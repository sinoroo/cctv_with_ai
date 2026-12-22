# CCTV Monitoring Program (4K RTSP VMS) - Project Context

## Project Goal
Linux 및 Windows에서 동시 실행되는 **4K 다채널 RTSP 수신·저장·동적 레이아웃 렌더링 CCTV 모니터링 프로그램(VMS)** 개발.

## Tech Stack
- **Language / Standard:** C++20
- **UI & Cross-Platform:** Qt 6 (QML + C++), RHI (Vulkan / Direct3D 11 / OpenGL) 제로카피 렌더링
- **Media Pipeline:** FFmpeg (`libavformat`, `libavcodec`, `libavutil`, `libswscale`)
  - HW 가속 디코딩: Linux `VA-API` / `NVDEC`, Windows `D3D11VA` / `NVDEC`
- **Storage:** 무손실 Stream Copy (Remuxing) 5분 단위 청크 저장(`.mp4`/`.mkv`) + SQLite 인덱스
- **Build System:** CMake 3.22+ (Linux: GCC/Ninja, Windows: MSVC)

## Harness Rules (Claude Code Sub-Agents)
1. 모든 아키텍처 변경은 `@architect` 에이전트를 통해 `src/core/` 헤더 인터페이스를 먼저 고정한다.
2. RTSP 수신·HW 디코딩·저장 로직은 `@media-engineer`, Qt/QML 레이아웃(`1x1`, `2x2`, `3x3`, `1+5`, `4x4`)은 `@ui-engineer`가 병렬로 구현한다.
3. 코드 작성 후 반드시 `@qa-build` 에이전트로 CMake 빌드 및 ASan 체크를 통과해야 한다.

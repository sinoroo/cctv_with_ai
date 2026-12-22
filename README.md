# CCTV Monitoring Program (4K RTSP VMS) - VS Code + Claude Code Harness

VS Code 환경에서 **Claude Code** 서브에이전트(`.claude/agents/`)와 슬래시 커맨드(`.claude/commands/`)로 4K 다채널 RTSP CCTV 모니터링 프로그램을 개발하기 위한 하네스 패키지입니다.

## 사용 방법
1. 압축을 풀고 VS Code로 `cctv-harness-claude-vscode` 폴더를 엽니다.
2. 권장 확장 프로그램(`anthropic.claude-code`, `ms-vscode.cmake-tools`, `theqtcompany.qt-qml` 등)을 설치합니다.
3. VS Code 터미널 또는 Claude Code 패널에서 아래 명령으로 하네스 팀을 실행합니다:
   ```text
   /run-harness 4K RTSP 수신 및 2x2/3x3/1+5 레이아웃 전환 기능 구현
   ```
   또는 특정 에이전트만 직접 호출할 수 있습니다:
   ```text
   @architect src/core/IRtspStream.h 인터페이스 설계해 줘
   @media-engineer FFmpeg VA-API/D3D11VA HW 디코더 구현해 줘
   @ui-engineer Qt6 QML 동적 그리드 레이아웃 만들어 줘
   @qa-build CMake 빌드 및 ASan 검사 돌려줘
   ```

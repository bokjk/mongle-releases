<h1 align="center">몽글 · Mongle</h1>

<p align="center">
  <b>코딩 에이전트가 일하면 몽글도 노트북을 펴요.</b><br>
  Claude Code나 Codex에 맡긴 일이 끝나면, 화면 한쪽에서 폴짝 뛰며 어느 프로젝트가 끝났는지 알려줘요.
</p>

<p align="center">
  <img src="assets/working.gif" width="128" alt="보영이 노트북을 두드리는 작업 중 동작">
  <img src="assets/happy-done.gif" width="128" alt="작업이 끝나자 보영이 기뻐서 점프하는 동작">
</p>

<p align="center">
  <strong><a href="https://github.com/bokjk/mongle-releases/releases/latest">Windows용 몽글 받기</a></strong>
  &nbsp;·&nbsp;
  <strong><a href="https://github.com/bokjk/mongle-releases/releases/tag/linux-v0.8.19">Linux 미리보기 받기</a></strong>
</p>

## 미니 펫도 같이 일해요

Windows에서 서브에이전트가 작업을 맡으면 선택한 캐릭터를 닮은 작은 펫이 옆에 나타나요. 두 작업이 동시에 진행되면 두 마리가 각자 노트북을 두드리고, 자기 일이 끝난 펫부터 한 마리씩 돌아가요.

<p align="center">
  <img src="assets/mini-pets-working.gif" width="302" alt="인절미 옆에 미니 인절미 두 마리가 차례로 나타나 함께 타이핑하고 한 마리씩 떠나는 예시">
</p>

## 캐릭터

캐릭터 메뉴에서 함께 일할 친구를 고르세요. 손그림 친구 **포슬**과 **인절미**에게는 노트북을 펴고, 산책하고, 졸다가 잠드는 모습까지 각각 21개 동작이 있어요.

| 포슬 | 인절미 |
|:---:|:---:|
| <img src="assets/poseul-idle.gif" width="112" alt="포슬"> | <img src="assets/injeolmi-idle.gif" width="112" alt="인절미"> |
| 살구색 푸들 | 골든리트리버 |

| 보영 | 호랑 | 룽지 |
|:---:|:---:|:---:|
| <img src="assets/idle.gif" width="82" alt="보영"> | <img src="assets/horang-idle.gif" width="82" alt="호랑"> | <img src="assets/rungji-idle.gif" width="82" alt="룽지"> |
| 애프리콧 푸들 | 아기 호랑이 | 시바 |

| 초코 | 깍지 |
|:---:|:---:|
| <img src="assets/choco-idle.gif" width="82" alt="초코"> | <img src="assets/kkakji-idle.gif" width="82" alt="깍지"> |
| 블랙 앤 탄 시바 | 블랙 앤 크림 말티푸 |

## 설치

### Windows 10 · 11 (x64)

1. [Windows 최신 릴리스](https://github.com/bokjk/mongle-releases/releases/latest)의 **Assets**에서 이름이 `Mongle-Setup-`으로 시작하는 `.exe`를 받으세요. 0.8.20에서는 `Mongle-Setup-0.8.20.exe`입니다.
2. 설치 파일을 실행하세요. 기존 설치본을 수동으로 업데이트한다면 트레이에서 몽글을 종료한 뒤 실행하세요. 이전에 모든 사용자용으로 설치했다면 관리자 권한이 필요합니다.
3. 다음 업데이트부터는 다운로드가 끝나면 펫 카드나 트레이에서 **설치 후 재시작**을 선택하세요.

현재 Windows 베타는 코드 서명이 없어 설치할 때 SmartScreen 안내가 표시될 수 있습니다.

### Linux 미리보기 (X11 · XWayland)

1. [Linux 0.8.19 미리보기](https://github.com/bokjk/mongle-releases/releases/tag/linux-v0.8.19)에서 압축 파일을 받으세요. `uname -m`이 `x86_64`이면 [x64용 tar.gz](https://github.com/bokjk/mongle-releases/releases/download/linux-v0.8.19/Mongle-0.8.19-linux-x64.tar.gz), `aarch64`이면 [ARM64용 tar.gz](https://github.com/bokjk/mongle-releases/releases/download/linux-v0.8.19/Mongle-0.8.19-linux-arm64.tar.gz)를 선택하세요.
2. 압축을 풀고 `install.sh`가 있는 폴더에서 `sh install.sh`를 실행하세요. 현재 사용자 계정에 설치되므로 `sudo`는 필요하지 않습니다.
3. 애플리케이션 메뉴에서 **Mongle**을 여세요. Claude Code와 연결하려면 몽글의 **고급** 메뉴에서 연동을 켠 뒤 Claude Code를 다시 여세요.

화면 합성을 지원하는 X11 또는 XWayland 데스크톱이 필요합니다. Linux 설치본은 미리보기 채널에서 업데이트를 받습니다. 미니 펫과 승인 카드는 현재 Windows에서 사용할 수 있습니다.

## 몽글과 지내기

- **작업 보기** · Claude Code, Codex, GJC, OMO와 함께 쓸 수 있어요. **최근 활동**을 열면 프로젝트별로 어떤 작업이 시작됐고 언제 끝났는지 볼 수 있어요.
- **남은 사용량 보기** · 작은 사용량 위젯에 Codex와 Claude의 남은 한도와 다음 갱신 시각이 표시돼요.
- **펫과 놀기** · 에이전트를 쉬게 한 날에도 몽글을 클릭하거나 끌어 보세요. 커서를 따라 고개를 돌리고, 조용해지면 하품하다 잠들어요.
- **언어 바꾸기** · Windows 트레이 메뉴에서 한국어, English, 日本語, 简体中文, 繁體中文 중 편한 언어를 선택하세요.

<p>
  <img src="assets/dragged.gif" width="76" alt="들어 올리자 대롱대롱 매달린 보영">
  <img src="assets/zoomies.gif" width="76" alt="신나서 달리는 보영">
  <img src="assets/sleeping.gif" width="76" alt="몸을 웅크리고 자는 보영">
</p>

<details>
<summary>PC 상태 카드와 Windows 부스트</summary>

![테스트 데이터로 표시한 PC 상태 카드](assets/pc-status.png)

설정에서 캐릭터와 PC 상태 카드를 각각 켜거나 끌 수 있어요. 카드에서 CPU·메모리 상태를 확인하고, 원하는 위치로 끌어 옮기세요.

Windows에서는 Microsoft PC Manager(Store판)를 설치하고 초기 설정을 마치면 카드에서 임시파일 용량을 확인하고 부스트를 요청할 수 있어요. 정리는 PC Manager가 수행합니다. 선택 사항인 **PC Manager 백그라운드 연동 (실험)**을 켜면 인증 없는 로컬 진단 포트가 열려 다른 로컬 프로세스도 접근할 수 있습니다. 연결을 닫으려면 같은 옵션을 끄세요. 0.8.20에서는 재부팅 후 PC Manager 홈이 먼저 열린 경우에도 그 창을 통해 부스트를 요청할 수 있습니다.

</details>

## 프라이버시

에이전트 활동은 내 컴퓨터에서 감지합니다. 몽글 자체 서버로 세션 내용, 파일 내용, 키 입력을 보내지 않습니다. Windows의 타이핑 반응은 기본으로 꺼져 있고, 켜도 입력 시각만 사용합니다. 사용량 위젯은 로컬 로그인 정보로 OpenAI·Anthropic의 공식 API에 남은 한도를 조회합니다. 앱은 업데이트 확인과 다운로드에도 네트워크를 사용합니다.

[버전별 변경 내역](https://github.com/bokjk/mongle-releases/releases) · [버그 제보와 기능 제안](https://github.com/bokjk/mongle-releases/issues)

<details>
<summary>English · Downloads and features</summary>

Mongle is a desktop pet for people who work with coding agents. It opens a laptop when your agent starts working and jumps when the project finishes. Choose from seven companions, including Poseul the apricot poodle and Injeolmi the golden retriever. On Windows, tiny copies of your pet type alongside it while subagents work and leave as each task finishes.

- **Windows 10/11 x64** — Open the [latest Windows release](https://github.com/bokjk/mongle-releases/releases/latest) and run the Mongle Setup executable under **Assets**. For a manual upgrade, quit Mongle from the tray first.
- **Linux x64 or ARM64** — Download the archive for your CPU from the [Linux preview](https://github.com/bokjk/mongle-releases/releases/tag/linux-v0.8.19), extract it, and run `sh install.sh` as your normal user. Launch **Mongle** from the applications menu. A compositing X11 or XWayland desktop is required.

</details>

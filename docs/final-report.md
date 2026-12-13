# ChessMate — 객체 지향 프로그래밍 팀 프로젝트 최종 보고서

> **ChessMate**는 체스를 처음 배우는 사람도 쉽게 규칙을 익히고(**레슨**), 문제를 풀며 감각을 키우고(**퍼즐**), 컴퓨터나 친구와 직접 대국할 수 있는(**AI 대전 · 로컬 2인 대전**) Java 데스크톱 프로그램입니다.

## 프로젝트 기본 정보

| 항목 | 내용 |
| --- | --- |
| 프로젝트명 | **ChessMate** (`chess-trainer`) |
| 교과목명 | `[교과목명 입력]` |
| 담당 교수 | `[담당 교수님 성함 입력]` |
| 팀명 | **OOP Team A** (`com.oopteama.chess`) |
| 팀원 (7명) | **고현영**(팀장), **권창민**(보고서), **김민재**, **김지훈**, **이관후**, **이남주**, **정혁** |
| 개발 기간 | `2026-10-26 ~ 2026-12-13` (9주차 ~ 14주차) |
| 제출일 | `[YYYY-MM-DD]` |
| GitHub 저장소 | https://github.com/OOP-TeamA/chess-trainer (기준 브랜치: `main`) |
| 개발 환경 | Java 25, Gradle 9.5.0 Wrapper, Swing + FlatLaf 3.7.2, Gson 2.13.1, JUnit 6.0.1 |

---

## 1. 프로젝트 소개

### 1.1 만든 이유와 목표

체스를 처음 배우려 할 때 인터넷에 있는 많은 체스 사이트는 회원가입이 필요하거나, 튜토리얼·퍼즐·AI 대전이 따로 흩어져 있어 불편합니다. 또한 컴퓨터 엔진이 추천 수를 알려 주더라도 점수(`+1.2`, `-3.4` 등)만 숫자로 보여 줄 뿐, **"왜 이 수가 좋은 수인지, 왜 두면 위험한지"**를 초보자가 바로 이해하기 어렵습니다.

우리 팀은 객체 지향 프로그래밍(OOP) 수업에서 배운 **상속, 다형성, 캡슐화, 인터페이스, 디자인 패턴**을 실제 프로그램에 적용해 보면서 다음 세 가지 목표를 이루고자 **ChessMate**를 만들었습니다.

1. **객체 지향 설계 원칙을 지킨 깔끔한 코드**: 체스 기물을 부모 클래스(`Piece`)에서 상속받아 구현하고, 체스판 규칙(`model`)과 화면(`ui`)·파일 저장(`data`)을 서로 섞이지 않게 분리했습니다.
2. **이유까지 알려 주는 체스 학습 기능**: 기본 튜토리얼 8개·오프닝 6개 레슨, 정답 수순이 하나만 아니어도 메이트를 만들면 맞혀 주는 N수 메이트 퍼즐, 그리고 마우스를 올리면 좋은 수·나쁜 수인 이유를 애니메이션으로 설명해 주는 **수 설명 기능**을 구현했습니다.
3. **인터넷 없이 바로 실행되는 데스크톱 앱**: Java Swing과 FlatLaf 라이브러리를 사용해 다크 브라운·골드 테마 화면을 만들었고, 모든 기능을 41개의 자동화 테스트로 검증했습니다.

### 1.2 전체 규모 한눈에 보기

| 구분 | 수치 | 설명 |
| --- | --- | --- |
| 패키지 수 | **11개** | `com.oopteama.chess` 루트 포함 |
| 소스 파일 수 | **67개** | 규칙/기물(18), AI(6), 레슨/퍼즐(6), 저장(4), 서비스(1), 화면/제어/부품(31), 시작점(1) |
| 테스트 파일 수 | **11개** | 총 **41개 테스트** (전체 통과, 실행 시간 5.372초) |
| 레슨 콘텐츠 | **14개 (총 43단계)** | 기본 튜토리얼 8개(20단계) + 유명 오프닝 6개(23단계) |
| 퍼즐 콘텐츠 | **16문제** | 자유 N수 메이트 10문제 + 전술 6문제 |

---

## 2. 팀원 역할 분담 및 개발 히스토리 (9~14주차)

> 9주차부터 14주차까지의 실제 회의록과 중간점검 피드백을 반영하여 정리한 팀 역할 및 개발 진행 과정입니다. (학번, 기여도, 개인 회고란은 제출 전 직접 채워 넣을 수 있도록 비워 두었습니다.)

### 2.1 팀원별 역할 분담

| 성명 | 학번 | 파트 및 역할 | 담당 영역 및 최종 산출물 | 기여도(%) |
| --- | --- | --- | --- | :---: |
| **고현영** | `[학번]` | **팀장 · 프론트 1** | 메인 화면 틀(사이드바·메뉴 레이아웃) 구현 / **최종 발표 자료 담당** | `[%]` |
| **김지훈** | `[학번]` | **프론트 2** | 학습 화면(레슨·퍼즐 화면 UI) 구현 / **시연 영상 제작 담당** | `[%]` |
| **정혁** | `[학번]` | **프론트 3 · 서기** | 기보 표시 및 체스 용어 구성 / **주차별 회의록 서기** | `[%]` |
| **김민재** | `[학번]` | **백엔드 1** | 체스 핵심 규칙 및 기물 모델(`model`, `model.piece`) 구현 | `[%]` |
| **이남주** | `[학번]` | **백엔드 2** | 사용자 프로필·설정·JSON 파일 저장(`data`) 구현 | `[%]` |
| **이관후** | `[학번]` | **백엔드 3** | 컴퓨터 AI 탐색·대국 로직(`ai`, `Game`) 구현 | `[%]` |
| **권창민** | `[학번]` | **프론트 &amp; 백 통합** | 프론트–백엔드 통합, 중간점검 이후 API 경계 분리·리팩터링 / **최종 보고서 담당** | `[%]` |

### 2.2 주차별 개발 진행 기록 (9주차 ~ 14주차)

| 주차 | 일시 / 장소 | 주요 회의 및 진행 내용 | 결정 사항 및 결과물 |
| :---: | --- | --- | --- |
| **9주차** | `2026-10-26`<br/>강의실 8001 | **주제 선정 및 역할 분배** — 전연령 대상 체스 학습 프로그램 기획 (상황 부여형 튜토리얼, 유명 오프닝 체험, AI 대전 포함) | 팀장·프론트(3)·백(3)·통합(1)·서기 역할 확정 |
| **10주차** | `2026-11-02`<br/>강의실 8304 | **기능 명세서 및 세부 역할 확정** — 기능 요구사항 정리, 추가 기능 회의, 디스코드(Discord) 협업 방식 결정 | 프로필·로그인(다중 프로필 전환) 기능 명세 추가 |
| **11주차** | `2026-11-09`<br/>디스코드 온라인 | **진척도 공유 및 세부 규약 통일** — 오류 처리와 파일 포맷 에러 시 반환 값 결정, 프론트 UI 디자인 초안 확정 | `11/15`까지 첫 프로토타입 개발 완료 목표 수립 |
| **12주차** | `2026-11-16`<br/>8강 3층 팀플실 | **중간점검 및 교수님 피드백 수렴** — ① 백엔드 구조 단순화·재활용성 개선, ② 텍스트 축소·시각 효과 추가, ③ 초심자 배려 기능 필요 | `11/17` `refactor/backend-reset` 착수, 구조 대개편 및 수 설명 신설 결정 |
| **13주차** | `2026-11-23`<br/>강의실 8001 | **개편 기능 완성 확인 및 UI 마무리** — 대폭 수정한 프로그램 기능 점검, 발표 자료(고현영)·시연 영상(김지훈)·보고서(권창민) 분담 | `11/25`까지 폰트 크기·UI·테마·OX 표시 크게 보완하기로 결정 |
| **14주차** | `11/25 ~ 12/13`<br/>`main` 통합 | **최종 다듬기 및 통합 검증** — `11/25` UI·글꼴 확대 반영, `fix/lesson-opening-feedback` 수정 및 `main` 브랜치 병합 | 11개 테스트 파일 **41개 테스트 100% 통과**, 최종 산출물 완성 |

### 2.3 중간점검(12주차) 피드백과 구조 대개편 스토리

11주차까지 빠르게 첫 프로토타입을 완성하는 과정에서 팀원 여러 명이 각자 기능을 나누어 구현하다 보니, **초기 백엔드와 UI가 뒤섞이고 구조가 중구난방**이 되는 문제가 나타났습니다. 또한 초기 화면은 규칙과 힌트를 긴 글로 설명하는 비중이 커서, 체스를 처음 접하는 사용자가 보드를 보면서 직관적으로 익히기 어려웠습니다.

12주차 중간점검(`2026-11-16`)에서 교수님께 받은 **3가지 핵심 피드백**을 계기로 우리 팀은 기능을 무작정 늘리기보다 구조를 처음부터 정리하기로 결단했고, 바로 다음 날(`2026-11-17`) `refactor/backend-reset` 브랜치에서 **구 백엔드를 정리하고 UI–백엔드 경계를 분리**하는 대개편을 단행했습니다.

```mermaid
flowchart LR
    W9["9~11주차<br/>주제 선정 · 명세 확정<br/>첫 프로토타입 구현 (11/15)"]
    W12["12주차 중간점검 (11/16)<br/>교수님 3대 피드백<br/>구조 단순화 · 시각화 · 초심자 배려"]
    REF["12~13주차 대개편 (11/17~)<br/>refactor/backend-reset<br/>ChessBackend 경계 분리 · MoveAdvisor"]
    W13["13~14주차 (11/23~12/13)<br/>폰트·UI·테마·OX 표시 확대 (11/25)<br/>41개 자동화 테스트 100% 검증"]

    W9 --> W12 --> REF --> W13
```

| 중간점검 및 마무리 피드백 | 개편 전 (11주차 프로토타입) | 개편 후 (12~14주차 최종 버전) |
| --- | --- | --- |
| **1. 백엔드 구조 대폭 변경**<br/>*"더 단순하고, 직관적이고, 재활용 가능한 구조로"* | 기능별로 구현이 흩어져 있어 UI와 도메인 로직 경계가 모호하고 재사용이 어려움 | `refactor/backend-reset`을 통해 `Piece`←`SlidingPiece`/`StepPiece`/`Pawn`, `TrainingSession`, `ChessBackend`(단일 창구)로 재편하고 View–Controller 완전 분리 |
| **2. 시각적 효과 추가 (텍스트 제거)**<br/>*"텍스트 대거 제거, 이동 칸 하이라이트·이미지로 전달"* | 문제 힌트와 안내를 긴 설명 문장 위주로 전달해 체스판이 한눈에 안 들어옴 | `BoardPanel` 이동 가능 칸 점/고리·직전 수 강조·화살표(`ArrowPainter`)·`MoveAnimator` 슬라이드·벡터 `PiecePainter`로 보드 위에서 직접 표현 |
| **3. 초심자 배려 기능 부족**<br/>*"내가 둔 수가 왜 좋고 나쁜지 시각적 힌트 필요"* | 잘못 두었을 때 왜 나쁜 수인지 초보자가 스스로 파악할 방법이 부족함 | `MoveAdvisor` + `InsightPainter` 신설 (호버 시 판정·이유·상대 예상 응수 애니메이션), `RetryDialog` 불법 이동 원인 설명, 3단계 점진 힌트 및 킹 없는 연습판 제공 |
| **4. 13주차 UI 가독성 보완 (`11/25`)**<br/>*"폰트 크기 · UI · 테마 · OX 표시 더 크게"* | 글씨와 테마 대비, 완료/오답 표시가 작아 시연·학습 시 눈에 덜 띔 | `LessonScreen` 동적 폰트 확대, `PuzzleScreen` 해설 20pt 확대, 다크 브라운·골드 테마 대비 강화(WCAG 4.5↑), `✓`/`○` 상태 및 오답 적색 점멸 강화 |

---

## 3. 주요 기능 소개

### 3.1 화면별 기능 안내

| 화면 | 할 수 있는 일 | 관련 클래스 |
| --- | --- | --- |
| **홈** | 현재 사용자 이름과 총점 확인, 레슨·퍼즐·AI 전적 요약, 다음에 할 학습 자동 추천(안 끝낸 레슨 → 안 푼 퍼즐 → AI 대전), 4가지 모드 바로가기 | `HomeScreen`, `HomeController` |
| **레슨** | **기본 튜토리얼 8개**(폰~체크메이트, 총 20단계)와 **유명 오프닝 6개**(총 23단계) 직접 두며 배우기. 틀리면 횟수에 따라 힌트 제공, 못 가는 칸 누르면 이유 설명 창(`RetryDialog`) 표시 | `Lesson`, `LessonSession`, `LessonScreen`, `LessonController`, `RetryDialog` |
| **퍼즐** | **자유 N수 메이트 10문제**(정해진 수순이 아니어도 N수 안에 메이트하면 정답 인정)와 **전술 6문제** 풀기. 전체/체크메이트/전술 필터, 힌트, 무르기 지원 | `Puzzle`, `PuzzleSession`, `MateSolver`, `PuzzleScreen`, `PuzzleController` |
| **AI 대전** | **입문·초급·중급·상급 4단계** AI와 대국. 백/흑/무작위 진영 고르기, 힌트, 무르기, 기권, 난이도별 전적 자동 저장 | `ComputerPlayer`, `Difficulty`, `AiGameScreen`, `AiGameController` |
| **로컬 2인 대전** | 한 컴퓨터에서 두 사람이 번갈아 대국. 잡은 기물, 기보 기록, 무르기, 기권, 설정에 따라 차례마다 보드 자동 뒤집기 지원 | `LocalGameScreen`, `LocalGameController` |
| **프로필** | 여러 사용자 프로필 추가·전환·삭제(최소 1개 유지), 기록 초기화, 총점·퍼즐 정답률·AI 난이도별 승/무/패 표 확인 | `Profile`, `ProfileScreen`, `ProfileController` |
| **설정** | 체스판 색 테마 3종(`WALNUT`, `FOREST`, `SLATE`), 좌표 표시, 갈 수 있는 칸 점 표시, 수 설명 켜기/끄기, 직전 수 강조, 로컬 자동 뒤집기 설정 | `Settings`, `SettingsScreen`, `SettingsController` |

### 3.2 핵심 특징: 실시간 수 설명 기능

퍼즐·AI 대전·로컬 대전 화면에서 내 기물을 선택한 뒤 갈 수 있는 칸에 마우스를 올리면(또는 드래그하면), 프로그램이 그 수의 좋고 나쁨을 바로 분석해 화면에 보여 줍니다.

* **4단계 판정**: 가장 좋은 수와 점수를 비교해 **최선의 수**(초록), **좋은 수**(파랑), **아쉬운 수**(주황), **나쁜 수**(빨강)로 표시합니다.
* **이유와 애니메이션**: 상대 기물을 잡으면 `+점수`가 떠오르고, 옮긴 자리가 위험하면 상대가 다음에 둘 **예상 응수**가 점선 화살표와 함께 애니메이션으로 재생됩니다.

### 3.3 학습 콘텐츠와 점수 규칙

* **기본 튜토리얼 8개 (20단계)**: 폰(3) → 룩(3) → 비숍(2) → 나이트(3) → 퀸(2) → 킹과 체크(2) → 캐슬링·앙파상[^3](3) → 체크메이트 기초(2). 기물 이동만 집중해서 연습할 때는 킹이 없는 연습용 판(`sandbox: true`)도 지원합니다.
* **유명 오프닝 6개 (23단계)**: 백 진영 4개(이탈리안 게임, 루이 로페즈, 퀸즈 갬빗, 런던 시스템)와 흑 진영 2개(시실리안 디펜스, 프렌치 디펜스). 정답을 두면 상대가 정해진 수로 자동 응수합니다.
* **퍼즐 16문제**: 1수 메이트 4문제(`p01`~`p04`, 흑 차례 `p04` 포함), 2수 메이트 3문제(`p05`~`p07`), 3수 메이트 3문제(`p08`~`p10`), 전술 6문제(포크 2, 핀 1, 스큐어 1, 디스커버드 체크 1, 승진 1).
* **총점 계산 방법 (`Profile.totalScore()`)**:
  $$\text{총점} = (\text{완료한 레슨 수} \times 10) + (\text{해결한 퍼즐 수} \times 5) + (\text{AI 대전 승리 수} \times 3)$$

---

## 4. 프로그램 전체 구조 (패키지 설계)

### 4.1 계층 구조와 3가지 설계 약속

프로그램이 커질수록 UI 코드와 체스 규칙 코드가 뒤섞이기 쉽습니다. 우리 팀은 `refactor/backend-reset` 브랜치 작업을 통해 경계를 깔끔하게 정리하고, 아래 **3가지 설계 약속**을 끝까지 지켰습니다.

1. **아래 계층은 위 계층을 모릅니다.** 예를 들어 `model` 패키지는 화면(`ui`)이나 파일 저장(`data`) 클래스를 절대 `import`하지 않습니다.
2. **외부 라이브러리는 정해진 패키지에서만 씁니다.** 화면 라이브러리(Swing, FlatLaf)는 `ui`에서만, JSON 저장 라이브러리(Gson)와 파일 입출력은 `data`에서만 사용합니다. `model`·`ai`·`training`·`service`는 표준 Java 라이브러리만 씁니다.
3. **화면(View)과 컨트롤러(Controller)를 나눕니다.** `ui.screen`은 버튼을 배치하고 글자를 보여 주기만 하며, 버튼을 눌렀을 때 실제로 할 일은 `ui.controller`가 처리합니다.

```mermaid
flowchart TB
    Main["프로그램 시작 (Main)<br/>JsonStorage → ChessBackend → MainFrame 조립"]

    subgraph UI["화면 계층 · ui (Swing + FlatLaf 사용)"]
        UiBase["ui : MainFrame · ScreenId · Theme"]
        Ctrl["ui.controller : 이벤트 처리 · SwingWorker 제어 (11개)"]
        Screen["ui.screen : 화면 그리기 전용 View (8개)"]
        Comp["ui.component : 체스판 · 애니메이션 · 대화상자 (9개)"]
        UiBase --> Ctrl
        Ctrl --> Screen
        Ctrl --> Comp
        Screen --> Comp
    end

    Service["연결 창구 · service<br/>ChessBackend (퍼사드 · 변경 알림)"]

    subgraph Middle["기능 및 데이터 계층"]
        Training["training : 레슨 · 퍼즐 진행 (6개)"]
        AI["ai : 컴퓨터 AI · 메이트 · 수 설명 (6개)"]
        Data["data : 프로필 · 설정 · JSON 저장 (4개, Gson 사용)"]
    end

    subgraph Model["체스 규칙 계층 · model (순수 Java)"]
        Core["model : Board · Game · Rules · Fen · Notation (9개)"]
        Piece["model.piece : Piece ← 6종 기물 (9개)"]
        Core <--> Piece
    end

    Main --> Data
    Main --> Service
    Main --> UiBase
    UI --> Service
    Service --> Training
    Service --> AI
    Service --> Data
    Training --> AI
    Training --> Model
    AI --> Model
    Data --> Model
    Data --> Training
    Data --> AI
```

### 4.2 11개 패키지 역할 정리 (총 67개 클래스)

| 패키지 | 클래스 수 | 주요 클래스 | 역할 요약 |
| --- | :---: | --- | --- |
| `com.oopteama.chess` | 1 | `Main` | 저장소, 백엔드, 메인 창을 순서대로 생성해 프로그램 시작 |
| `com.oopteama.chess.model` | 9 | `Board`, `Game`, `Rules`, `Fen`, `Notation`, `Move`, `Position`, `Side`, `CastlingRights` | 체스판 상태, 대국 기록·무르기, 합법 수·체크·무승부 판정, FEN[^1]·SAN[^2] 변환 |
| `com.oopteama.chess.model.piece` | 9 | `Piece`, `SlidingPiece`, `StepPiece`, `King`, `Queen`, `Rook`, `Bishop`, `Knight`, `Pawn` | 기물 상속 계층 및 각 기물의 공격·이동 칸 계산 |
| `com.oopteama.chess.ai` | 6 | `ComputerPlayer`, `Difficulty`, `Evaluator`, `MateSolver`, `MoveAdvisor`, `MoveInsight` | AI 수 계산, N수 메이트 찾기, 수 설명 분석 |
| `com.oopteama.chess.training` | 6 | `TrainingSession`, `LessonSession`, `PuzzleSession`, `Lesson`, `LessonStep`, `Puzzle` | 레슨·퍼즐 진행 상태 관리 및 정답 채점 |
| `com.oopteama.chess.data` | 4 | `Storage`, `JsonStorage`, `Profile`, `Settings` | 저장 인터페이스, JSON 파일 읽기/쓰기, 점수·전적·설정 보관 |
| `com.oopteama.chess.service` | 1 | `ChessBackend` | 화면이 기능을 사용할 때 거치는 단일 창구 |
| `com.oopteama.chess.ui` | 3 | `MainFrame`, `ScreenId`, `Theme` | 메인 창과 왼쪽 메뉴 전환, 어두운 브라운·골드 테마 |
| `com.oopteama.chess.ui.screen` | 8 | `HomeScreen`, `LessonScreen`, `PuzzleScreen`, `GameScreen`, `AiGameScreen`, `LocalGameScreen`, `ProfileScreen`, `SettingsScreen` | 7개 화면의 모양을 그리는 View 클래스 |
| `com.oopteama.chess.ui.controller` | 11 | `ScreenController`, `HomeController`, `LessonController`, `PuzzleController`, `GameController`, `AiGameController`, `LocalGameController`, `ProfileController`, `SettingsController`, `BoardController`, `InsightLoader` | 버튼·마우스 이벤트 처리, 백그라운드 계산 실행 |
| `com.oopteama.chess.ui.component` | 9 | `BoardPanel`, `BoardGeometry`, `PiecePainter`, `MoveAnimator`, `ArrowPainter`, `InsightPainter`, `RoundedPanel`, `CollapsibleList`, `RetryDialog` | 체스판 그리기, 벡터 기물, 이동·설명 애니메이션, 다시 두기 창 |

---

## 5. 객체 지향 프로그래밍(OOP) 핵심 개념 적용

### 5.1 추상화와 상속 · 다형성

#### 1) 체스 기물 계층 (`model.piece`)
체스에는 킹, 퀸, 룩, 비숍, 나이트, 폰 6가지 기물이 있습니다. 모두 **"진영(`Side`)을 가지고, 이름·기호·가치가 있으며, 공격하는 칸(`attackedSquares`)을 계산한다"**는 공통점이 있으므로 최상위 추상 클래스 `Piece`를 만들었습니다.

특히 움직이는 방식이 비슷한 기물끼리 한 번 더 묶기 위해 **중간 추상 클래스 2개**를 두었습니다.
* **`SlidingPiece` (`Queen`, `Rook`, `Bishop`)**: 다른 기물에 막힐 때까지 한 방향으로 계속 미끄러지는 기물입니다. 자식 클래스는 방향 배열(`directions()`)만 알려 주면, 부모의 `attackedSquares()`가 반복문을 돌며 막히기 전까지의 칸을 대신 계산해 줍니다.
* **`StepPiece` (`King`, `Knight`)**: 정해진 상대 좌표로 한 번씩 뛰는 기물입니다. 자식 클래스는 오프셋 배열(`offsets()`)만 넘기면 됩니다.
* **`Pawn`**: 앞으로 가지만 잡을 때는 대각선으로 이동하고 앙파상[^3] 규칙까지 있어서, `Piece`를 직접 상속받아 `attackedSquares()`와 `movableSquares()`를 모두 자신에게 맞게 재정의(오버라이딩)했습니다.

```java
// SlidingPiece.java — 공통 슬라이딩 로직을 부모가 처리해 Queen, Rook, Bishop의 중복 코드를 제거
@Override
public List<Position> attackedSquares(Board board, Position from) {
    List<Position> result = new ArrayList<>();
    for (int[] direction : directions()) {
        Position next = from.offset(direction[0], direction[1]);
        while (next != null) {
            result.add(next);
            if (!board.isEmpty(next)) {
                break; // 기물에 막히면 그 칸까지만 공격합니다.
            }
            next = next.offset(direction[0], direction[1]);
        }
    }
    return result;
}
```

이처럼 다형성을 활용했기 때문에 `Rules`나 `Evaluator`는 칸에 놓인 기물이 정확히 어떤 클래스인지 `if-else`로 일일이 구분하지 않고 `piece.attackedSquares(...)`, `piece.value()`처럼 **같은 메서드를 불러도 기물마다 다르게 동작**하게 만들 수 있었습니다.

```mermaid
classDiagram
    direction TB
    class Piece {
        <<abstract>>
        -Side side
        +name()* String
        +symbol()* char
        +value()* int
        +attackedSquares(Board, Position)* List~Position~
        +movableSquares(Board, Position) List~Position~
        +create(char, Side)$ Piece
    }
    class SlidingPiece {
        <<abstract>>
        #directions()* int[][]
        +attackedSquares(Board, Position) List~Position~
    }
    class StepPiece {
        <<abstract>>
        #offsets()* int[][]
        +attackedSquares(Board, Position) List~Position~
    }
    class Queen {
        +value() 900
        #directions() 8방향
    }
    class Rook {
        +value() 500
        #directions() 4직선
    }
    class Bishop {
        +value() 330
        #directions() 4대각선
    }
    class King {
        +value() 20000
        #offsets() 주변 8칸
    }
    class Knight {
        +value() 320
        #offsets() L자 8칸
    }
    class Pawn {
        +value() 100
        +attackedSquares(...)
        +movableSquares(...)
    }

    Piece <|-- SlidingPiece
    Piece <|-- StepPiece
    Piece <|-- Pawn
    SlidingPiece <|-- Queen
    SlidingPiece <|-- Rook
    SlidingPiece <|-- Bishop
    StepPiece <|-- King
    StepPiece <|-- Knight
```

#### 2) 훈련 세션과 대국 화면/컨트롤러 상속
* **`TrainingSession` ← `LessonSession`, `PuzzleSession`**: 레슨과 퍼즐 모두 보드 상태, 힌트 표시(`revealHint`), 오답 횟수별 피드백(`applyWrongFeedback`), 상대 응수 예약 실행(`applyPendingReply`)이 공통으로 필요합니다. 공통 부분은 부모인 `TrainingSession`에 두고, 실제로 수를 채점하는 `submitMove()`만 자식 클래스가 다르게 구현했습니다.
* **`GameController` / `GameScreen`**: AI 대전과 로컬 2인 대전은 체스판, 선수 이름, 잡은 기물, 상태 문구, 기보 목록, 수 설명 기능이 똑같습니다. 공통 부분은 `GameController`와 `GameScreen`에 구현하고, AI 대전만의 기능(난이도·백그라운드 계산)과 로컬 대전만의 기능(자동 보드 뒤집기)만 자식 클래스에 추가했습니다.

```mermaid
classDiagram
    direction TB
    class TrainingSession {
        <<abstract>>
        #Board currentBoard
        #Move pendingReply
        +submitMove(Move)* AttemptResult
        +showHint()* void
        +applyPendingReply() boolean
    }
    class LessonSession {
        +submitMove(Move) AttemptResult
        +nextStep() void
    }
    class PuzzleSession {
        +submitMove(Move) AttemptResult
        +undo() boolean
    }

    class ScreenController {
        <<interface>>
        +view()* JComponent
        +onShow() void
        +onHide() void
        +onDataChanged() void
        +leaveWarning() String
    }
    class GameController {
        <<abstract>>
        #Game game
        #onBoardMove(Move)* void
        #humanToMove()* boolean
        #refreshScreen() void
    }
    class AiGameController
    class LocalGameController

    TrainingSession <|-- LessonSession
    TrainingSession <|-- PuzzleSession
    ScreenController <|.. GameController
    GameController <|-- AiGameController
    GameController <|-- LocalGameController
```

### 5.2 캡슐화와 불변 객체

1. **체스판 `Board`를 불변 객체[^5]로 설계한 이유**:
   `Board`의 모든 필드는 `private final`이며, `board.apply(move)`를 부르면 기존 `Board`를 수정하지 않고 새 `Board`를 만들어 돌려줍니다. 이 설계 덕분에 세 가지 문제를 깔끔하게 피할 수 있었습니다.
   * **AI 탐색 중 꼬임 방지**: AI가 여러 수 앞을 미리 둬 볼 때 판을 원래대로 되돌리다가 실수할 걱정이 없습니다.
   * **멀티스레드 안전성**: 백그라운드 스레드(`SwingWorker`[^17])가 AI 수나 수 설명을 계산하는 동안 사용자가 화면을 건드려도 계산 중인 `Board` 객체가 바뀌지 않습니다.
   * **쉬운 무르기**: `Game` 클래스는 이전 `Board`들을 리스트에 순서대로 쌓아 두었다가 마지막 항목만 꺼내면 무르기가 끝납니다.
2. **Java `record`[^6]와 입력값 검증**:
   `Position`, `Move`, `CastlingRights`, `MoveInsight`, `Lesson`, `Puzzle` 등 총 16개 클래스에 Java `record`를 사용했습니다. 특히 `Position`과 `Move`는 생성자 안에서 체스판 범위(0~7)를 벗어나거나 출발·도착 칸이 같으면 `IllegalArgumentException`을 내도록 막아 잘못된 데이터가 만들어지지 않게 했습니다.
3. **데이터 보호(방어적 복사)**:
   `Profile`은 완료한 레슨이나 퍼즐 기록을 외부에서 마음대로 바꿀 수 없도록 수정 불가 컬렉션(`Collections.unmodifiableSet/Map`)으로 감싸서 돌려주며, AI 전적 배열은 `.clone()`으로 복사본을 줍니다.

### 5.3 인터페이스 활용

* **`Storage` 인터페이스 (`data`)**: 데이터를 읽고 쓰는 약속만 정해 두었습니다. 실제 실행 시에는 JSON 파일로 저장하는 `JsonStorage`를 쓰고, 테스트(`ChessBackendTest`)에서는 파일 없이 메모리에만 저장하는 가짜 구현으로 바꿔 끼울 수 있어 저장 방식에 종속되지 않습니다(의존성 역전).
* **`ScreenController` 인터페이스 (`ui.controller`)**: 7개 화면 컨트롤러가 모두 같은 규칙(`view()`, `onShow()`, `onHide()`, `onDataChanged()`, `leaveWarning()`)을 구현합니다. 덕분에 `MainFrame`은 화면이 어떤 종류인지 몰라도 똑같은 코드로 화면을 전환하고 경고 창을 띄울 수 있습니다.

### 5.4 적용한 주요 디자인 패턴 3가지

1. **퍼사드 패턴 (Facade Pattern)[^7] — `ChessBackend`**:
   화면 컨트롤러가 `ComputerPlayer`, `MateSolver`, `MoveAdvisor`, `Storage`, `LessonSession` 등을 직접 찾아다니지 않고 `ChessBackend`라는 **단일 창구** 하나만 부르도록 단순화했습니다.
2. **옵저버 패턴 (Observer Pattern)[^8] — `ChessBackend.addChangeListener()`**:
   프로필을 바꾸거나 설정 체크박스를 누르면 `ChessBackend.saveAndNotify()`가 파일에 저장한 뒤 등록된 리스너(`MainFrame.onDataChanged()`)에게 알립니다. 알림을 받은 `MainFrame`은 사이드바 프로필 카드와 7개 화면 전체를 자동으로 새로 고칩니다.
3. **템플릿 메서드 패턴 (Template Method Pattern)[^9] — `SlidingPiece`, `TrainingSession`, `GameController`**:
   공통으로 반복되는 전체 흐름(틀)은 부모 클래스에 작성해 두고, 서로 달라지는 세부 동작(`directions()`, `submitMove()`, `onBoardMove()`)만 자식 클래스에서 채우도록 설계해 중복을 줄였습니다.

---

## 6. 핵심 기능 구현 원리

### 6.1 체스 규칙 처리 (`model`)

* **합법 수 계산 (`Rules.legalMoves`)**:
  먼저 각 기물의 이동 규칙(`movableSquares()`)으로 후보 수를 모은 뒤, 실제로 그 수를 둬 보았을 때(`board.apply(move)`) 내 킹이 공격받지 않는(`!isInCheck`) 수만 골라냅니다. 킹이 없는 튜토리얼 연습판(`sandbox`)에서는 킹 안전 검사를 건너뜁니다.
* **특수 규칙과 무승부 판정**:
  캐슬링(킹·룩 미이동, 사이 칸 공백, 체크 상태·지나가는 칸 피공격 금지), 앙파상[^3](바로 다음 차례에만 옆 칸의 폰 제거), 폰 승진(Q/R/B/N), 체크메이트, 스테일메이트[^4]를 모두 구현했습니다. 또한 기물 부족, 50수 규칙, 3회 동형 반복(실제로 앙파상이 가능한 상태까지 구분해 비교) 무승부까지 자동 판정합니다.
* **FEN[^1]과 SAN[^2] 기보**:
  `Fen`은 국면 문자열을 읽을 때 킹 개수(백·흑 각 1개), 끝줄 폰 금지, 캐슬링 권리 일치 여부까지 검사합니다. `Notation.toSan()`은 같은 종류의 기물 두 개가 같은 칸에 갈 수 있을 때 `Nbd7`처럼 출발 파일이나 랭크를 붙여 정확히 구분합니다.

### 6.2 컴퓨터 AI와 메이트 퍼즐 (`ai`)

* **미니맥스[^10] + 알파-베타 가지치기[^11] (`ComputerPlayer`)**:
  백은 점수가 커지는 쪽을, 흑은 작아지는 쪽을 고릅니다. 입문(`BEGINNER`)은 1수 앞만 보고 비슷한 상위 3개 수 중 하나를 랜덤으로 골라 일부러 실수도 하며, 초급(`EASY`, 2수)·중급(`MEDIUM`, 3수)·상급(`HARD`, 4수)은 탐색 깊이가 깊어집니다.
* **계산 속도를 높이는 수 정렬 (MVV-LVA[^12])**:
  무작정 모든 수를 계산하면 느려지므로, **비싼 상대 기물을 싼 내 기물로 잡는 수**와 폰 승진을 먼저 계산하도록 정렬해 알파-베타 가지치기가 더 많이 일어나게 했습니다.
* **국면 점수 계산 (`Evaluator`)**:
  기물 기본 점수(폰 100, 나이트 320, 비숍 330, 룩 500, 퀸 900)에 위치 보너스를 더합니다. 나이트·비숍은 중앙에 가까울수록 점수를 높게 주고, 폰은 전진할수록, 킹은 중앙에 나오면 위험하므로 점수를 조금 깎습니다.
* **잡기 정리 탐색 (`settle`, Quiescence Search[^13])**:
  수 설명처럼 정확한 점수가 필요할 때는 탐색 끝에 멈추지 않고 서로 잡는 수만 최대 6수 더 계산해, 당장 상대 폰을 공짜처럼 잡아 먹고 다음 수에 퀸을 잃는 착시를 막습니다.
* **자유 N수 메이트 풀기 (`MateSolver`)**:
  퍼즐에서는 정해진 한 가지 정답만 외우는 대신 AND-OR 탐색[^15]으로 **"상대가 어떻게 막아도 N수 안에 메이트되는지"** 직접 계산합니다. 체크를 거는 수를 먼저 검사하며, 계산이 길어져 화면이 멈추지 않도록 `1.5초(1,500ms)` 제한 시간을 두었습니다.

### 6.3 실시간 수 설명 (`MoveAdvisor`, `InsightPainter`)

`MoveAdvisor`는 현재 판에서 둘 수 있는 모든 수를 `3수 앞 + 잡기 정리`로 미리 계산해 두고, 가장 좋은 수와의 점수 차이(센티폰[^14] 단위)로 판정을 내립니다.

| 판정 | 최선의 수 대비 손해 점수 | 화면 표시 색상 |
| --- | --- | --- |
| **최선의 수 (`BEST`)** | `10` 이하 (폰 0.1개 이하) | 초록 (`#2EB872`) |
| **좋은 수 (`GOOD`)** | `50` 이하 (폰 0.5개 이하) | 파랑 (`#3B82F6`) |
| **아쉬운 수 (`INACCURATE`)** | `150` 이하 (폰 1.5개 이하) | 주황 (`#F59E0B`) |
| **나쁜 수 (`BAD`)** | `150` 초과 (폰 1.5개 이상 손해) | 빨강 (`#EF4444`) |

판정 후에는 7가지 규칙(체크메이트/스테일메이트, 기물 잡기/승진, 잡힐 위험/방어 사라짐, 상대 예상 응수, 아군 구출, 체크/포크[^16], 캐슬링·전개·중앙 차지)을 검사해 중요한 이유 최대 4개를 뽑아 줍니다. 이때 `withJosa()` 메서드로 기물 이름 끝 글자의 받침 유무를 확인해 `"룩을"`, `"나이트를"`처럼 자연스러운 한국어 문장을 만듭니다.

마우스를 올리면 `InsightPainter`가 시간 순서대로 애니메이션을 그립니다(0초: 도착 칸 빛남 및 기물 미리보기 이동 → 0.3초: 이유 화살표/고리 순서대로 등장 → 0.9초: 나쁜 수일 경우 상대의 예상 응수 점선 화살표 반복 재생). 설명 카드는 `cardTop()`이 중요한 칸을 덜 가리는 위쪽 또는 아래쪽에 자동으로 띄웁니다.

### 6.4 화면 동작과 파일 저장 (`ui`, `data`)

```mermaid
sequenceDiagram
    actor User as 사용자
    participant BC as BoardController
    participant AC as AiGameController
    participant Game as Game / Rules
    participant CB as ChessBackend
    participant AI as ComputerPlayer
    participant BP as BoardPanel

    User->>BC: 기물 클릭 또는 드래그
    BC->>Game: 둘 수 있는 칸인지 확인 (Rules)
    BC->>AC: onMove(move) 전달
    AC->>Game: game.play(move) (기보 기록 & 새 Board)
    AC->>BP: 체스판 다시 그리기 (MoveAnimator 0.25초 이동)
    Note over AC,AI: AI 계산 중 화면이 멈추지 않게 SwingWorker 사용
    AC->>CB: 백그라운드에서 chooseAiMove() 호출
    CB->>AI: 미니맥스 탐색 (취소 신호 확인)
    AI-->>AC: 계산 완료 → Swing EDT에서 AI 수 두기
    AC->>BP: AI 응수 애니메이션 재생
```

* **화면이 멈추지 않는 비동기 처리**: AI 계산(`AiGameController`)과 수 설명 계산(`InsightLoader`)은 Swing 화면 스레드(EDT)[^17]가 아닌 `SwingWorker`[^17] 백그라운드 스레드에서 실행합니다. 사용자가 계산 중에 새 대국을 누르거나 다른 메뉴로 이동하면 `AtomicBoolean` 취소 신호로 계산을 즉시 멈추고, 다시 돌아오면 중단됐던 차례를 이어서 진행합니다.
* **깔끔한 체스판 그래픽**: `PiecePainter`는 이미지 파일 없이 코드로 6종 기물을 `100×100` 크기의 벡터 그래픽[^18]으로 그려서 창 크기를 늘리거나 줄여도 흐려지지 않습니다.
* **안전한 JSON 파일 저장 (`JsonStorage`)**: 사용자 프로필과 설정은 `~/.chessmate/userdata.json`에 저장됩니다(`-Dchessmate.home` 옵션으로 위치 변경 가능). 저장할 때는 `userdata.json.tmp` 임시 파일에 먼저 다 쓴 뒤 한 번에 바꿔치기(원자적 저장[^19])해서, 저장 도중 프로그램이 꺼져도 기존 데이터가 깨지지 않습니다.

---

## 7. 테스트 및 검증 결과

우리 팀은 구현한 기능이 망가지지 않았는지 확인하기 위해 `./gradlew :app:test`로 실행하는 **11개 테스트 파일, 총 41개의 자동화 테스트**를 작성했습니다. Gradle 테스트 보고서(`app/build/reports/tests/test/index.html`, 실행 시각: `2026. 12. 13. 오후 7:33:48`) 기준 **41개 모두 통과(실패 0, 건너뜀 0, 총 5.372초)**했습니다.

### 7.1 주요 검증 항목

* **체스 규칙 정확도 (`Perft`[^20] & 명국 기보 검증)**: 표준 시작 국면에서 1~3수 뒤 가능한 모든 경우의 수(20 / 400 / 8,902개)와 특수 규칙이 섞인 `Kiwipete` 국면(1수 48개, 2수 2,039개)이 국제 표준 수치와 정확히 일치합니다. 또한 1858년 유명한 체스 경기인 Opera Game 33수 전체를 실행해 기보 표기(`Rd8#` 등)와 체크메이트·무르기가 맞는지 확인했습니다.
* **번들 콘텐츠 전수 검사**: 프로그램에 들어 있는 **레슨 14개(43단계)**와 **퍼즐 16개**를 처음부터 끝까지 자동으로 풀어 보고, 모든 문제가 오류 없이 클리어되는 것을 확인했습니다.
* **창을 띄우지 않는 화면 테스트**: `SwingUtilities.invokeAndWait`와 메모리 이미지(`BufferedImage`)를 이용해 7개 전체 화면과 3가지 체스판 테마(`WALNUT`, `FOREST`, `SLATE`), 수 설명 애니메이션, 골드 버튼 위의 글자 가독성(WCAG 명도 대비[^21] 4.5 이상)까지 자동 검증했습니다.

### 7.2 전체 테스트 결과 요약

| 테스트 파일 | 테스트 수 | 시간 | 확인한 내용 |
| --- | :---: | :---: | --- |
| `ChessRulesTest` | 6 | 0.042s | Perft 수 개수, 기물 다형성, 캐슬링·앙파상·승진, Opera Game 기보, 무승부, 연습판 |
| `ComputerPlayerTest` | 3 | 0.077s | 백/흑 1수 메이트, 중급 2수 메이트, 취소 처리, `MateSolver` 강제 메이트·최선 방어 |
| `MoveAdvisorTest` | 8 | 0.305s | 방어·교환·블런더·포크·무방비 아군 경고 문장 및 화살표 좌표, 20개 초기 수 분석 |
| `ChessBackendTest` | 5 | 0.247s | 14개 레슨·16개 퍼즐 전수 통과, 대체 메이트 경로·무르기, JSON 재시작 복원, 인메모리 저장소 교체 |
| `BoardPanelAnimationTest` | 3 | 0.037s | 클릭 이동 애니메이션 vs 드래그 즉시 배치, 연속 수 대기열, 특수 규칙 렌더링 |
| `InsightPainterTest` | 2 | 0.040s | 수 설명 애니메이션 전 시간대 렌더링 오류 없음, 나쁜 수 도착 칸 빨간색 빛남 확인 |
| `RetryDialogTest` | 2 | 0.002s | 아군 충돌·이동 방향·길 막힘 안내 문구 및 한국어 조사(`으로`/`로`) 구분 |
| `AiGameControllerTest` | 2 | 0.359s | AI 계산 중 다른 화면 갔다 돌아와도 계속 진행, 기권 버튼 두 번 눌러도 1패만 기록 |
| `BoardControllerTest` | 5 | 0.006s | 마우스 호버·드래그 수 설명, 아군 클릭 시 선택 전환, 잘못된 클릭 시 선택 유지 |
| `TrainingControllerTest` | 4 | 2.635s | 레슨·퍼즐 응수 대기 중 화면 이탈 복구, 골드 강조색 글자 명도 대비(4.5 이상) |
| `UiSmokeTest` | 1 | 0.780s | 3가지 보드 테마와 7개 전체 화면이 오류 없이 그려지는지 검사 |
| **합계 (11개 파일)** | **41** | **5.372s** | **41 / 41 통과 (성공률 100%)** |

---

## 8. 아쉬운 점, 향후 개선 방향 및 팀원 회고

### 8.1 현재 한계점과 앞으로 개선하고 싶은 점

1. **AI 탐색 속도와 깊이 한계**: `Board`를 매번 새로 복사하는 불변 객체[^5] 방식을 택해 코드가 안전하고 읽기 쉽지만, 계산량이 많아 상급 난이도를 4수 앞(`depth = 4`)으로 제한했습니다. 앞으로 이전에 계산한 국면을 기억해 두는 캐시(치환표)를 넣으면 같은 시간에 더 깊은 수까지 읽을 수 있습니다.
2. **단순한 국면 평가 점수**: 현재 `Evaluator`는 기물 점수와 중앙 위치 위주로만 점수를 매깁니다. 폰이 서로 고립되어 있는지, 킹 주변 폰 방패가 튼튼한지 등 체스 전략 요소를 추가하면 AI가 더 사람답게 둘 것입니다.
3. **수 설명의 복합 전술 확장**: 현재 `MoveAdvisor`는 포크[^16]나 무방비 기물 공격은 잘 설명하지만, 핀[^16]·스큐어[^16]·디스커버드 어택 같은 복잡한 전술 이유까지 자동으로 말로 풀어 주지는 못합니다. 이런 전술 탐지 규칙을 추가하면 학습 효과가 더 커질 것입니다.
4. **대국 기록 내보내기 및 시간 제한**: 현재는 프로그램 안에서 기보를 보는 기능만 있습니다. 앞으로 체스 표준 기보 파일(PGN)로 저장·불러오기 기능과 대국 시계(체스 클락), 같은 네트워크 내 친구와의 온라인 대전 기능을 추가해 보고 싶습니다.

### 8.2 결론

**ChessMate** 프로젝트는 11주차까지의 초기 구현이 복잡하게 얽히는 시행착오를 겪었지만, **12주차 중간점검 교수님 피드백을 계기로 구 백엔드를 과감히 정리(`refactor/backend-reset`)하고 초심자 중심의 시각적 학습 기능(`MoveAdvisor`, `InsightPainter`)을 보강**하면서 훨씬 단단한 프로그램으로 거듭났습니다. 객체 지향 프로그래밍 수업에서 배운 **상속, 다형성, 캡슐화, 인터페이스, 디자인 패턴**을 적용해 기물 규칙(`Piece`)과 화면(`ui`), 백엔드(`ChessBackend`)를 깔끔하게 분리해 둔 덕분에, 13주차 UI·글꼴 확대 작업과 막바지 버그 수정도 기존 규칙 코드를 망가뜨리지 않고 안정적으로 마칠 수 있었습니다.

### 8.3 팀원별 회고 (작성용)

| 성명 | 맡은 영역 | 개발하며 어려웠던 점, 해결 과정 및 느낀 점 |
| --- | --- | --- |
| **고현영** | 팀장 · 프론트 1 (화면 틀) · 발표 자료 | `[여기에 회고 내용을 작성하세요]` |
| **김지훈** | 프론트 2 (학습 화면) · 시연 영상 | `[여기에 회고 내용을 작성하세요]` |
| **정혁** | 프론트 3 (기보·용어) · 회의록 서기 | `[여기에 회고 내용을 작성하세요]` |
| **김민재** | 백엔드 1 (체스 규칙·기물 모델) | `[여기에 회고 내용을 작성하세요]` |
| **이남주** | 백엔드 2 (데이터·사용자·JSON 저장) | `[여기에 회고 내용을 작성하세요]` |
| **이관후** | 백엔드 3 (AI·대국 로직) | `[여기에 회고 내용을 작성하세요]` |
| **권창민** | 프론트&amp;백 통합 · 리팩터링 · 최종 보고서 | `[여기에 회고 내용을 작성하세요]` |

### 부록: 프로그램 실행 방법

```bash
./gradlew :app:run      # 프로그램 실행
./gradlew :app:test     # 전체 테스트 41개 실행
./gradlew :app:jar      # 실행 파일 만들기 (app/build/libs/chess-trainer.jar)
java -jar app/build/libs/chess-trainer.jar   # 만든 Fat JAR 실행
```
※ 위 명령어로 만들어지는 단일 실행 파일이 Fat JAR[^22]입니다.

---

## 용어 각주

[^1]: **FEN (Forsyth-Edwards Notation)**: 체스판 위의 기물 배치, 누구 차례인지, 캐슬링 권리, 앙파상 칸, 수 번호를 공백으로 구분된 한 줄 문자열(예: `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1`)로 적는 국제 표준 표기법입니다.
[^2]: **SAN (Standard Algebraic Notation)**: 체스 수를 `e4`, `Nf3`, `exd5`, `O-O`, `Rd8#`처럼 기물 기호와 도착 칸, 체크(`+`)/메이트(`#`) 표시를 결합해 짧게 적는 표준 기보 표기법입니다.
[^3]: **앙파상 (En Passant)**: 상대 폰이 처음 위치에서 두 칸을 한 번에 전진해 내 폰 바로 옆에 섰을 때, **바로 다음 차례**에 그 상대 폰이 지나온 빈 칸으로 대각선 이동하면서 상대 폰을 잡을 수 있는 체스 특수 규칙입니다.
[^4]: **스테일메이트 (Stalemate)**: 내 킹이 체크 상태는 아니지만, 현재 차례인 쪽이 규칙상 둘 수 있는 합법적인 수가 하나도 남아 있지 않아 게임이 무승부로 끝나는 상태입니다.
[^5]: **불변 객체 (Immutable Object)**: 한 번 객체를 만들고 나면 내부 데이터를 바꿀 수 없는 객체입니다. 값을 바꿔야 할 때는 기존 객체를 건드리지 않고 바뀐 값을 담은 **새 객체**를 만들어 돌려줍니다.
[^6]: **Java `record`**: 데이터를 담아 전달하는 불변 클래스를 짧고 간단하게 만들 때 쓰는 Java 문법입니다. 필드만 선언하면 생성자, getter 메서드, `equals()`, `hashCode()`, `toString()`이 자동으로 만들어집니다.
[^7]: **퍼사드 패턴 (Facade Pattern)**: 여러 복잡한 클래스들을 하나의 대표 창구 클래스 뒤에 숨겨 두고, 바깥(화면)에서는 이 창구만 간단히 호출해 기능을 쓰도록 정리하는 디자인 패턴입니다.
[^8]: **옵저버 패턴 (Observer Pattern)**: 어떤 데이터가 바뀌었을 때, 미리 등록해 둔 다른 객체(예: 메인 화면)들에게 "데이터가 바뀌었으니 화면을 새로 고치라"고 자동으로 알림을 보내는 패턴입니다.
[^9]: **템플릿 메서드 패턴 (Template Method Pattern)**: 부모 클래스에 전체 실행 흐름(뼈대)을 미리 정해 두고, 서로 달라지는 구체적인 부분만 자식 클래스가 메서드 오버라이딩으로 채워 넣게 하는 패턴입니다.
[^10]: **미니맥스 (Minimax)**: 체스처럼 두 사람이 번갈아 두는 게임에서, 나는 점수를 가장 크게(Max) 만들고 상대는 내 점수를 가장 작게(Min) 만든다고 가정하여 몇 수 앞까지 내다보고 최선의 수를 고르는 탐색 알고리즘입니다.
[^11]: **알파-베타 가지치기 (Alpha-Beta Pruning)**: 미니맥스 탐색 중 이미 앞서 찾은 수보다 나쁜 결과가 확실해진 가지는 끝까지 계산하지 않고 중간에 건너뛰어 AI 속도를 빠르게 만드는 최적화 기법입니다.
[^12]: **MVV-LVA (Most Valuable Victim – Least Valuable Attacker)**: "가치가 큰 상대 기물을 가치가 작은 내 기물로 잡는 수"(예: 폰으로 퀸 잡기)를 다른 수보다 먼저 계산하도록 순서를 정렬하는 방법입니다. 좋은 수를 먼저 볼수록 알파-베타 가지치기가 훨씬 잘 작동합니다.
[^13]: **잡기 정리 탐색 (Quiescence Search)**: 정해진 탐색 깊이가 끝났을 때 바로 점수를 매기지 않고, 서로 기물을 잡는 수만 이어서 끝까지 계산한 뒤 점수를 매기는 기법입니다. (예: 룩으로 폰을 잡은 직후 바로 룩을 되잡히는 상황을 놓치지 않게 해 줍니다.)
[^14]: **센티폰 (cp, Centipawn)**: 체스 프로그램이 국면의 유불리를 계산할 때 **폰 1개의 가치를 100점**으로 기준 삼는 점수 단위입니다. 예를 들어 150cp 손해는 폰 1.5개만큼 손해를 보았다는 뜻입니다.
[^15]: **AND-OR 탐색**: 공격하는 쪽이 이기는 수가 **하나라도** 있으면 되고(OR 조건), 방어하는 쪽이 **어떤 수로 막더라도**(AND 조건) 계속 체크메이트가 되는지 번갈아 확인하는 트리 탐색 방법입니다.
[^16]: **포크 · 핀 · 스큐어**: 대표적인 체스 전술입니다. **포크(Fork)**는 기물 하나로 상대 기물 두 개 이상을 동시에 공격하는 것, **핀(Pin)**은 앞 기물을 움직이면 뒤에 있는 더 중요한 기물(킹 등)이 잡히도록 묶어 두는 것, **스큐어(Skewer)**는 앞의 비싼 기물을 공격해 피하게 만든 뒤 그 뒤에 있던 기물을 잡는 전술입니다.
[^17]: **EDT와 `SwingWorker`**: Swing에서 화면을 그리고 마우스 클릭을 처리하는 전용 스레드를 **EDT(Event Dispatch Thread)**라고 합니다. 이 스레드에서 오래 걸리는 AI 계산을 하면 창이 얼어붙기 때문에, `SwingWorker`를 사용해 계산만 별도 백그라운드 스레드에서 처리하고 결과만 EDT에 돌려줍니다.
[^18]: **벡터 그래픽 (Vector Graphics)**: 픽셀 점들의 모음(PNG 등 이미지 파일)이 아니라 선과 곡선의 좌표 수식으로 그림을 그리는 방식입니다. 화면 크기를 아무리 키우거나 줄여도 그림이 깨지지 않고 선명합니다.
[^19]: **원자적 저장 (Atomic Move)**: 저장할 파일을 바로 덮어쓰지 않고 `.tmp` 임시 파일에 내용을 끝까지 쓴 뒤, 원본 파일과 한 번에 이름을 바꿔치기하는 방식입니다. 저장 도중 프로그램이 갑자기 꺼져도 원본 파일이 반만 써져서 깨지는 사고를 막아 줍니다.
[^20]: **Perft (Performance Test)**: 체스 프로그램에서 특정 국면으로부터 N수 뒤에 나올 수 있는 모든 합법 수의 개수를 세어, 이미 알려진 국제 표준 정답 개수와 비교해 규칙 구현에 버그가 없는지 확인하는 표준 검증 방법입니다.
[^21]: **WCAG 명도 대비**: 웹과 앱 접근성 국제 표준(WCAG)에서 글자가 배경 위에서 또렷하게 읽히는지 측정하는 밝기 비율입니다. 일반 텍스트는 `4.5:1` 이상을 권장합니다.
[^22]: **Fat JAR**: 작성한 프로그램 코드뿐만 아니라 실행에 필요한 외부 라이브러리(`FlatLaf`, `Gson`)까지 하나의 `.jar` 파일 안에 모두 묶어 `java -jar` 한 줄로 바로 실행할 수 있게 만든 배포 파일입니다.

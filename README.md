# MaChat (마챗)

> **"내 손안의 작은 채팅"** — 친구와 채팅하고, AI 캐릭터와 대화하고, 영단어를 모아 외우는 Flutter 앱. 같은 단어를 AI에 두 번 묻지 않도록 설계했습니다.

![채팅방 목록, AI 캐릭터 대화, 단어 카드, AI로 채운 단어 등록 화면](docs/screenshots/hero.png)

| 바로가기 | |
|---|---|
| 🌐 [웹 앱](https://machat-f1450.web.app/) | Firebase Hosting에 배포한 웹 버전 |
| 🧠 [gemini_api_server](https://github.com/8848man/gemini_api_server) | 단어 사전·AI 채팅 프록시 (FastAPI) |
| 🔊 [supertone_api](https://github.com/8848man/supertone_api) · [rwkim_tts](https://github.com/8848man/rwkim_tts) | 캐릭터 음성 프록시 서버와 TTS 패키지 |
| 🪙 [machat_token_service](https://github.com/8848man/machat_token_service) | 포인트(토큰) 패키지 |

개인 프로젝트 · 2024.12–2025.11 · 기획부터 설계·구현·배포까지 혼자 진행했습니다.

---

## 무엇을 하나

| 기능 | 하는 일 |
|---|---|
| 실시간 채팅 | 친구 초대, 채팅방 만들기, 1:1·단체 대화, 이미지 전송, 나에게서 삭제 / 모두에게서 삭제 |
| AI 캐릭터 대화 | 채팅방에서 `/character:이름 메시지`로 AI 캐릭터를 부르면 Gemini가 답합니다. 캐릭터 음성(TTS)으로 들을 수 있습니다 |
| 영단어 단어장 | 단어만 입력하면 뜻·품사·예문·해석을 AI가 채워 줍니다. 단어장을 만들고 플래시 카드로 외웁니다 |
| 포인트 | 학습 카드를 완료하면 포인트(토큰)를 얻습니다 |

## 핵심 설계: 비싼 호출을 싼 호출로

AI 생성과 대량 읽기는 느리고 비용이 듭니다. 같은 요청이 반복되는 지점마다 저장소 조회로 바꿨습니다.

**1. 단어는 한 번만 AI에 묻는다 (마스터 단어장)**

```
단어 입력 → 프록시 서버
             ├─ Firestore master_voca에 있음 → 그대로 반환 (AI 호출 없음)
             └─ 없음 → Gemini로 생성 → 응답 후 master_voca에 비동기 저장
```

다른 사용자가 이미 찾은 단어는 AI를 다시 부르지 않습니다. 저장은 `asyncio.create_task`로 응답 뒤에 처리해 첫 요청의 대기 시간을 늘리지 않습니다. → [`dictionary.py`](https://github.com/8848man/gemini_api_server/blob/main/src/api/routes/dictionary.py)

**2. 채팅방은 최근 30개만 먼저 읽는다**

| 시점 | 쿼리 | 코드 |
|---|---|---|
| 입장 | `createdAt` 내림차순 `limit(30)` 한 번 읽기 | `getInitialChats` |
| 이후 | 입장 시각 이후 메시지만 `snapshots()` 구독 | `subscribeToNewChats` |
| 위로 스크롤 | 이전 기록을 페이지 단위로 추가 | `getPreviousChats` |

대화가 길어져도 첫 화면 읽기량이 늘지 않습니다. → [`fb_chat_contents_repository.dart`](lib/features/chat/repository/fb_chat_contents_repository.dart)

**3. 플랫폼별 로컬 캐시**

받은 메시지는 모바일은 Hive, 웹은 IndexedDB(`idb_shim`)에 저장합니다. 두 구현은 같은 인터페이스(`JsonStorageInterface`) 뒤에 있어 채팅 코드는 플랫폼을 모릅니다. 이미지·음성도 별도 캐시 서비스가 있습니다. → [`lib/storage/`](lib/storage/)

---

## 아키텍처

```mermaid
flowchart LR
  subgraph APP["Flutter 앱 (Riverpod · go_router)"]
    UI["화면<br/>채팅 · AI 캐릭터 · 단어장 · 포인트"] --> VM["ViewModel"]
    VM --> RP["Repository / Service"]
    RP --> LC["로컬 캐시<br/>Hive(모바일) · IndexedDB(웹)"]
  end
  subgraph FB["Firebase"]
    AUTH["Auth"]
    FS[("Firestore<br/>chat_rooms · vocabulary · master_voca")]
    ST["Storage (이미지)"]
  end
  subgraph SV["프록시 서버"]
    GS["gemini_api_server<br/>(FastAPI)"]
    TS["supertone_api"]
  end
  RP --> AUTH & FS & ST
  RP -- "단어 · AI 채팅" --> GS
  RP -- "캐릭터 음성" --> TS
  GS --> GEM["Gemini API"]
  GS --> FS
  TS --> SUP["Supertone API"]
```

- **외부 AI API 키는 앱에 두지 않습니다.** Gemini와 Supertone은 프록시 서버를 거쳐 호출합니다.
- **MVVM + Repository.** 화면은 ViewModel 상태만 보고, Firestore·HTTP 호출은 Repository와 Service에 모았습니다.
- **재사용 모듈은 별도 패키지로.** TTS와 포인트는 Git 패키지(`rwkim_tts`, `machat_token_service`)로 분리해 버전 태그로 가져옵니다.

## 화면

| 시작 | 로그인 | 친구 | 채팅방 목록 |
|---|---|---|---|
| ![](docs/screenshots/01_splash.png) | ![](docs/screenshots/02_login.png) | ![](docs/screenshots/03_friends.png) | ![](docs/screenshots/04_room_list.png) |
| **AI 캐릭터 대화** | **단어장** | **플래시 카드** | **단어 등록 (AI가 뜻·예문 채움)** |
| ![](docs/screenshots/05_ai_chat.png) | ![](docs/screenshots/07_vocab_list.png) | ![](docs/screenshots/08_flash_card.png) | ![](docs/screenshots/09_add_word.png) |

---

## 빠른 시작

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs   # freezed · riverpod_generator 코드 생성 (필수)
flutter run -d chrome
flutter test
```

개발 당시 환경: Flutter 3.24.5, Dart SDK ^3.4.3, Java 17. Firebase 설정 파일과 프록시 서버 주소가 있어야 실제 데이터로 동작합니다.

## 검증

테스트 파일 9개, 49개 케이스(모델, Provider, 채팅 캐시 서비스, 친구 추가 Repository, 채팅 화면).

2026-12-01에 Flutter 3.38.10으로 다시 실행한 결과 **44개 통과, 5개 실패**입니다. 실패한 5개는 웹 전용 이미지 처리 코드(`dart:html`의 `FileReader`·`CanvasElement`)를 VM 테스트에서 불러와 컴파일되지 않은 경우로, 테스트를 `--platform chrome`으로 돌리거나 해당 코드를 조건부 import로 분리해야 합니다.

## 저장소 구조

```
lib/
├── config/ · router/       환경 설정, go_router 라우트
├── core/ · design_system/  공통 모델, 색·버튼·입력 위젯
├── networks/               HTTP 통신
├── storage/                로컬 캐시 (interfaces · local(Hive/IDB) · services)
└── features/               기능별 폴더: chat · ai · study(voca) · add_friends · login · register …
    └── <기능>/             models · repository · view_models · screens · widgets
test/                       단위·위젯 테스트
```

`develop` 브랜치에는 단어장 기능을 `data / domain / presentation` 레이어로 나눈 리팩터링이 있습니다.

## 한계

- **정량 성과는 측정하지 않았습니다.** AI 호출 감소율, Firestore 읽기량, 응답 시간 개선은 기록이 없어 수치로 말하지 않습니다.
- **웹 전용 코드가 공통 코드에 섞여 있어** VM 테스트 5개가 실패합니다(위 검증 참고).
- 2025.11 이후 유지보수하지 않았습니다. 최신 Flutter에서는 의존성 경고가 많습니다.

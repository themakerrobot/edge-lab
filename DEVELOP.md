# 개발 메모

**엣지 랩을 쓰는 사람은 이 문서를 볼 일이 없다.** 사용법은 [README.md](README.md),
설치와 모델 만들기는 [INSTALL.md](INSTALL.md) 에 있다.
여기에는 코드를 고칠 때 알아야 할 규칙만 모았다.

## 파일 구성
| 파일 | 역할 |
|---|---|
| `main.py` | FastAPI 서버 — 전 엔드포인트, `/docs`, `/system`, `/ready`, 앱 창 실행 |
| `engines.py` | OpenVINO 추론 엔진 + 백그라운드 로딩 |
| `prompts.py` | VLM 프롬프트 템플릿·파서 |
| `mp_routes.py` | MediaPipe — 얼굴 거리·방향, 손 제스처, 얼굴 구분용 5점(`face_points`) |
| `face_routes.py` | 얼굴 AI API — `/face/who`(누구인지 + 얼굴 정보) · `/face/register` · `/face/db` · 명단 파일 받기/열기 |
| `facedb.py` | 얼굴 명단 — 파이보 `openpibo-facedb` JSON 형식 · 판정(오차도 0.4). 서버 · 가짜 엔진이 같이 쓴다 |
| `train_routes.py` | 나만의 AI 학습 API — 특징 추출(5모드)·모델 저장·작품·성적표 |
| `train_features.py` | 가르치기 특징 계산(사진 1024 · 손 · 표정 · 몸) · 분류기 추론(numpy). 모델 파일은 `models/mediapipe/` |
| `modelfile.py` | 모델 파일을 바이트로 읽기 — MediaPipe 에 경로를 넘기면 한글 폴더에서 서버가 죽는다 |
| `stats_routes.py` | 사용 통계 수집 |
| `code_routes.py` | 파이썬 IDE API — 실행·정지·출력·작품 저장 |
| `pyrunner.py` | 학생 파이썬 실행기 — 그대로 실행하고, 멈추면 예외 종류 · 줄 · 원래 Traceback 을 `run_xxx.err.json` 에 남긴다(→ `/pycode/output` 의 `error`) |
| `speech_routes.py` | 음성 인식(STT)·음성 합성(TTS) API |
| `i18n.py` | 서버 글의 말 — 요청마다 화면 언어(X-Lang · ?lang · 쿠키)를 기억하고 `t("한글", "English")` 로 그 말을 고른다. 화면은 `lib/lang.js`, themaker 는 `_LangHeader` 가 X-Lang 을 붙인다 |
| `brand.py` · `brand.json` | 제품 이름 한 곳 — 화면 이름 · 한국어 이름 · 부제 · 파일 이름 · 작업 폴더 · 앱데이터 폴더 · 저장소 주소. 아래 "제품 이름" 절 |
| `hub.py` | 실행 중인 main 모듈·엔진 찾기 (`import main` 은 금물 — main.py 가 다시 실행된다) |
| `db_routes.py` | 내가 준 자료에서 찾아 답하기(RAG) — 자료 저장·검색·답변 |
| `themaker.py` | 학생 코드용 라이브러리 — `vision()`·`camera()`·`speak()` 등 |
| `works_routes.py` | 내 작품(/works) — 이름 바꾸기 · 휴지통 |
| `trash.py` | 지운 작품을 작업폴더의 `.trash` 로 옮긴다(바로 없애지 않는다) |
| `board.py` · `board_routes.py` | 보드(MCU) 시리얼 — 글자 한 줄씩 주고받기, `/board/*` |
| `appwin.py` | 앱 창(Chrome/Edge 전용 창, 기본은 키오스크) 띄우기 |
| `folderpick.py` | 작업폴더 고르기 창 |
| `sysinfo.py` | 이 컴퓨터 상태(메모리 · CPU 사용률) |
| `view_project/` | 프론트 6페이지 (`index` 체험하기 · `blocks` 블록 코딩 · `code` 파이썬 · `train` 가르치기 · `talk` 대화 · `options` 설정) |
| `paths.py` | 폴더 규칙 — `models/`(AI 모델) / `data/`(작업 파일) 분리·자동 이전 |
| `run.bat` · `run.sh` | 실행 (윈도우 · 우분투) |
| `setup_deploy.ps1` · `setup_deploy.sh` | 설치 — 패키지 + 모델 다운로드 (윈도우 · 우분투) |
| `requirements.txt` | 패키지 목록 (lock 파일이 있으면 그쪽 우선) |
| `tools/release_check.py` | 배포 점검 — 서버 파일 · 화면 · 모델 · 패키지가 번들 목록 · 셸 · 설치 스크립트와 맞는지(서버 · 모델 없이). `make_bundle.bat` 와 schema 시험이 먼저 돌린다 |
| `tools/schema_test/` | 모델 없이 응답 스키마 회귀 시험 — `tools\schema_test\run.bat` (가짜 엔진으로 서버를 띄워 엔드포인트·themaker 를 실제 호출) |
| `tools/` | 개발·점검용 — 모델 변환(`setup.ps1`·`setup.sh`), 번들 생성(`make_bundle.bat`), 점검(`check.py`·`smoke_test.py`·`bundle_check.bat`), 버전 잠금(`freeze.ps1`)·업그레이드 시험(`upgrade_check.ps1`), 폰트, 런처 소스 |

## 로그
기본은 조용히 뜬다 — 교실에서는 요청 한 줄 한 줄이 콘솔을 가득 채우기 때문이다.
문제를 볼 때는 `set VAPI_VERBOSE=1` 로 실행하면 uvicorn 실행 기록과 워밍업 상세가 나온다.
오류·경고는 설정과 무관하게 항상 출력된다.

딱 하나 걸러 내는 것이 있다 — 브라우저가 먼저 끊었을 때 나는
`ConnectionResetError: [WinError 10054]` + `_ProactorBasePipeTransport._call_connection_lost`
잡음. 사진 스트림을 보다가 새로고침하거나 페이지를 옮기면 서버가 아직 쓰는 중인 연결을
브라우저가 끊어서 생긴다. 우리 쪽 잘못이 아니고 이미 끝난 연결이라 할 일도 없지만, 교실
콘솔에서는 빨간 Traceback 이 고장처럼 보인다. `main._quiet_disconnects()` 가 이 한 가지만
넘기고 나머지 오류는 그대로 보여 준다. `VAPI_VERBOSE=1` 이면 이것도 다 나온다.

## 경로 규칙
`/<묶음>/<기능>` — 묶음은 **무엇으로 푸는가**로 나눈다.

| 묶음 | 뜻 |
|---|---|
| `/object/` `/face/` | YOLO · 얼굴 스위트 (빠름) |
| `/vlm/` | 사진을 보고 답하는 VLM (몇 초 걸림) |
| `/chat/` | 사진 없이 글로만 (같은 VLM) + 내가 준 자료에서 찾아 답하기 |
| `/gan/` `/code/` | 이미지 변환 · 글자 읽기 |
| `/custom/` `/pycode/` `/speech/` `/stats/` `/system/` | 나만의 AI · 파이썬 IDE · 음성 · 통계 · 시스템 |

묶음 이름을 기능에 또 쓰지 않는다 — `caption_question` 이 아니라 `/vlm/look`.

## API 응답 규칙
모든 추론 API 는 `{"type", "result", "data", "elapsed_ms", "device"}` 형태로 답한다.
엔드포인트 이름에 붙던 `_e` 접미사와, 한/영을 함께 담던 `_en` 필드는 없앴다.

- **질문한 언어로 답한다** — `/vlm/look` 와 `/chat/ask` 는
  프롬프트에 한글이 있으면 한국어로, 로마자만 있으면 영어로 답한다(`prompts.lang_of`).
  질문이 비어 있을 때만 `lang` 을 따른다.
- **언어는 `lang` 하나로** — `?lang=ko`(기본) 또는 `?lang=en`. 이름·감정·성별·손모양·
  VLM 답변 모두 요청한 언어로 **한 벌만** 온다. 예전처럼 `answer` 와 `answer_en` 이
  같이 오지 않는다 (출력 토큰이 두 배라 느렸고, 화면에도 같은 말이 두 번 나왔다).
- **표에서 꺼내는 값은 `X` 와 `X_en` 둘 다** — 사물 이름·얼굴 감정·성별·
  손 모양처럼 코드가 표에서 꺼내는 값은 영어를 함께 줘도 추론 비용이 0이다. 화면 표시는 `X`, **값 비교는
  `X_en`** 을 쓴다 — 화면 언어를 바꿔도 안 변한다. 모델이 만드는 문장(설명·질문)만
  한 언어로 한 벌 온다.
- **영어 값의 띄어쓰기는 하이픈** — `living-room`, `cell-phone`, `traffic-light`.
  비교 키로 쓰는 값이라 공백을 남기지 않는다(모델에게 보여 주는 프롬프트에서는 공백으로 편다).

| 기능 | 경로 | data |
|---|---|---|
| 사물 | `/object/object_search` | `{"object": [{"name","name_en","score","box","pos"}]}` — **사람도 한 목록에 함께**, `name_en == "person"` 으로 거른다 |
| 얼굴 분석 | `/face/face_analyze` | `[{"age","gender","gender_en","emotion","emotion_en","pos","box"}]` |
| 손 모양 | `/object/hand` | `[{"gesture","gesture_en","score","hand","box","points"}]` — `gesture_en` 은 MediaPipe 코드(`Thumb_Up`) |
| 얼굴 거리·방향 | `/face/mesh` | `[{"box","distance","direction","direction_en"}]` — 얼굴 찾기·방향은 OpenVINO 얼굴 스위트(NPU), 거리는 MediaPipe 홍채(CPU) |
| 마스크 | `/face/mask_detect` | `{"mask": 0\|1, "name": "마스크 씀", "name_en": "mask", "score"}` |
| 사진 보고 답하기 | `/vlm/look` | `{"answer": "..."}` — 설명은 물음을 미리 넣은 질문일 뿐이라 따로 두지 않는다 |
| 자료 만들기 | `/chat/db` (POST) · 목록/미리보기(GET) · 삭제(DELETE) | 아이가 준 글을 조각으로 나눠 임베딩까지 저장 — `data/db/<slug>.json` |
| 자료에서 찾기 | `/chat/find` | 답은 안 만들고 닮은 조각만 — "어디서 가져왔나" 를 보여 주는 수업용 |
| 자료에서 답하기 | `/chat/rag` | 찾은 조각만 보고 답한다. 없으면 "자료에서 찾지 못했어요" |
| 대화 | `/chat/ask` | `{"answer": "..."}` — **사진 없이** 묻는다. 같은 VLM 을 글만 넣어 부르므로 모델이 늘지 않는다. 서버는 앞말을 들고 있지 않는다 — 필요하면 화면이 본문에 `history` 로 함께 보낸다(대화 화면의 **앞말 기억** 드롭다운 — 안 함·1·2·3·5·모두, 기본 **안 함**). **말투**(성격)도 같은 본문의 `persona` 로 보낸다 — 고른 값이나 직접 적은 한두 문장이며, 매번 같은 크기로 한 번 붙으므로 대화가 길어져도 늘지 않는다. 한글은 주소에 넣으면 글자당 9바이트로 부풀어 몇 턴만 담아도 주소 길이 한계를 넘기므로 본문으로 받는다 |
| 분할 | `/object/object_seg` | `{"image": "<b64 jpg>", "object": [{"name","name_en","score","box"}]}` — 칠한 그림과 무엇을 칠했는지 |

소리는 윈도우 **기본 출력 장치**로 나간다 — 노트북 기본이 모니터(HDMI)로 잡혀 있으면
블록 코딩·파이썬·TTS 가 전부 조용해 보인다. 점검 페이지의 `소리 시험`(브라우저로 삐 소리)
과 `윈도우 소리 설정 열기`(`ms-settings:sound`) 로 확인·수정한다. 앱 안에서 장치를 따로
고르게 하지 않는 이유는, 브라우저 소리와 파이썬 소리가 서로 다른 장치로 갈라지기 때문이다.

파이썬 쪽 소리는 `sounddevice` 로 낸다. PortAudio 의 기본 장치(MME)는 윈도우 기본 장치와
다를 때가 많아 — 모니터 HDMI 오디오가 잡히면 소리가 모니터로 나가 조용해 보인다 —
`themaker` 는 **WASAPI 기본 출력**(= 윈도우 기본 장치)을 우선 고른다.
그래도 안 들리면 `speaker()` 로 목록을 보고 `speaker(번호)`, 또는 환경변수
`THEMAKER_AUDIO=4` 로 못박는다.

파이썬 라이브러리(`themaker`)는 이 언어를 환경변수 `THEMAKER_LANG` 으로 받는다 —
파이썬 페이지에서 실행하면 화면 언어가 그대로 넘어가고, 코드에서 `language("en")` 으로
바꿀 수도 있다. 배포한 프로그램은 한국어가 기본이다.

낱말을 더하거나 빼려면 `prompts.py` 의 표만 고치면 된다 — 프롬프트·파서·프론트가
모두 그 표를 따라간다.


## 가르치기 — 특징 · 분류기

특징은 서버(`train_features.py`)가 뽑고, 머리(분류기)는 브라우저 TF.js 가 학습한다. 계산은 teach-lab(MIT)에서 옮겨 왔다 — 식을 바꾸면 전에 가르친 AI 가 엉뚱한 답을 낸다.

| | 계산 |
|---|---|
| 사진 | mobilenet_v3_small 1024 (L2) — `models/mediapipe/mobilenet_v3_small_embedder.onnx` 를 OpenVINO **f32** |
| 손 · 두 손 · 표정 · 상반신 · 전신 | MediaPipe world 좌표 63 · 126 · blendshape 52 · 75 · 99 (`train_features.LandmarkExtractor`) |
| 입력 크기 | 짧은 변 240 으로 줄인 뒤 뽑는다(`train_routes._stream_rgb`) |
| 머리 | Dense 64 relu → Dropout 0.2 → Dense N softmax, adam 0.001, 반복 40, 묶음 16 |
| 저장 | `model.zip` 안에 `project.json` · `classifier.json` · `classifier.bin` · `labels.txt` (+ `report.json`) |

- **예전 모델(TF.js zip)** 은 서버에서 계속 추론한다(`LegacyHead` · `_legacy_*` — MobileNetV2 1280(`models/backbone`) · 화면 좌표 손 · easydetect 몸). 가르치기 화면으로 다시 불러오기는 안 된다(다시 가르치라고 안내). 예전 작품(v2 이하)은 클래스 이름만 가져온다
- 모델 파일 넷(임베더 · 손 · 얼굴 · 자세)은 허깅페이스 `mediapipe/` → `models/mediapipe/`. 허깅페이스에 올리는 것은 Actions `hf-models`

## 오류 코드 — 파이썬 · 블록 (261120)

멈췄을 때 Traceback 을 그대로 보이지 않고 **코드 · 쉬운 설명 · 줄 · 해 볼 것** 카드를 보인다. 목록과 글(한/영)은 `view_project/lib/errcodes.js` 한 곳.

| 접두 | 어디서 | 가르는 법 |
|---|---|---|
| `PY-` | 파이썬 문법 · 실행 | `pyrunner.py` 가 남긴 예외 종류(`NameError` → `PY-NAME`) · 윈도우 종료 코드(메모리) |
| `TM-` | themaker 명령 | `TheMakerError(_t("한글", "English"), code="TM-…")` — 새 `raise` 에는 code 와 한/영 글(`_t`, 화면 언어 `THEMAKER_LANG` 를 따른다)을 단다. 안내 `print` 도 `_t` |
| `BK-` | 블록 | 블록 화면이 `throw fail("m_…")` 로 던진 키(`BK_KEY`) · 자바스크립트 오류 종류(`BK-BLOCK`) · 서버 연결 실패 |

- 파이썬: 서버는 종류 · 메시지 · 줄 · 그 줄 코드 · 원래 Traceback(실행기 · runpy 줄과 서버 경로는 뺀다)만 넘기고, 화면이 글을 만든다. 오류 줄은 편집기에 빨갛게, 카드의 [N번째 줄] 은 그 줄로 이동
- 블록: 멈춘 블록(`RT.step` 이 기억한 `RT._cur`)에 경고 표시(`setWarningText`) · 기록 탭에 카드
- 두 화면 모두 결과 칸 제목 옆 상태 칩 — 실행 중(경과) · 끝남(걸린 시간) · 오류(코드) · 정지 (파이보 IDE 와 같은 뜻)
- 코드를 더하면 `docs/MANUAL.md` 오류 코드 표(한/영)도 고친다 — `release_check` 가 themaker 코드 · `_t` 없이 쓴 한글 · 블록 키 · 설명서 표 · `pyrunner.py` 번들 포함을 본다

## 화면 다듬기 (261119) — 모든 화면 공통 규칙

활동지 콘셉트(종이색 바탕 · 청록 · 빨간펜 · 1 · 2 번호 제목)는 그대로 두고, 아래 한 벌로 맞췄다. 새 화면 · 새 단추는 이 값과 이름만 쓴다.

| 무엇 | 어디 | 규칙 |
|---|---|---|
| 글꼴 | `lib/tokens.css` `--font-ui` · `--font-mono`, `fonts/fonts.css` | 화면은 Pretendard 한 벌(한글 2,780자 + 영문). 숫자 · 코드만 고정폭. 캔버스 글씨는 `"... px Pretendard, 'Malgun Gothic', sans-serif"`. Gowun 글꼴은 파일만 남겨 두었다(쓰지 않으면 받지 않는다) |
| 선 · 모서리 · 그림자 | `--line`(연해짐) · `--line-mid` · `--line-soft` · `--r-sm` 8 · `--r-lg` 12 · `--shadow-1/2` | 패널은 가는 선 + 얕은 그림자 + 12px 모서리. 밝은 곳 모드(`html.hc`)는 굵고 진한 선으로 되돌린다 |
| 패널 머리표 | `lib/ui.css` `.panel-head` · `.q` · `.qnum` | 높이 44px, 옅은 바탕, 아래 실선. 번호는 동그란 배지(뒤에 '.' 안 붙임) |
| 단추 종류 | `lib/ui.css` | `btn-primary`(주 동작, 청록) · `btn-go`(실행, 초록) · `btn-stop`(정지, 주황빨강) · `btn-ghost`(보조 — 테두리 없이) · 아이콘은 `<svg class="ic">` + 글자 `<span class="lbl">` |
| 실행 · 정지 | 블록 · 파이썬 | 한 자리. 실행하는 동안 `body.running` 이 붙고 실행 단추가 정지 단추로 바뀐다. `runButton.disabled` 는 예전처럼 "실행 중" 표시로 쓴다 |
| 화면마다 있던 `.btn` | `lib/ui.css` | 화면 `<style>` 에 복사돼 있던 `.btn` 을 ui.css 가 한 모양으로 덮는다(1px 연한 선 · 8px 모서리). 시작 · 실행은 `btn go`(초록), 주 동작은 `btn primary`(청록). 화면 CSS 에 `1.5px solid var(--line)` · `border-radius: var(--r)` 를 새로 쓰지 않는다 |
| 세 칸 고르기 | `.seg` | 쉬움 · 기본 · 전체처럼 하나만 고르는 것. 고른 것에 `.on` |
| 스크롤 막대 · 키보드 테두리 | `lib/ui.css` | 얇고 둥근 막대, `:focus-visible` 은 청록 테두리 한 모양 |

체험하기: 드롭다운 대신 [AI 고르기] 카드 창(묶음 색 · 아이콘 · 설명 · 실시간/몇 초 걸려요 표시, 고르면 숨은 `#modelSelect` 에 change 를 보낸다 — 실행 코드는 그대로), 입력 방법은 `.seg`, 실행은 `btn-go`, 결과 칸 빈 상태 안내(`.result-frame.has` 가 붙으면 걷힌다).

블록 화면에만 있는 것: 빈 무대 안내(파이보 + [예제 보기]), 실행 중 무대 테두리 · 배지, 무대 아래 `기록 · 변수 · 파이썬` 탭 카드, 그림 · 수준 배지 · 개념 칩이 있는 예제 카드(설명 끝 괄호의 낱말이 칩이 된다).

## 화면 다듬기 3 (261222) — 읽기 · 여백 · 빈 화면

| 무엇 | 어디 | 규칙 |
|---|---|---|
| 줄바꿈 | `lib/ui.css` `body` | 한글은 낱말에서만 줄을 바꾼다(`word-break: keep-all`). 코드 칸은 예외 |
| 패널 안쪽 여백 | `.panel-body` `--pad` · `--gap` | 10 × 12px. 글이 테두리에 붙지 않게. 화면 CSS 에서 0 으로 되돌리지 않는다 |
| 묶음 나누기 | `.sec` | 가는 실선. 점선은 "여기에 놓아요"(사진 넣는 칸 · 빈 목록)에만 |
| 빈 화면 | `.blank` (까만 칸 위는 `.blank.dark`) | 파이보 그림 + 한 줄 + 다음에 할 일. 빈 칸을 그냥 두지 않는다 |
| 눌러서 시작 | `.sugs` | 대화의 예시 물음. 사진을 켰거나 자료를 고르면 그것에 맞는 물음으로 바뀐다 |
| 고르는 칸 | `select` | 화살표까지 ui.css 가 그린다. `background:` 를 화면 CSS 에 쓰면 화살표가 사라진다 — `background-color` 로 |
| 목소리 이름 | `lib/lang.js` `EL_voice("F1")` | 여자 1 · Female 1. 화면에 F1 을 그대로 쓰지 않는다 |
| 설정 한 줄 | 설정 화면 `.set` | [이름 \| 단추] 아래에 설명 |
| 창(모달) | 블록 · 파이썬 예제 | Esc · 바깥 누르기로 닫힌다. 블록 화면은 z-index 90 이상(Blockly 서랍이 70) |

- 얼굴 AI 무대는 언제나 4:3 이다 — 높이만 막으면 영상이 잘려 얼굴 상자가 어긋난다
- 블록 「사진 찍기」는 카메라 장면이 두 번 그려진 뒤에 찍는다 — 크기만 알고 찍으면 첫 장이 까맣다
- 학생 파이썬은 `OPENCV_LOG_LEVEL=SILENT` 로 돈다(`code_routes.py`) — 웹캠이 없을 때 쏟아지는 영어 경고가 오류 카드를 밀어내서

## 얼굴 AI = 파이보와 같은 얼굴 구분 (261119)

| | edge-lab | 기준(파이보 `openpibo/vision_face.py`) |
|---|---|---|
| 모델 | `models/face/face-reidentification-retail-0095` FP16 (HF `leeyunjai/edge-lab` `face/`) | 같은 파일 |
| 정렬 | 얼굴 상자 + 25% 를 MediaPipe FaceLandmarker 로 → 눈 가운데 2 · 코 · 입꼬리 2 → Umeyama 닮음 변환 → 128×128 (`engines.FaceReid`, `mp_routes.face_points`) | `_points` · `_align` |
| 판정 | 오차도 = (1 − 코사인) × 0.4/0.6, 가장 낮은 값이 0.4 아래면 그 사람, 아니면 `Guest`(화면은 모르는 사람) | `recognize` |
| 명단 | 작업폴더 `face/facedb.json` — `{"format": "openpibo-facedb", "model": ..., "names": [...], "vectors": [[256], ...]}` | `save_db` · `load_db` |

- 사진은 저장하지 않는다(숫자만). 파일은 이 PC 안에만 있고, 화면에서 이름별 · 전체 지우기, `paths.RESET_DIRS` 에도 들어간다
- 모델이 없으면 `/face/db` 의 `ready` 가 false — 화면이 안내하고 등록 단추를 막는다. 나이 · 감정 같은 얼굴 정보는 그대로 된다
- MediaPipe 가 없으면 정렬 없이 상자를 128×128 로 줄여 쓴다(정확도가 떨어진다 — 파이보와 같은 동작)
- 시험: `tools/schema_test` 가 `__schema_test__` 이름으로 등록 → 누구인지 → 명단 · 파일 → 그 이름만 지운다(모두 지우기는 하지 않는다)
- 확인(컨테이너, 실제 모델): 한 장 등록한 사람의 다른 사진 2장 오차도 0.13 · 0.14(알아봄), 다른 사람 3명 0.63 ~ 0.72(모르는 사람). 교실 아이 얼굴 · 쌍둥이에서의 정확도는 확인 필요

## 제품 이름 = brand.json 한 곳

이름을 바꿀 때는 `brand.json` 만 고치고 `python tools/rename_brand.py` 를 한 번 돌린다.

| 어디서 | 어떻게 읽나 |
|---|---|
| 서버 (main · paths · themaker) | `import brand` — `brand.NAME`, `brand.ko("을")`, `brand.WORK_FOLDER` … |
| 화면 | 모든 화면이 맨 먼저 `lib/brand.js`(brand.json 사본, 도구가 만든다)를 읽는다. 타이틀바 로고 글자 · 부제 · 창 제목 앞머리는 `shell.js` 가 채운다 — 화면은 `document.title` 에 앱 이름만 넣는다 |
| 번들 | `make_bundle.bat` 이 `brand.py` 로 slug · 이름을 읽어 `<slug>-<버전>.zip` · `<slug>.exe` · `<slug>.ico` |
| 문서 · 노트북 · 설치 주소 | 실행 중에 읽을 수 없어 `tools/rename_brand.py` 가 지난 이름(`tools/brand_applied.json`)을 새 이름으로 바꾼다. 한글이 있는 줄은 `name_ko`(조사도 맞춘다), 없는 줄은 `name` |

- 코드에 이름을 직접 쓰지 않는다 — `tools/release_check.py` 가 FAIL 로 잡는다
- 그대로 두는 것: 저장 파일 형식 `edge-lab-sound` · `edge-lab-drive` · `edge-lab-story`, 가르친 AI 의 `app` 값, 마스크 모델 메타데이터 `edge-lab.classes`
- 저장소 주소를 바꾸면 GitHub 저장소 이름 바꾸기 · HF 새 저장소 올리기는 사람이 한다

# 시야체크 (SightCheck)

> 좌석을 고르면 같은 공연장 3D 모델에서 카메라만 옮겨, 예매 전에 두 자리의 시야를 같은 조건으로 비교하는 가상 시제품입니다.

[문서 목차](docs/README.md) · [별도 좌석 배치도 판독 실험](https://github.com/liminal-cipher/sightcheck-ai/tree/main/experiments/seatmap-pdf)

프로젝트를 넘겨받았다면 [인수인계 안내](docs/handoff.md)부터 읽으세요.

공모전 시제품에서 발전시킨 공동 프로젝트입니다. 기존 운영자 화면과 관객 위젯을 개선했으며, 윤재님의 VLM(Vision-Language Model) 연결 실험(기존 PR #1)을 함께 검증했습니다. 별도의 좌석 배치도 판독 실험과 홍보 영상 작업 자료는 [포크](https://github.com/liminal-cipher/sightcheck-ai)에 보존합니다.

![동일 눈높이에서 C3와 D3를 비교하는 시제품 화면](screenshots/compare.png)

## 만든 이유

예매 화면은 좌석의 위치를 보여 주지만, 그 자리에서 무엇이 얼마나 가리는지는 후기에서 추측해야 합니다. 시야체크는 도면과 실측 치수로 만든 공연장 모델에서 좌석별 시야를 보여 주고, 두 자리를 같은 눈높이와 화각으로 비교하게 합니다. 첫 대상은 난간·발코니 때문에 시야 차이가 생기는 공연장과 그곳을 처음 찾는 관객입니다.

공모전 기획안에서 시작했습니다. 당시 기획안과 검토 자료는 [docs](docs/README.md)에 기록으로 남아 있습니다.

## 하는 일

- **좌석 시야와 두 좌석 비교:** 좌석을 고르면 그 자리 눈높이의 카메라로 무대를 봅니다. 두 좌석을 같은 눈높이와 60° 화각으로 나란히 비교합니다.
- **가림 계산:** 관객이 바라보는 면(무대 앞면, 영화관 스크린, 경기장 그라운드 등)을 "관람 대상"이라고 부릅니다. 관람 대상에 점을 고르게 찍어 두고(가로 25 × 세로 13개), 좌석의 눈 위치에서 각 점까지 직선을 그어 난간·촬영 타워 같은 설치물에 막히는지 봅니다. 막히지 않은 점의 비율과 막은 설치물을 보여 줍니다.
- **공연 배치:** 공연마다 달라지는 설치물 구성을 "공연 배치"라고 부릅니다. 운영자 화면은 공연마다 배치를 따로 저장합니다. `/index.html` 예시 화면에서는 뮤지컬과 라이브(촬영 타워 추가) 두 배치를 바꿔 볼 수 있습니다.
- **도면 변환:** 축척이 맞는 평면도의 좌석 좌표에 실제로 잰 높이와 구조물 치수를 더해 1~300석의 3D 모델과 좌석별 카메라를 만듭니다. 도면에서 무대 양 끝 두 점을 찍고 실제 폭을 입력하면 픽셀을 미터로 바꿉니다. 도면 속 좌석 이름(A1, B2 등)은 브라우저 안의 OCR(Optical Character Recognition)이 후보를 찾고 사람이 확인합니다.
- **운영자 검수와 게시:** 운영자 화면에서 공간·배치·대조·게시 네 단계로 공연장과 공연을 서버에 저장합니다. 공간 종류는 극장·영화관·경기장 중에서 고릅니다. 실제 좌석에서 찍은 사진과 3D 화면을 비교한 기록(현장 대조)을 남긴 뒤 게시합니다. 두 운영자가 같은 공연을 고치면 나중 저장은 거절되고, 최신 내용을 불러오라는 안내가 나옵니다. 좌석도 패널에서는 **좌석 | 원본 도면** 전환으로 공연장이 공개한 원본 좌석 배치도 그림을 올려 확대해 볼 수 있습니다. 이 그림은 운영자에게만 보이며 게시에 들어가지 않습니다.

  ![운영자 화면 02 배치 단계에서 설치물을 고른 모습](screenshots/operator-layout.png)

  운영자 화면의 02 배치 단계에서 설치물 "2층 전면 난간"을 고른 모습입니다. 가운데 3D 공간 전체 보기에 고른 설치물이 흰 테두리로 표시되고, 오른쪽 칸에서 크기와 위치를 고칩니다(`npm run demo`의 가상 예시).
- **예매 화면 속 관객 위젯:** 공연을 게시하면 예매 사이트에 붙일 코드 두 줄이 나오고, 이 코드가 예매 화면 안에 위젯을 만들어 위젯 높이에 맞춥니다. 관객이 예매 사이트의 좌석도에서 좌석을 누르면 위젯이 그 좌석의 시야와 가리지 않은 비율을 보여 주고, 두 좌석을 A·B로 비교합니다. 3D 화면에서도 A는 청록색, B는 빨간색으로 예매 좌석도와 같은 색을 씁니다. 휴대폰 폭과 터치, 키보드 조작, 화면 낭독기도 고려했습니다(확인한 범위는 [검증과 한계](#검증과-한계)).

  ![가상 예매 화면 속 위젯에서 C3와 D3를 비교하는 모습](screenshots/widget-compare.png)

  가상 예매 화면(`/integration.html`)의 오른쪽 위젯이 예매 좌석도에서 고른 C3(A)와 D3(B)의 시야를 나란히 보여 줍니다. D3 시점의 3D 화면 앞쪽에 보이는 청록색 의자가 A 좌석 C3입니다.

실제 공연장·공연·가격·예매 재고는 없는 가상 시제품입니다. 사진만 올리면 정확한 공간이 자동으로 만들어지는 서비스가 아닙니다. 화면을 따라가는 순서는 [시연 순서](docs/technical/demo-walkthrough.md)에 있습니다.

## 구조

브라우저가 3D 표시와 OCR을 맡고, Node 서버가 변환·시야 계산 API와 운영자 데이터 저장을 맡습니다. 화면과 가림 계산은 같은 좌표의 모델을 씁니다.

- `src/model.js`: 모델 검증, 좌석 좌표, 고정 구조물, 광선 교차 계산
- `src/scene.js`: 재사용 자산, 좌석 인스턴싱, 공통 renderer, 카메라, PNG 출력
- `src/main.js`: `/index.html`의 좌석 비교·도면 변환 흐름, 사진 대조 기록과 버전 관리
- `src/ocr.js`: 실제 OCR worker와 문자 후보 정렬
- `scripts/prepare-ocr.mjs`: 로컬 worker/WASM/모델 준비
- `src/conversion.js`, `server/api.mjs`: 도면 좌표→경량 모델·카메라, HTTP 입력 검증, 시야 계산
- `src/engine-studio.js`: 입력·OCR·보정·변환·적용 흐름
- `src/operator.js`, `server/repository.mjs`: 운영자 화면(공간·배치·현장 대조·게시)과 서버 파일 저장소
- `src/plan-view.js`, `src/plan-view.css`: 운영자 화면의 원본 도면 보기(맞춤·확대·끌기·키보드)와 올리기 전 그림 확인
- `src/public-viewer.js`, `src/widget-copy.js`, `public/sightcheck-embed.js`: 예매 사이트에 넣는 관객용 위젯, 위젯 안내 문구 규칙, 위젯을 예매 화면에 붙이고 높이를 맞추는 스크립트
- `src/integration.js`, `src/integration.css`: 위젯을 넣은 가상 예매 화면과 그 화면의 휴대폰 배치
- `src/tokens.css`: 운영자 화면과 위젯이 함께 쓰는 색·글꼴 값(Figma 디자인 기준)
- `scripts/serve.mjs`: 빌드 앱과 번들된 API를 로컬에서 서비스
- `scripts/create-demo.mjs`: `npm run demo`가 만드는 가상 예시
- `scripts/ui-check.mjs`, `scripts/cdp-browser.mjs`: 빌드된 앱을 헤드리스 Chrome으로 눌러 보는 화면 점검(`npm run test:ui`)
- `vite.config.js`, `vite.api.config.js`: 개발 API / 실행용 서버 번들
- `.gitattributes`: `public/licenses/`의 라이선스 파일을 어느 환경에서나 LF로 꺼내, 빌드 뒤 바뀐 파일로 나오지 않게 함
- `experiments/vlm-spike/`: 기존 VLM 연결 실험

아래 표는 구현한 범위를 코드에서 쓰는 이름 그대로 적은 것입니다.

| 항목 | 구현 |
| --- | --- |
| 3D | 공유 모델 하나, 좌석은 등받이·방석·팔걸이를 합친 극장 의자 모양 하나를 `InstancedMesh` 하나로 그림, 좌석 아래 받침 상자도 5m 바닥 칸마다 `InstancedMesh` 하나, `/index.html`의 초기 20석과 공연 배치 2종(뮤지컬, 라이브), 도면 변환 1~300석, 운영자 모델 1~5,000석, 좌석 눈높이 카메라, 회전·공간 보기 |
| 비교 | 한 WebGL 컨텍스트·한 장면을 두 카메라/viewport로 렌더링, 동일 눈높이·화각, 비교 중 A 좌석 청록색·B 좌석 빨간색 |
| 계산 | 관람 대상의 25×13개 점, 설치물 상자(운영자 모델은 회전 가능)와의 교차, 관람 대상 아래쪽 점의 비율, 관람 대상까지 거리와 각도 |
| 도면 변환 | OCR(Tesseract.js 7), 좌석 좌표/높이 검토, 무대 양 끝 기준점과 실측 폭, 구조물 JSON, 변환 API |
| 저장 | `/index.html`은 브라우저 `localStorage`, 모델 JSON import/export, 입력 검증, 사진 첨부와 대조 기록, 조건이 바뀐 기록은 재대조 필요로 표시 |
| 운영·게시 | `/operator.html`은 공간·배치·대조·게시 4단계, 서버 파일 저장소, 운영자 인증, 현장 대조 검수, 동시 수정 거절. 관객용 위젯 `/viewer.html`, 두 줄 삽입 코드(`sightcheck-embed.js`), 가상 예매 화면 `/integration.html`. 좌석도 패널의 좌석·원본 도면 전환과 공연별 원본 좌석 도면 그림(운영자만 봄, 게시·복제에서 빠짐) |
| 출력 | `/index.html`의 현재 시야 PNG, 좌석 비교 메모, 외부 예매 주소 연결 |
| 화면 크기 | `/index.html`은 320px 이상 레이아웃. 운영자 화면은 PC 화면 기준. 관객 위젯과 가상 예매 화면은 320px 휴대폰 폭과 터치까지(860px 이하에서 한 줄로 쌓임). 3D는 픽셀 비율 상한 1.6, 변화가 있을 때 렌더링 |
| WebGL 미지원 | 좌석도·가림 계산 유지 및 안내. 서버 정적 이미지 대체 기능은 아직 미구현 |

공연장 모델은 JSON이며 `schemaVersion`으로 종류를 구분합니다.

- **1:** `/index.html`의 가상 예시입니다. **4행 × 5열**, 20석으로 고정돼 있습니다.
- **2:** 도면 변환으로 만든 1~300석 모델입니다.
- **3:** 운영자 화면이 저장하는 모델입니다. 공간 종류(극장·영화관·경기장), 1~5,000석, 관람 대상 1~12개, 회전할 수 있는 설치물 150개 이하를 담습니다. 운영자 화면에 1·2 모델을 불러오면 3으로 바꿔 저장합니다. 뮤지컬·라이브 전환은 3에 없고 `/index.html`에만 있습니다.

같은 이름의 결과 값도 모델 종류에 따라 뜻이 다릅니다. 예를 들어 `angle`은 1·2에서는 좌석이 무대 중앙축에서 벗어난 각도이고, 3에서는 좌석이 향한 방향과 관람 대상 쪽 방향 사이의 각도입니다. OCR은 영문·숫자 문자 후보를 읽으며 좌석 중심·높이를 운영자가 확인합니다. 원근 사진·축척 없는 예매 좌석도만으로 정확한 3D를 만들지는 않습니다. 입력과 API 계약은 [입력 자료와 HTTP API](docs/technical/input-conversion-api.md)에 있습니다.

## 기술 선택

| 선택 | 이유 | 쓰지 않은 것 |
| --- | --- | --- |
| Three.js의 공통 모델 하나와 좌석별 카메라 | 좌석을 바꿀 때 새 이미지를 만들지 않고 카메라만 옮깁니다 | 좌석마다 만든 이미지·파노라마 |
| Tesseract.js OCR | 도면 이미지를 서버로 보내지 않고 브라우저 안에서 읽습니다 | PaddleOCR·SAM 2 같은 다른 인식 모델(기획안의 후속 후보, 연동하지 않음) |
| 직접 만든 축척 변환과 가림 계산 | 입력한 치수가 결과에 그대로 이어지고, 화면에 보이는 모델과 계산에 쓰는 모델이 같습니다 | 사진 여러 장으로 공간을 복원하는 방식(COLMAP, Gaussian Splatting 등, 구현하지 않음) |

Blender는 쓰지 않았습니다. 좌석·벽·무대·사람 모형은 코드로 만들었습니다. 나중에 Blender로 만든 모델을 화면에 덧붙일 수는 있지만, 가림 계산에 쓰는 구조물과 위치·윤곽·모델 버전을 맞춰야 합니다.

앱에 관한 선택은 설계 판단이며 성능을 측정한 결과가 아닙니다. 후보 비교와 근거는 [기술 선택과 실증 계획](docs/기술선택과_실증계획.md), [권장 3D 구성](docs/시야체크_AI_권장_3D_구성.md)에 있습니다.

## 실행 방법

### 준비

- **Node.js 22.12 이상**(24.20에서 확인). 앱은 20.19 이상에서도 돌지만 화면 점검(`npm run test:ui`)은 Node 22 이상이 필요합니다.
- **Git**, 그리고 Chrome이나 Edge. 화면 점검은 Chrome·Edge 또는 Playwright Chromium을 찾아 씁니다.

### 처음 실행

PowerShell이나 터미널에서 차례로 실행합니다.

```sh
git clone https://github.com/PhrenO0/sightcheck-ai.git
cd sightcheck-ai
npm install --package-lock=false
npm run build
npm run demo
npm start
```

| 명령 | 하는 일과 화면에 나오는 것 |
| --- | --- |
| `npm install --package-lock=false` | 의존성을 `node_modules/`에 설치합니다. npm 11에서는 `tesseract.js` 설치 스크립트 경고가 나올 수 있습니다. 경고가 나와도 설치는 끝난 것입니다. |
| `npm run build` | OCR 파일(`public/ocr/`)과 앱·서버 번들(`dist/`)을 만듭니다. "Some chunks are larger than 500 kB" 경고는 실패가 아닙니다. |
| `npm run demo` | 서버 저장소(`data/`)에 "가상 도입 시연 공간" 공연장과 가상 공연 세 개(뮤지컬·영화관·경기장)를 만들고, 뮤지컬 하나만 사진 대조 없는 시연 방식으로 게시합니다. 같은 이름의 공연장이 이미 있으면 "이미 있습니다"라고 알리고 아무것도 바꾸지 않습니다. 빌드한 뒤에 실행합니다. |
| `npm start` | 서버를 켭니다. `시야체크: http://127.0.0.1:4173/operator.html`이 나오면 그 주소를 브라우저로 엽니다. 끌 때는 이 창에서 Ctrl+C를 누릅니다. |

**설치 명령에 대해.** 저장소의 잠금 파일은 `pnpm-lock.yaml`입니다. pnpm을 쓸 수 있으면 `npm install` 대신 `pnpm install --frozen-lockfile`로 잠긴 버전 그대로 설치하세요. npm은 이 파일을 읽지 않으므로, `package.json`에 고정한 패키지는 같아도 그 아래 패키지의 버전이 조금 다를 수 있습니다. `--package-lock=false`는 npm이 `package-lock.json`을 새로 만들지 않게 합니다. npm 잠금 파일이 없으므로 `npm ci`는 쓸 수 없습니다. 어느 쪽으로 설치했든 나머지 명령은 `npm run …` 그대로 씁니다.

### 열어 볼 주소

서버를 켠 PC에서만 열리는 주소이며 배포된 웹사이트가 아닙니다. HTML 파일을 직접 열면 모듈·OCR worker가 동작하지 않으므로 항상 서버 주소로 엽니다.

| 주소 (`http://127.0.0.1:4173` 뒤) | 화면 |
| --- | --- |
| `/operator.html` | 운영 스튜디오. 01 공간 → 02 배치 → 03 대조 → 04 게시 |
| `/integration.html?publication=…` | 위젯을 넣은 가상 예매 화면. 04 게시 단계의 **예매 화면 예시 열어 보기**로 엽니다 |
| `/viewer.html?publication=…` | 관객 위젯만. 04 게시 단계의 **관객 화면 열어 보기**로 엽니다 |
| `/index.html` | 초기 시제품. 좌석 비교, 공연 배치 전환, 도면 변환과 OCR |

화면을 따라가는 순서는 [시연 순서](docs/technical/demo-walkthrough.md)에 있습니다.

### Windows에서 한 번에 열기

`npm run build`까지 마친 뒤 이 폴더에서 실행하면 서버를 창 없이 켜고 운영 스튜디오를 기본 브라우저로 엽니다.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\start.ps1
```

4173 포트를 다른 프로그램이 쓰면 4174~4183 중 빈 포트를 고릅니다. 이미 켜진 시야체크 서버가 있으면 그 서버를 엽니다. 서버는 PowerShell 창을 닫아도 계속 돌므로, 끌 때는 화면에 나온 `Stop-Process -Id <번호>`를 실행합니다.

### 환경 변수

코드가 읽는 환경 변수는 다음과 같습니다. 셸에서 설정한 뒤 서버를 켭니다(PowerShell: `$env:SIGHTCHECK_PORT='4180'`, 지우기: `Remove-Item Env:SIGHTCHECK_PORT`). `.env` 파일은 앱이 읽지 않습니다.

| 변수 | 읽는 곳 | 뜻 |
| --- | --- | --- |
| `SIGHTCHECK_PORT` | `npm start`, `start.ps1` | 서버 포트. 기본 4173 |
| `SIGHTCHECK_HOST` | `npm start` | 서버가 받을 주소. 기본 `127.0.0.1`. `127.0.0.1`·`localhost`·`::1`이 아니면 24자 이상의 `SIGHTCHECK_ADMIN_TOKEN` 없이는 시작하지 않습니다 |
| `SIGHTCHECK_ADMIN_TOKEN` | API(`npm start`, `npm run dev`) | 설정하면 토큰 모드가 되고, 운영자는 이 값으로 로그인합니다. 24자보다 짧으면 서버가 시작하지 않습니다 |
| `SIGHTCHECK_DATA_DIR` | API, `npm run demo` | 서버 저장소 폴더. 기본 `data/`. 연습할 때 임시 폴더를 적으면 저장소의 `data/`를 건드리지 않습니다 |
| `SIGHTCHECK_CHROME` | `npm run test:ui` | 화면 점검에 쓸 브라우저 실행 파일 |

`npm run dev`는 `package.json`에 적힌 `127.0.0.1:4173`으로 열리므로 `SIGHTCHECK_PORT`와 `SIGHTCHECK_HOST`를 읽지 않습니다.

### 로컬 모드와 토큰 모드

기본 실행은 로컬 모드입니다. 서버를 켠 PC에서 연 요청만 운영자로 보며, 로그인 없이 운영 스튜디오가 열립니다. 프록시를 거쳐 들어온 요청은 같은 PC에서 왔더라도 로컬로 보지 않습니다. 다만 프록시인지는 전달 헤더(`Forwarded`, `Via`, `X-Forwarded-*`)로만 알아보므로, 같은 PC에서 이런 헤더를 붙이지 않는 프록시가 요청을 넘기면 운영 스튜디오가 그대로 열립니다. 이 PC의 브라우저 말고 다른 것이 서버에 닿을 수 있으면 토큰 모드를 쓰세요.

토큰 모드는 이렇게 시험합니다.

```powershell
$env:SIGHTCHECK_ADMIN_TOKEN = [guid]::NewGuid().ToString('N')
$env:SIGHTCHECK_ADMIN_TOKEN
npm start
```

두 번째 줄이 보여 주는 32자 값을 운영 스튜디오의 "운영자 로그인" 화면에 넣으면 들어갑니다. 로그인 세션 쿠키에는 항상 `Secure`가 붙습니다. Chrome은 `127.0.0.1`에서는 이 쿠키를 받으므로 이 PC에서 시험할 수 있지만, 다른 PC에서 접속하는 운영에는 HTTPS 프록시와 별도 운영 검토가 필요합니다. 토큰 값은 커밋하지 말고 실행 환경으로만 넘기세요. 저장소는 서버 파일 기반이며 다중 고객 상용 운영 환경은 아닙니다.

### 코드를 수정할 때

```sh
npm run prepare:ocr
npm run dev
npm test
npm run build
npm run test:ui
```

`npm run dev`는 코드를 고치면 바로 반영되는 개발 서버이며 `npm start`와 같은 4173 포트를 쓰므로 하나만 켭니다. `prepare:ocr`은 빌드 없이 개발 서버만 쓸 때 OCR 파일을 준비합니다(`build`도 같은 일을 합니다).

화면이 제대로 동작하는지는 `npm run build` 뒤 `npm run test:ui`로 확인합니다. 헤드리스 Chrome이 빌드된 앱을 직접 눌러 보며 관객 위젯, 360×800 터치 휴대폰의 예매 화면 예시와 위젯, 삽입 스크립트, 운영 스튜디오(1280×720·1440×900의 네 단계, 원본 도면, 동시 수정 충돌, 게시와 삽입 코드), 오류 안내를 단계마다 PASS/FAIL로 알려 줍니다. 마지막 줄 `결과: 통과 … · 실패 0 · 건너뜀 0`에서 실패가 0이면 됩니다. 실행할 때마다 임시 폴더에 가상 예시를 새로 만들고 끝나면 지우므로 실제 `data/` 폴더는 건드리지 않습니다. 다른 브라우저를 쓰려면 `SIGHTCHECK_CHROME`에 실행 파일 경로를 적습니다. `npm run test:ui -- --only operator`처럼 일부만 돌리고, `-- --shots <폴더>`로 단계별 화면을 PNG로 저장하고(저장소 밖 폴더를 권장), `-- --headed`로 브라우저 창을 띄워 볼 수 있습니다. `npm test`에는 들어 있지 않습니다.

`public/ocr`의 worker·WASM·영문 모델은 `prepare:ocr` 또는 `build`가 설치된 패키지에서 복사합니다. 글꼴은 온라인에서 Google Fonts를 요청하며(`/index.html`은 Noto Sans KR, 운영자 화면과 관객 위젯은 Hahmlet과 IBM Plex Sans KR), 오프라인에서는 시스템 글꼴을 사용합니다.

### 실험 실행

```sh
npm run test:vlm
```

`test:vlm`은 저장된 VLM JSON과 가상 실측 입력을 기존 API에 전달해 20석·20개 카메라·가림 계산을 확인합니다. 결과 JSON은 Git이 무시하는 `experiments/vlm-spike/output/`에 씁니다. `experiments/vlm-spike/`에 있는 같은 이름의 JSON은 실험 당시의 기록이며 이 명령이 바꾸지 않습니다. 유료 모델을 호출하거나 새 VLM 추론을 수행하지 않습니다.

## AI와 데이터 처리

- 제품의 AI 구현은 OCR입니다. 앱의 OCR은 브라우저에서 처리하며 인식할 때 사진을 외부 AI 서버에 전송하지 않습니다. 변환 API에는 원본 대신 검토한 좌표·치수만 전달합니다.
- 화면의 시야 안내 문구는 정해진 규칙으로 만든 것이며 AI가 쓴 답변이 아닙니다. 올린 사진에서 치수를 자동으로 만들어 내지 않습니다. "대조 완료" 표시는 운영자가 남긴 기록이며 정확도를 자동으로 인증한 것이 아닙니다.
- 변환/시야 계산 요청은 보관하지 않으며, 운영자 화면에서 저장한 모델·사진·검수·게시 기록은 서버 파일 저장소에 보관합니다. 운영 데이터와 비공개 사진, 실제 공연장 도면은 Git에 포함하지 않습니다.
- 시제품에는 토큰으로 하는 운영자 로그인이 있지만 사용자 계정, 결제, 고객사별 데이터 분리는 없습니다.

## 검증과 한계

2026-12-09 로컬 검증과 2026-12-26 인수인계용 복제본 재검증에서 `npm test`의 앱·VLM 테스트 73개, 앱 빌드, `npm run test:ui`의 화면 점검 62단계가 통과했습니다. 테스트는 직접 만든 예시 입력으로 계산, API, 검수 도구, 화면 동작을 확인합니다. 사람이 화면을 보고 판단하는 검토는 이 숫자에 들어 있지 않습니다. 확인한 명령과 결과, 확인하지 않은 것은 [검증 기록](docs/technical/verification-log.md)에 있습니다.

- 측정하지 않음: 실제 공연장의 시야 정확도, 실제 모바일 기기의 성능. 관객 위젯의 휴대폰·화면 낭독기 대응은 Chrome의 휴대폰 흉내 내기와 접근성 트리로만 확인했고, 실제 휴대폰, iOS Safari, Firefox, 실제 화면 낭독기로는 확인하지 않았습니다.
- 가림 비율은 가상 공간에서 계산한 값이며 실제 좌석 평점이나 무대가 보이는 면적의 비율이 아닙니다. 구조물은 속이 찬 상자로 단순화하므로 휘어진 난간이나 유리 난간은 그대로 표현하지 못합니다.
- 실제 예매 재고·결제는 연결하지 않았습니다. 단일 운영자용 서버 파일 저장·검수·게시 흐름은 구현돼 있습니다.
- 서버 시야 이미지 렌더링/캐시, 360도 실사진, 사진 복원·Gaussian Splatting·LLM(Large Language Model) 상담은 구현 범위에 포함되지 않습니다.

실서비스 전에는 실제 공연장 실측·자료 사용 허락, 대표 좌석 실사진 검증, 다중 운영자 계정·권한과 백업·운영 체계, 티켓 플랫폼 계약 및 재고·좌석 ID 연동이 필요합니다. 앞사람·기둥·추가 세트 등 실제 가림 객체의 범위를 넓히고 현장 사진과 계산 결과의 오차를 측정해야 합니다.

## 다음 할 일

- 실제 기기와 공연장 데이터로 시야 및 접근성을 검증합니다.
- 운영·배포 범위와 팀 라이선스를 정합니다.
- 별도 좌석 배치도 판독 연구는 [포크의 실험 보고서](https://github.com/liminal-cipher/sightcheck-ai/blob/main/experiments/seatmap-pdf/experiment-report.md)에 남겨 둡니다.

## 상태

앱 시제품은 로컬에서만 실행하며 배포하지 않았습니다. 마지막 검토 2026-12-26.

## 사용한 오픈소스

[Three.js](https://github.com/mrdoob/three.js) MIT, [Tesseract.js](https://github.com/naptha/tesseract.js) Apache-2.0, [Tesseract.js-core](https://github.com/naptha/tesseract.js-core) Apache-2.0, [Vite](https://github.com/vitejs/vite) MIT. 영문 OCR 패키지 `@tesseract.js-data/eng`는 패키지 메타데이터상 MIT이며 [기반 언어 모델의 라이선스](https://github.com/tesseract-ocr/tessdata_best/blob/main/LICENSE)는 Apache-2.0입니다. 가중치/엔진은 온디맨드로 읽으며 초기 좌석 화면에 미리 내려받지 않습니다. 번들에 포함한 라이선스는 `public/licenses`와 빌드된 `dist/licenses`에서 확인할 수 있습니다.

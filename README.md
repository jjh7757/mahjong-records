# mahjong-records
> 오프라인 마작 매장의 태블릿 점수 계산기가 올린 대국을 휴대폰으로 보는 순위표 · 대국 · 패보 기록 사이트

🔗 [서비스 바로가기](https://mahjong.ai-agent-develop.cloud/records/)

---

## 프로젝트 정보
- 1인 개인 프로젝트(오프라인 마작 AI)의 기록 사이트 부분 — 서버 · 웹 · 배포
- 운영 중: 판독 서버와 같은 도메인의 `/records` 아래

## 주요 기능
### 대국 올리기
- 태블릿 앱이 끝난 대국 · 정산 · 패보를 매장 키로 올립니다. 다시 올려도 한 대국으로 묶습니다.
### 순위표 · 멤버 성적
- 기간별 멤버 순위, 멤버별 성적 · 최근 대국 · 순위 흐름 그래프
### 대국 · 패보 재생
- 정산 · 국별 사건 목록, 패보 재생 화면에서 점수 결과 · 수 평가 · 복기 요약
### 관리
- 관리자 로그인, 매장 키 발급 · 폐기, 대국 숨기기(지우지 않음)
- 다른 기록 사이트에서 받아 둔 대국을 가져오는 스크립트

## 기술 스택
| 분류 | 기술 |
|---|---|
| 서버 | Python 3.12 · FastAPI · psycopg 3 |
| DB | PostgreSQL(SQL 마이그레이션) |
| 웹 | React · Vite · TypeScript, SVG 그래프(라이브러리 없음) |
| 엔진 | 앱 Dart 엔진을 `dart compile js` 로 묶은 JS |
| 배포 | Docker · GitHub Actions(OIDC) · AWS ECR · SSM · Caddy |

## 아키텍처
![아키텍처](docs/architecture.png)

파란 테두리는 이 저장소(기록 사이트 · 기록 서버 · DB)가 맡는 부분입니다.

### 전체적인 구조/흐름
1. 매장 손님 4명이 대국하는 동안, 탁자 위에 거치한 휴대폰(카메라 헤드)이 탁자를 찍어 같은 와이파이로 옆의 태블릿 앱에 보냅니다.
2. 화료하면 태블릿 앱이 사진을 판독 서버에 보내고, 서버가 읽은 패를 돌려주면 점수는 앱 안의 Dart 엔진이 계산합니다.
3. 판독 서버(FastAPI)는 직접 학습한 모델 셋(YOLO 검출 · MobileNetV3 분류 · Transformer 역할)을 ONNX Runtime 으로 돌립니다. Gemini 는 예비 판독 · 해설용입니다.
4. 복기 화면의 수 평가는 판독 서버의 딥러닝 마작 AI Mortal-S42 가 매깁니다.
5. 반장이 끝나면 앱이 대국 · 정산 · 패보를 기록 서버(FastAPI)에 올려 PostgreSQL 에 쌓고, 손님은 휴대폰으로 기록 사이트(React)에서 순위표 · 패보를 봅니다.
6. 대국 뒤에는 패보 생성 에이전트(LangGraph)가 녹화 영상을 판 단위로 나눠 Claude 에 손패 칸 읽기를 맡기고, 결과를 모아 패보를 만듭니다.
7. 판독 서버와 기록 서버는 Docker 컨테이너로 같은 AWS EC2(t4g.small)에서 돌고, Caddy 가 한 도메인 아래로 나눠 줍니다.
8. master 에 push 하면 GitHub Actions 가 시험 → 이미지 빌드(Amazon ECR) → EC2 배포까지 자동으로 합니다. 모델 학습은 Kaggle GPU 에서 PyTorch 로 했습니다.

## 기술적 고민
### 점수 · 복기 로직을 두 벌로 만들지 않기
- 패보 화면의 점수 · 복기는 앱의 Dart 엔진에 있습니다. TS 로 옮기지 않고 `dart compile js -O2` 로 묶은 `mj_engine.js`(약 165KB, gzip 약 54KB)를 씁니다.
- 묶을 때 assets 22판을 Dart VM 과 JS 로 대조하고, 패보 화면에 들어올 때만 불러옵니다. 못 불러오면 엔진 칸만 빠집니다.
### 다시 올려도 같은 결과(멱등 업로드)
- 같은 매장 키 · 같은 `game.id` 는 한 대국입니다. 내용 해시(키 정렬 JSON 의 sha256)가 같으면 `unchanged`, 다르면 하위 행을 지우고 다시 씁니다(대국 번호 · 숨김은 그대로).
### 관리자 한 명뿐인 작은 서버의 보안
- 매장 키는 sha256 만 저장하고 평문은 발급 때 한 번만 보입니다. 관리자 비밀번호는 scrypt, 세션은 HMAC 서명 쿠키(HttpOnly · Secure · SameSite=Strict · 12시간)입니다.
- 5번 틀리면 15분 잠금, 관리자 쓰기 요청은 `X-Requested-With` 머리글이 있어야 합니다.

## 운영
- 컨테이너 메모리 256M, DB 풀 최대 3, `/records/healthz` 로 DB 연결 · `git_sha` 확인
- CI(실제 Postgres 로 pytest · 웹 빌드)를 통과해야 배포합니다.
- 모든 응답에 `X-Robots-Tag: noindex`
- 알려진 한계: 로그인 잠금이 전역이라 누가 일부러 틀리면 관리자도 15분 못 들어갑니다. 정산 · 별은 앱 값을 그대로 믿습니다.

## 더 알아보기
- 앱(태블릿 점수 계산기): https://github.com/jjh7757/mahjong_calc
- 판독 서버: https://github.com/jjh7757/mahjong-recognizer
- 포트폴리오: https://jjh7757.github.io/mahjong-portfolio/
- 배포 설정: [`deploy/`](deploy/) · [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)

<div align="center">

# 권성재 · Seongjae Kwon

### AI Engineer · AI 연구원

**모델을 제품까지 연결하고 수치로 검증하는 AI 엔지니어**

*LLM 응용 프로그램 · 컴퓨터비전 · 서비스 백엔드*

<a href="mailto:kwonseongjae0314@gmail.com"><img src="https://img.shields.io/badge/Email-kwonseongjae0314@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="https://github.com/kwonseongjae"><img src="https://img.shields.io/badge/GitHub-kwonseongjae-181717?style=flat-square&logo=github&logoColor=white"/></a>
<a href="https://jack-0314.tistory.com"><img src="https://img.shields.io/badge/Tech_Blog-jack--0314-FF5722?style=flat-square&logo=tistory&logoColor=white"/></a>

</div>

---

## 🧭 About

- **LLM 상담 챗봇** — 제품 DB 조회 도구를 연결해 사양 질문 100건의 정답을 **23 → 97건**, 오답을 **12 → 0건**으로 개선했습니다.
- **실시간 영상 처리** — 정확도가 높은 모델을 유지하면서 FHD 인물 합성 출력을 **24~25 → 29.9fps**로 높였습니다.
- **화면과 API 구현** — 광고 예약·심사 플랫폼의 웹 화면 **8개**와 백엔드 API **70여 개**를 구현했습니다.

| | |
|---|---|
| 🎯 **목표 직무** | AI Engineer / LLM·CV Engineer |
| 🏢 **현재** | 베이직테크 AI 연구원 (2024.06~재직 중, 경력 2년 6개월) |
| 🎓 **학력** | 상명대학교 컴퓨터과학 (2023 졸업) |
| 🌱 **관심** | LLM 응용·Tool Calling 평가, 실시간 비전 추론, 서비스 백엔드 |

---

## 🛠 Tech Stack

**Languages**
<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**AI / ML**
<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![SAM2](https://img.shields.io/badge/SAM2-0467DF?style=flat-square&logo=meta&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square&logo=ultralytics&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

**Backend / Web**
<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)

**Infra / Quality**
<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)

---

## 💼 Work Experience

### 🏢 베이직테크 — AI 연구원
`2024.06 ~ 재직 중` · `경력 2년 6개월`

#### 💡 LED 제품 상담 챗봇
**2026.05 ~ 현재 · 3명 팀 (연구소장 포함)**  
> **사양 질문 100건의 정답 23건 → 97건, 오답 12건 → 0건**

**담당:** 제품 DB 조회 도구, 검색 조건 해석 규칙, 답변 평가 체계 설계와 구현

| 사용 기술 | 적용 내용 |
|---|---|
| Function Calling | 모델명으로 제품 사양을 찾고 통계를 가져오는 도구 구현 |
| TypeScript, Next.js | 채팅 API, 대화별 조건 유지, 화면 필터와 연동 |
| MySQL | 제품 사양과 대화 조회, 질문별 사용량 기록과 이용 한도 적용 |
| Python, Jest | 고정 시험 실행과 자동 채점, 수정 전후 비교, 회귀 테스트 |

**문제와 판단**

- 값이 바뀔 때마다 재학습해야 하는 방식 대신, 질문 시점에 DB를 조회해 최신 사양과 출처를 확인하도록 했습니다.
- 첫 시험에서 검색 조건을 모델은 41턴 중 18턴, 서버 규칙은 304턴 중 263턴 맞혀 조건 해석을 서버 규칙 중심으로 옮겼습니다.

**구현 내용**

- 최솟값, 중앙값 등은 서버가 계산하고 답변 수치는 해당 대화에서 조회한 값으로 제한
- 부정, 보류, 상한과 하한 표현을 서버 규칙으로 처리
- 실제 상담 37건과 변형 대화 113건으로 시험지를 고정하고, 필터와 답변을 따로 채점

| 성과 | 결과 |
|---|---|
| 사양 질문 100건 | 정답 23 → 97건, 오답 12 → 0건, 답을 못 찾음 65 → 3건 |
| 통계 질문 110건 | 정답 38 → 110건 |
| 검색 조건 345턴 | 정확히 적용 281 → 344턴 (81.4% → 99.7%) |
| 답변 95건 | 정답 63 → 91건, 오답 18 → 0건, 나머지 4건은 부분 정답 |
| 별도 혼합 질문 300건 | 부분 정답 0.5점 기준 77.2%, 새 표현 대응 개선 중 |

<br>

#### 🔎 LED 제품 검색 및 부품 구성 웹 서비스
**2026.05 ~ 현재 · 3명 팀 (연구소장 포함)**  
> **제품 검색부터 부품 수량 계산, 엑셀 부품표까지 한 서비스로 연결**

**담당:** 검색과 부품 조립 화면, API, 회원과 관리자 기능, 제품 정보 수집과 용도 분류 / DB 테이블 변경은 SQL 초안을 작성해 동료에게 전달

| 사용 기술 | 적용 내용 |
|---|---|
| Next.js, React, TypeScript | 제품 검색, 비교, 부품 조립 화면과 서버 API |
| MySQL | 용도, 피치, 밝기 등 복합 조건 검색 |
| Python, SQL | 사양 52개 항목 분석, 용도 분류, 검색 결과 대조 |
| ExcelJS | 계산 근거를 포함한 부품표 내보내기 |
| Node.js | 제조사 제품 정보 수집, 실행 결과 이메일 알림 |

**문제와 판단**

- 수치만으로 고정형과 렌탈형을 가르기 어려워 설치 환경, 설치 방식, 특수 용도로 분류 기준을 나눴습니다.

**구현 내용**

- 분류 후보 545개를 시리즈별로 검토해 근거가 확인된 제품만 반영
- 벽면 크기에 맞춘 모듈, 카드, 전원 수량 계산과 조건 초과 경고
- 제조사 가입과 이메일 인증, 신제품 승인, 관리자용 상담 통계
- 사내 서버 응답 정지의 원인인 로그 출력 오류 반복을 찾아 수정하고 응답 감시 추가

| 성과 | 결과 |
|---|---|
| 용도 미분류 제품 | 646 → 503개 (근거를 확인한 143개 반영) |
| 검색 정확도 | 조건 조합 5,002건을 세 경로로 대조해 결과 모두 일치 |
| 부품 수량 300건 | 별도 산식과 계산 차이 0건 |
| 구성 오류 사전 발견 | 카드 한계 초과 4건, 벽면을 채우지 못하는 구성 8건 |
| 엑셀 부품표 | 점검한 21개 항목이 화면과 모두 일치 |

<br>

#### 🎥 실시간 인물 분리 · 합성 앱
**2024.06 ~ 2025.12 개발 · 2026.11 후속 개선 · 4명 팀 (연구소장 포함)**  
> **정확도가 높은 모델을 유지하면서 FHD 출력 24~25fps → 29.9fps**

**담당:** 카메라 입력, GPU 추론, 후처리, 데스크톱 앱, 설치 파일과 사용 설명서

| 사용 기술 | 적용 내용 |
|---|---|
| PyTorch, CUDA | RVM ResNet50 추론, FP16, channels_last, GPU 전처리 |
| OpenCV | USB, HTTP, TCP, RTMP, RTSP 카메라 입력 |
| Python 멀티스레드 | 카메라 읽기와 추론 분리, 최신 프레임 유지, 모델 선로딩 |
| PyQt5 | 투명 전체 화면, 카메라 설정, 사진과 영상 배경 선택 |

**문제와 판단**

- MobileNetV3보다 무겁지만 정확도가 높은 ResNet50을 선택했습니다. 가벼운 모델로 되돌리는 대신 모델 앞뒤 처리에서 속도를 확보했습니다.
- 추론만 재면 약 44fps인데 화면은 24~25fps였습니다. GPU가 카메라 입력을 기다리는 구조가 원인이었습니다.

**구현 내용**

- 카메라 읽기를 별도 스레드로 분리하고 좌우 반전, 색 변환, 정규화를 GPU로 이전
- 모델의 사람 영역 출력을 활용해 검은 옷 안쪽만 채우고 머리카락과 윤곽은 유지
- 설치 스크립트와 5쪽 설명서를 만들어 2026년 11월 다른 부서에 전달

| 성과 | 결과 |
|---|---|
| FHD 화면 출력 | 24~25 → 29.9fps (카메라 최대 속도), 처리 여력 35fps |
| 설정 창 표시 | 약 21초 → 1초 |
| 검은 옷 안쪽 비침 | 0.32 → 0.04% (1,800프레임), 사람 밖 오검출은 2.07 → 2.36% |
| 배경 합성 | RTX 3070에서 4K 사진, 단색, 블러, 영상 모두 60초 평균 30.0fps |

<br>

#### 🧪 인물 분리 모델 학습과 데이터셋 구축
**2024.06 ~ 2025.12 개발 · 2026.11 추가 학습 실험 · 4명 팀 (연구소장 포함)**  
> **이미지 · 마스크 10,037쌍 구축, GPU 학습과 평가 수행**

**담당:** 학습 환경 설정, 데이터셋 구축, GPU 학습 실행, 모델 비교와 후처리 개선 / 학습 파이프라인 구축은 동료가 담당

| 사용 기술 | 적용 내용 |
|---|---|
| PyTorch, CUDA | GPU 학습 환경 설정, RVM MobileNetV3 4단계 학습 |
| YOLOv5s, SAM2 | 사람 검출 후 해당 영역만 분할하는 자동 마스크 생성 |
| VideoMatte, ImageMatte | 모델 학습용 공개 데이터 구성 |
| BiRefNet, SAM2 | 추가 학습에 쓸 정답 마스크 생성과 비교 |

**문제와 판단**

- 영상 전체를 분할하면 배경 물체도 포함돼, 사람을 먼저 찾고 그 영역만 분할했습니다.
- 공개 데이터와 비슷한 데이터로만 평가해 사무실의 검은 옷과 의자 문제를 놓치고 있었습니다. 실제 환경에서 찍은 평가 영상을 따로 만들었습니다.

**구현 내용**

- 자동 생성한 마스크를 정답과 대조해 품질 확인
- MobileNetV3와 ResNet50을 비교해 정확도가 높은 ResNet50을 최종 앱에 적용 (공개 가중치 사용)
- 사무실 영상으로 ResNet50 추가 학습, 기존 모델과 장면별 비교
- SAM2 앞단에 YOLO 사람 검출을 연결한 초기 실험은 [공개 구현](https://github.com/kwonseongjae/Segment-anything-model2-SAM2_Real-Time-Inference-without-Chromakey)에서 볼 수 있습니다.

| 성과 | 결과 |
|---|---|
| 데이터셋 | 이미지 · 마스크 10,037쌍 자동 생성 |
| 자동 마스크 품질 | 정답이 있는 2,557장에서 평균 정밀도 0.9292 |
| 추가 학습 실험 | 재킷을 걸친 의자의 오검출 8.66% → 1.07% (900프레임) |
| 배포 판단 | 다른 영상에서 검은 옷 비침이 늘어 추가 학습 모델은 배포하지 않음 |

<br>

#### 📺 디지털 사이니지 광고 예약 · 심사 플랫폼
**2025.09 ~ 2026.05 개발 · 2026.09 ~ 11 보안 정비 · 4명 팀 (연구소장 포함)**  
> **웹 화면 8개 전체와 백엔드 API 70여 개 직접 구현**

**담당:** 회원, 매장과 기기, 예약, 광고 소재, 관리자 기능의 화면과 API 전체 / DB 테이블 설계와 MQTT 광고 재생 통신은 동료가 담당

| 사용 기술 | 적용 내용 |
|---|---|
| FastAPI | 회원, 예약, 소재 심사 API와 세션 만료 처리 |
| SQLAlchemy, MySQL | 테이블 9개 연동, 예약 시간 조회와 중복 검사 |
| JavaScript, Jinja2 | 광고주, 매장 운영자, 관리자용 화면 8개 |
| Google Drive API, 네이버 주소 API | 광고 소재 저장, 매장 주소 검색 |
| YOLO11n, Raspberry Pi | 화면 앞 인원 집계 (별도 3명 팀) |

**문제와 판단**

- 예약을 취소해도 시간이 계속 막혔습니다. 화면을 연 뒤에도 예약 상태가 바뀔 수 있어 저장 직전에 서버가 다시 확인하게 했습니다.

**구현 내용**

- 취소된 예약을 시간 조회와 중복 검사에서 제외하고 취소 시점별 위약금 계산
- 광고 소재 업로드부터 관리자 승인, 거절, 광고주 확인까지 연결
- 비밀 정보를 환경 변수로 분리하고 스크립트 삽입과 업로드 경로 조작 차단
- 카메라에 동시에 보인 최대 인원을 시간대별로 저장하는 집계 모듈 개발

| 성과 | 결과 |
|---|---|
| 구현 규모 | 화면 8개, API 70여 개, 연동 테이블 9개 |
| 예약 재사용 | 취소된 시간대를 다시 예약할 수 있도록 개선 |
| 업무 연결 | 회원 가입, 예약, 소재 심사, 취소를 한 서비스에서 처리 |
| 인원 집계 | Raspberry Pi에서 모니터 없이 시간대별 최대 인원 기록 |

<br>

#### 🖼 얼굴 특징을 살린 체험 사진 생성
**2025.05 ~ 2025.06 · 3명 팀 (연구소장 포함)**  
> **새 사진 감지부터 합성 사진 저장까지 전 과정 자동화**

**담당:** 모델 선정, 얼굴 특징 추출, 이미지 생성, 배경 합성, 자동 실행

| 사용 기술 | 적용 내용 |
|---|---|
| InsightFace | 촬영 사진에서 얼굴 특징 추출 |
| IP-Adapter FaceID | 얼굴 특징을 이미지 생성 모델에 전달 |
| Stable Diffusion | 한복 등 지정한 의상과 화풍으로 인물 생성 |
| Python, PIL, watchdog | 촬영 폴더 감시, 배경 제거 후 소품과 배경 합성 |

**문제와 판단**

- 의상과 화풍을 바꾸면 사람의 인상까지 달라져, 얼굴 정보와 의상 조건을 따로 전달했습니다.

**구현 내용**

- 원본 반영 강도와 추론 단계 수를 바꿔 가며 얼굴과 의상 표현 비교
- 촬영 폴더에 사진이 들어오면 특징 추출, 생성, 배경 제거, 합성을 차례로 실행
- 같은 콘셉트에서도 배경과 소품 조합을 바꿀 수 있도록 구성

| 성과 | 결과 |
|---|---|
| 처리 자동화 | 사진 감지, 얼굴 추출, 생성, 합성, 저장까지 한 번에 실행 |
| 입력 사진 | 방문객 사진 1장으로 지정한 스타일의 결과물 생성 |

---

## 🚀 Personal Projects

### 🤖 블로그 콘텐츠 생성·자동 발행 시스템
**2026.03 ~ 현재 · 개인 프로젝트**  
[공개 저장소](https://github.com/kwonseongjae/ai-blog-automation) · 🟢 [라이브 블로그](https://jack-0314.tistory.com) · 📘 [엔지니어링 전자책](https://kwonseongjae.github.io/ebook-landing/)

공식 API가 없는 블로그 플랫폼에서 글 생성·품질 검사·브라우저 발행·검색 통계 수집을 연결했습니다.

```text
콘텐츠 생성(LLM) → 품질 검사·미달 글 재생성 → 발행 큐 → 브라우저 발행
                                                    ↓
                                      검색 통계 수집·진단 → 생성 함수 개선
```

| 멈춤 지점 | 대응 |
|---|---|
| 이미지 캡차 | Vision 모델 기반 캡차 처리 |
| 브라우저 프로필 충돌 | 1회용 브라우저 프로필로 공유 상태 충돌 제거 |
| 발행 실패 | 지수 백오프·dead-letter 발행 큐 |
| 중복 발행 | 멱등 가드 |

- 발행 이력 **449건**(2026.06.15~11.02)을 쌓았습니다. 일일 자동 발행 잡은 현재 설정상 중단 상태입니다.
- Search Console로 **검색 유입 83% 감소**, 신규 글 노출의 **6월 218 → 9월 2.4 하락**을 진단했습니다. 그라운딩이 꺼진 생성 함수를 수정해 검색 근거 기반 생성으로 전환했습니다.
- 자정 직후 수집으로 **40일간 통계가 0으로 기록된 계측 결함**과 신규 카테고리 정렬 오류를 수정했습니다.

`Python` `FastAPI` `APScheduler` `Selenium` `Gemini API` `OpenAI API Vision` `Google Search Console API` `Pytest`

<br>

### 🎬 YouTube Shorts 자동화 SaaS
**2026.03 ~ 2026.10 · 개인 프로젝트**  
[공개 저장소](https://github.com/kwonseongjae/youtube-shorts-automation)

영상 수집부터 한국어 스크립트·음성·자막 편집, 업로드와 주간 분석 리포트까지 연결했습니다.

```text
                 Nginx (SSL/HTTPS)
                       │
        ┌──────────────┼──────────────┐
   FastAPI         Celery Worker    Celery Beat
   (Web UI)        (영상 파이프라인)   (스케줄러)
```

**영상 생성 파이프라인** — 영상 수집 → 한국어 스크립트 → TTS·BGM·자막 합성 → Shorts 편집 → 업로드

- Celery Worker/Beat로 제작·업로드 일정을 자동화했습니다.
- 주간 채널 분석 리포트의 텔레그램 발송을 자동화했습니다.

<div align="center">

| 📤 Shorts 업로드 | 🎞 영상 생성 | 📦 소스 클립 |
|:---:|:---:|:---:|
| **53개** | **69개** | **119개** |

</div>

`FastAPI` `Celery Worker/Beat` `Docker Compose` `Nginx SSL` `Alembic` `YouTube API` `TTS`

<br>

### 🎞 썰툰 영상 자동 생성기
**2026.10 · 개인 프로젝트 · 비공개 저장소**

- 커뮤니티 글 수집 → 장면 분할 → 캐릭터 일관성을 유지한 이미지 생성 → TTS·자막 합성으로 **1분 영상**을 자동 제작했습니다.
- **테스트 106개**와 실제 영상 렌더링으로 동작을 검증했습니다.

`이미지 생성` `TTS` `영상 렌더링`

<br>

### ✍️ 네이버 블로그 글 작성기 + 크롬 확장
**2026.10 · 개인 프로젝트 · 비공개 저장소**

- 사진에서 제목·본문·태그를 생성하고, 확장 프로그램으로 블로그 에디터에 직접 입력하도록 구현했습니다.
- 에디터의 숨은 입력 iframe 구조를 실험으로 확인해 붙여넣기 제약을 우회했습니다.
- 글 상태판·중복 감지·발행 계획·시리즈 링크 관리를 자동화했습니다.

`Next.js` `TypeScript` `OpenAI API` `IndexedDB` `Chrome Extension`

<br>

### 💰 부부 가계부 + 증권사 Open API
**2026.10 · 개인 프로젝트**  
[공개 저장소](https://github.com/kwonseongjae/budget-book)

- 가계부 시트 자동 생성·공유, 반복 지출·예산·자산 기록 기능을 구현했습니다.
- 증권 계좌 **2개**를 실연동해 평가액·손익을 자동 갱신했습니다.
- **Pytest 108개·Apps Script 테스트**로 기능을 검증하고, 인증 키를 코드·저장소 밖에서 관리했습니다.

`Python` `Google Sheets API` `Google Apps Script` `메리츠증권 Open API` `Pytest`

<br>

### 📈 미국 주식 퀀트 시스템
**2026.03 ~ 2026.05 · 개인 프로젝트 · 비공개 저장소**

- Purged Walk-Forward CV·CPCV 기반 백테스트 엔진에 몬테카를로·HMM 국면 탐지·Deflated Sharpe Ratio·Fama-French 5팩터 분석을 적용했습니다.
- 증권사 **2곳·모의 브로커** 연동 계층과 **유닛 테스트 162개**를 구성했습니다.

<br>

### 🧳 Travel OS
**2026.07 ~ 2026.08 · 개인 프로젝트 · 비공개 저장소**

- 개인용 여행 일정 앱의 하드코딩을 제거하고, 시트를 복사하면 연결된 앱을 사용할 수 있는 판매용 템플릿으로 전환했습니다.
- 템플릿·개인본 **배포 2곳**을 기존 URL로 동시에 갱신하는 스크립트를 작성했습니다.

`Google Apps Script` `Google Sheets API` `Apps Script API`

---

## 🎓 Education & Training

| 기간 | 내용 | 프로젝트·성과 |
|---|---|---|
| 2023 졸업 | **상명대학교 컴퓨터과학** | [Coin ATS](https://github.com/kwonseongjae/Coin_ATS): Upbit API 기반 암호화폐 자동매매 팀 프로젝트 · 캡스톤디자인 경진대회 **최우수상(2022.08.11)** |
| 2023.02.13 ~ 2023.04.21 | **포스코 청년 AI·BigData 아카데미 21기 수료** | **5명 팀 대표** · [밀집 인파 위험 탐지 드론](https://github.com/kwonseongjae/AIBigData): RTMP·YOLOv8s 기반 **제곱미터당 6명 이상 경고** · 수료 프로젝트 **우수상(2023.04.21)** |

---

## 🏆 Awards & Certifications

| 구분 | 내용 | 일자 |
|---|---|---|
| 🏆 수상 | **상명대학교 캡스톤디자인 경진대회 최우수상** — Coin ATS | 2022.08.11 |
| 🏆 수상 | **포스코 청년 AI·BigData 아카데미 21기 수료 프로젝트 우수상** — 밀집 인파 위험 탐지 드론 | 2023.04.21 |
| 📜 자격증 | **ADsP** (데이터분석 준전문가) | 2023.09 |

---

## 🧩 How I Work

- 설계서 → 구현 계획 → 테스트 작성 → 구현 → 수치 검증 순서로 진행하고 결과를 문서로 남깁니다.
- 데이터를 수정하기 전에 백업과 변경 이력을 먼저 남깁니다.
- AI 코딩 도구를 개발 과정에 적극 활용해, 3~4명 팀에서도 많은 분량의 기능을 짧은 기간에 검증된 상태로 내놓습니다.

---

## 📊 GitHub

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=kwonseongjae&show_icons=true&theme=radical&hide_border=true&count_private=true" height="165"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kwonseongjae&layout=compact&theme=radical&hide_border=true&langs_count=8" height="165"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=kwonseongjae&theme=radical&hide_border=true" height="165"/>

</div>

---

<div align="center">
<sub>이 이력서는 GitHub README로 작성되었습니다 · 공개 저장소 링크가 있는 프로젝트는 코드로 확인할 수 있습니다.</sub>
</div>

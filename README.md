# 🌅 모닝 브리핑 봇 (Morning Briefing Bot)

> 오늘의 날씨와 마감 일정(D-Day)을 모아 Gemini AI가 한국어 아침 브리핑을 작성하고 Discord로 전송하는 자동화 서비스

### 창의적공학설계(AD) 7조

- 손세영 (팀장)
- 파젤리 샤디
- 한예성
- 이주민

---

# 📌 프로젝트 개요

Morning Briefing Bot은 매일 아침 필요한 정보를 한 번에 제공하기 위해 개발한 자동화 서비스입니다.

사용자는 Discord 채널에서 오늘의 날씨, 시험 및 과제 마감일(D-Day), 그리고 Gemini AI가 생성한 아침 브리핑을 확인할 수 있습니다.

본 프로젝트는 GitHub Actions를 활용하여 별도의 서버 없이 무료로 운영되며, Open-Meteo API, Vertex AI(Gemini), Discord Webhook을 연동하여 구성하였습니다.

## 개발 배경

매일 아침 날씨 앱, 학교 사이트, 캘린더를 따로 열어 확인하는 번거로움을 줄이고자 하였습니다.

또한 무료로 운영 가능한 자동화 서비스를 개발하기 위해 GitHub Actions 기반의 서버리스(Serverless) 구조를 선택하였습니다.

### 개발 목표

> 매일 아침 7시, 날씨와 마감일을 Discord에서 한 번에 받아보기

---

# 🚀 주요 기능

## ✅ 날씨 정보 자동 수집

- Open-Meteo API 활용
- 현재 기온 및 날씨 조회
- API 오류 발생 시 대체 문구 제공

## ✅ 시험·과제 D-Day 계산

- deadlines.json 기반 일정 관리
- D-Day 자동 계산
- 지난 일정 자동 정리

## ✅ Gemini AI 브리핑 생성

- Vertex AI Gemini 활용
- 날씨와 일정 정보를 바탕으로 한국어 아침 인사 생성
- 실패 시 원본 정보 전달

## ✅ Discord 알림 전송

- Discord Webhook 사용
- 브리핑 결과 자동 전송

## ✅ GitHub Actions 자동 실행

- 매일 오전 7시(KST) 실행
- 서버 비용 없이 무료 운영

---

# ⚙ 서비스 구조

```text
GitHub Actions 실행
          ↓
날씨 데이터 수집
          ↓
일정(D-Day) 계산
          ↓
Gemini AI 브리핑 생성
          ↓
Discord Webhook 전송
```

## 동작 과정

### 1. 실행

GitHub Actions가 매일 오전 7시(KST)에 자동 실행됩니다.

```text
cron : 0 22 * * *
```

GitHub Actions는 UTC 기준으로 동작하므로

```text
UTC 22:00 = KST 07:00
```

으로 설정하였습니다.

---

### 2. 수집

- Open-Meteo API로 날씨 정보 수집
- deadlines.json 일정 파일 로드
- D-Day 계산

---

### 3. 요약

Gemini AI를 호출하여

- 날씨
- 일정
- D-Day

정보를 종합한 150~200자 아침 브리핑을 생성합니다.

재시도 횟수

- 최대 3회
- 3초 간격

---

### 4. 전송

Discord Webhook으로 결과를 전송합니다.

전송 실패 시 종료 코드 1을 반환하여 GitHub Actions가 실패를 감지할 수 있도록 구현하였습니다.

---

# 📂 프로젝트 구조

```text
ced_goodmornye/
├── .github/workflows/morning.yml
├── .vscode/settings.json
├── main.py
├── weather.py
├── deadlines.json
├── requirements.txt
├── setup.bat
├── .env.example
├── .gitignore
└── README.md
```

| 파일 | 설명 |
|--------|--------|
| main.py | D-Day 계산, Gemini 브리핑 생성, Discord 전송 |
| weather.py | 날씨 정보 수집 |
| deadlines.json | 마감 일정 저장 |
| morning.yml | GitHub Actions 자동 실행 설정 |
| setup.bat | Windows 자동 설치 및 실행 |
| .env.example | 환경 변수 예제 |

---

# 🛠 사용 기술

| 기술 | 역할 |
|--------|--------|
| Python | 프로그램 개발 |
| GitHub Actions | 자동 실행 |
| Open-Meteo API | 날씨 데이터 수집 |
| Vertex AI Gemini | AI 브리핑 생성 |
| Discord Webhook | 메시지 전송 |
| requests | HTTP 요청 |
| datetime | D-Day 계산 |
| json | 일정 관리 |
| python-dotenv | 환경 변수 관리 |

---

# ▶ 실행 방법

## 준비물

- Python 3.10 이상
- Google Cloud 서비스 계정 JSON 키
- Discord Webhook URL

---

## 1. 저장소 복제

```bash
git clone https://github.com/seeyeongson/ced_goodmornye.git

cd ced_goodmornye
```

---

## 2. 가상환경 생성

### Windows

```bash
python -m venv .venv

.\.venv\Scripts\Activate.ps1
```

### macOS / Linux

```bash
python3 -m venv .venv

source .venv/bin/activate
```

---

## 3. 패키지 설치

```bash
pip install -r requirements.txt
```

---

## 4. 환경 변수 설정

.env 파일 생성

```env
GOOGLE_APPLICATION_CREDENTIALS=C:\keys\gcp-key.json

DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...
```

---

## 5. 실행

```bash
python main.py
```

---

# ⭐ 중요하게 생각한 구현 부분

## GitHub Actions 기반 자동화

이번 프로젝트에서 가장 중요하게 생각한 부분은 GitHub Actions를 이용한 서버리스 자동화입니다.

일반적으로 스케줄링 서비스는 AWS나 별도의 서버 환경이 필요하지만 GitHub Actions를 사용하여 비용 없이 자동 실행 환경을 구축할 수 있었습니다.

특히 GitHub Actions가 UTC 기준으로 동작하므로 오전 7시(KST)에 맞추기 위해

```text
0 22 * * *
```

로 시간을 설정하였습니다.

또한 서비스 계정 키를 GitHub Secret으로 관리하여 보안을 강화하였습니다.

---

## D-Day 계산 알고리즘

datetime 모듈을 이용하여 현재 날짜와 마감일 차이를 계산하였습니다.

```python
days_left = (deadline - today).days
```

출력 형식

```text
D-3
D-Day
마감 지남 (2일 전)
```

또한 마감 후 5일이 지난 일정은 자동 제거하도록 구현하였습니다.

---

## Gemini AI 브리핑

단순한 데이터 나열이 아닌 자연스러운 아침 브리핑을 생성하기 위해 Gemini 모델을 활용하였습니다.

예시

```text
좋은 아침입니다.

오늘 서울은 맑음이 예상되며 자료구조 과제 마감까지 3일 남았습니다.

남은 일정을 잘 확인하고 좋은 하루 보내세요.
```

Gemini 호출 실패 시 최대 3회 재시도하며 모두 실패하면 원본 데이터를 그대로 전송하도록 구현하였습니다.

---

# 👥 팀원별 역할 분담

| 이름 | 담당 | GitHub |
|--------|--------|--------|
| 손세영 | 저장소 관리, GitHub Actions, README 작성 | seeyeongson |
| 파젤리 샤디 | 날씨 수집, 오류 처리, 재시도 로직 | shadifazeli |
| 한예성 | D-Day 계산, Gemini 연동, 프롬프트 작성 | hanyeseong6-gif |
| 이주민 | Discord 전송, 테스트, 문서화 | villager168 |

## 협업 방식

모든 코드는 아래 절차로 관리하였다.

```text
브랜치 생성
      ↓
Pull Request
      ↓
팀원 리뷰
      ↓
Main 브랜치 병합
```

이를 통해 충돌을 최소화하고 코드 품질을 유지하였다.

---

# 💭 느낀 점

이번 프로젝트를 통해 Python 프로그래밍뿐 아니라 GitHub Actions 자동화, API 연동, Discord Webhook 활용, Git 브랜치 기반 협업 등 실제 개발 과정 전반을 경험할 수 있었습니다.

특히 AI 모델을 활용하여 단순 정보 전달이 아닌 자연스러운 아침 브리핑을 생성할 수 있다는 점이 인상적이었습니다.

또한 Pull Request 기반 협업을 진행하면서 코드 리뷰의 중요성과 협업 과정의 효율성을 체감할 수 있었습니다.

---

# 🔧 문제 해결

| 문제 | 해결 방법 |
|--------|--------|
| 403 SERVICE_DISABLED | Vertex AI API 활성화 |
| 403 PERMISSION_DENIED | 서비스 계정 권한 확인 |
| 401 인증 실패 | 서비스 계정 경로 확인 |
| 404 모델 오류 | 모델 ID 및 리전 확인 |
| Discord 전송 실패 | Webhook URL 확인 |
| .env 오류 | .env.example 복사 |

---

# 🚀 향후 개선 사항

## 안정성 개선

- ZoneInfo("Asia/Seoul") 적용
- 로깅 기능 추가
- 테스트 코드 확대
- 에러별 재시도 정책 개선

## 보안 강화

- 서비스 계정 키 추가 보호
- 패키지 버전 고정
- 자동 실행 실패 알림

## Discord 기능 개선

- Embed 메시지 적용
- 2000자 제한 대응
- 전송 실패 자동 재시도

## 추가 정보 제공

향후 아래 기능을 추가할 계획입니다.

- 뉴스 요약
- 미세먼지 정보
- 교통 정보
- Google Calendar 연동
- Notion 연동

---

# ✅ 프로젝트 결과

본 프로젝트는 "매일 아침 필요한 정보를 한 번에 제공한다"는 목표를 성공적으로 달성하였다.

현재

- 날씨 조회
- D-Day 계산
- Gemini AI 브리핑 생성
- Discord 자동 전송
- GitHub Actions 자동 실행

기능이 안정적으로 동작하고 있으며, 실제 사용 가능한 수준의 자동화 서비스를 구축하였다.

이번 프로젝트를 통해 Python 개발, API 활용, AI 서비스 연동, Git 기반 협업, 자동화 환경 구축 등 다양한 실무 기술을 경험할 수 있었다.

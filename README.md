# 💬 올인원AAC (All-in-One AAC)

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0.0-0891B2?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/language-Korean-yellow?style=for-the-badge" alt="Language">
  <img src="https://img.shields.io/badge/WCAG-AA-blue?style=for-the-badge" alt="WCAG">
</p>

<p align="center">
  <strong>🇰🇷 의사소통 약자를 위한 한국어 AAC 웹 앱</strong><br>
  <em>마음을 전하는 소통의 시작</em>
</p>

---

## 📚 연구 기반

본 앱은 다음의 학술 연구를 기반으로 개발되었습니다:

| 연구 | 저자 | 적용 내용 |
|------|------|----------|
| 핵심어휘 조사 | 김영태, 박현주, 민홍기 (2003) | 295개 어휘, 9가지 상황별 어휘 |
| AAC 핵심어휘 목록 | 신상은, 박현주 (2020) | 33개 공통 핵심어휘 반영 |
| 이화-AAC 상징체계 | 박은혜 외 (2016) | 픽토그램 디자인 원칙 |
| AAC 앱 평가 기준 | 연석정 (2017) | 7대 평가 기준 충족 |
| 스캐닝 접근 방법 | 권순복, 김수진 (2019) | 자동/단계별 스캐닝 |

### 참고 문헌
- 김영태, 박현주, 민홍기 (2003). 보완·대체의사소통도구 개발을 위한 학령기 아동 및 성인의 핵심어휘 조사. *언어청각장애연구*, 8(2), 93-110.
- 신상은, 박현주 (2020). 아동과 성인의 AAC 핵심어휘 목록에 관한 국내 문헌고찰. *언어치료연구*, 29(1), 71-84.
- 박은혜, 김정연, 김영태 (2016). 이화-AAC 상징체계 개발 연구. *보완대체의사소통연구*, 4(2), 1-21.
- WCAG 2.1 (2018). Web Content Accessibility Guidelines. W3C Recommendation.

---

## ✨ 주요 기능

### 💬 문장 만들기
한국어 문법(SOV)에 맞게 카드를 자동 정렬합니다.
```
엄마 + ~이/가 + 나 + ~을/를 + 안아줘요
→ "엄마가 나를 안아줘요"
```

### 🔊 음성 출력 (TTS)
- Web Speech API 기반 한국어 음성
- 속도/높낮이 5단계 조절 가능

### 🚨 긴급 카드 (8개)
터치 즉시 전체화면으로 표시됩니다:
- 도와주세요, 아파요, 화장실 가요
- 쉬 마려워요, 응가 마려워요
- 물 주세요, 무서워요, 그만해요

### 🔄 스캐닝 모드
운동 장애 사용자를 위한 대체 입력 방식:
- **자동 스캔**: 설정 시간마다 자동 이동
- **단계별 스캔**: 스페이스바로 이동, 엔터로 선택
- 스캔 속도: 1초 ~ 3초 조절

### 📸 사진 카드
가족, 친구, 장소 사진으로 개인화 카드 생성

### 📍 상황판 (5개)
김영태 외(2003) 연구의 상황별 어휘 기반:
- 🏠 집 - 엄마, 아빠, TV, 자요 등
- 🏥 병원 - 아파요, 약, 의사 선생님 등
- 🍽️ 식당 - 밥, 물, 맛있어요 등
- 🏫 어린이집 - 친구, 선생님, 놀아요 등
- 🚗 차 - 어디 가요?, 지금, 기다려요 등

---

## 🎨 카드 색상 체계

**Modified Fitzgerald Key** 국제 AAC 색상 표준을 적용했습니다:

| 색상 | 카테고리 | 예시 |
|------|---------|------|
| 🟢 초록 | 동사/활동 | 먹어요, 가요, 놀아요 |
| 🟡 노랑 | 대명사/핵심어 | 나, 너, 이거, 저거 |
| 🟣 보라 | 사람 | 엄마, 아빠, 선생님 |
| 🩵 청록 | 장소 | 집, 학교, 병원 |
| 🟠 주황 | 명사/사물 | 밥, 물, 공, 책 |
| 🔵 파랑 | 감정/형용사 | 좋아요, 싫어요 |
| 🟤 갈색 | 시간/부사 | 지금, 나중에 |
| 🩷 분홍 | 인사/사회어 | 안녕, 고마워요 |
| ⚪ 회색 | 응답 | 네, 아니요 |
| 🔴 빨강 | 긴급 | 도와주세요, 아파요 |

---

## ♿ 접근성

### WCAG 2.1 AA 준수
- 텍스트 명도 대비: **4.5:1 이상**
- UI 요소 명도 대비: **3:1 이상**
- 키보드 접근: 스캐닝 모드 지원

### 시각 접근성
- 다크 모드 지원
- 고대비 모드 지원
- 글자 크기 조절 (보통/크게/아주 크게)

### 운동 접근성
- 스캐닝 모드 (스페이스바/엔터)
- 자동 스캔 속도 조절
- 큰 터치 영역

---

## 📊 프로젝트 통계

| 항목 | 수치 |
|------|------|
| 버전 | 3.0.0 |
| 총 카드 | 295개 |
| 픽토그램 | 296개 |
| 긴급 카드 | 8개 |
| 상황판 | 5개 |
| 카테고리 | 11개 |
| 조사 카드 | 10개 |
| 파일 수 | 26개 |

---

## 🚀 시작하기

### 온라인 사용
배포된 URL에서 바로 사용할 수 있습니다.

### 로컬 실행
```bash
git clone https://github.com/[username]/aac-app.git
cd aac-app
npx serve
# 또는
python -m http.server 8080
```

브라우저에서 `http://localhost:8080` 접속

---

## 📁 프로젝트 구조

```
aac-project/
├── index.html              # 메인 HTML (스플래시 포함)
├── css/
│   ├── variables.css       # 색상/테마 변수
│   ├── layout.css          # 레이아웃
│   ├── responsive.css      # 반응형
│   └── components/         # 컴포넌트별 CSS
├── js/
│   ├── app.js              # 메인 앱 로직
│   ├── state.js            # 상태 관리
│   ├── data/
│   │   ├── cards.js        # 295개 카드 데이터
│   │   └── pictograms.js   # SVG 픽토그램
│   └── modules/
│       ├── tts.js          # 음성 출력
│       ├── scanning.js     # 스캐닝 모드
│       ├── photoCards.js   # 사진 카드
│       └── speechSettings.js # 음성 설정
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🔧 기술 스택

- **Frontend**: Vanilla JavaScript (ES6+ Modules)
- **Styling**: CSS3 (CSS Variables, Flexbox, Grid)
- **TTS**: Web Speech API
- **Storage**: localStorage
- **Icons**: Custom SVG Pictograms

### 브라우저 지원
- ✅ Chrome 80+
- ✅ Safari 14+
- ✅ Firefox 75+
- ✅ Edge 80+
- ✅ iOS Safari
- ✅ Android Chrome

---

## 🔒 개인정보 보호

- 모든 데이터는 **로컬(localStorage)**에만 저장
- 서버 전송 없음
- 사진 카드도 브라우저 내부에만 저장

---

## 📝 버전 히스토리

### v3.0.0 (2026.02)
- ✨ 스플래시 스크린 추가
- ✨ 스캐닝 접근 모드
- ✨ 사진 카드 개인화
- ✨ 음성 속도/높낮이 설정
- 🎨 Modified Fitzgerald Key 색상 적용
- 🔧 한국어 SOV 문법 자동 정렬
- ♿ WCAG 2.1 AA 접근성 준수

---

## 📜 라이선스

MIT License - 자유롭게 사용, 수정, 배포 가능

---

## 👥 기여하기

버그 리포트, 기능 제안, PR을 환영합니다!

```bash
git checkout -b feature/AmazingFeature
git commit -m "Add AmazingFeature"
git push origin feature/AmazingFeature
```

---

<p align="center">
  <strong>💬 마음을 전하는 소통의 시작</strong><br>
  Made with ❤️ for better communication
</p>

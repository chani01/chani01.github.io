# 🌙 비춤 0.2 (Bechoom 0.2)
> **인증 체계 강화 및 백엔드 인프라 전환을 통한 서비스 고도화**<br>
> Firebase → Supabase 마이그레이션 · SNS 로그인 · 생체 인식 인증 · AI 분석 운영 고도화 · Play Store · App Store 출시 · Android 단독 개발 · Supabase 백엔드 구성

---

## 🗂 목차
1. [개요](#-개요)
2. [핵심 성과](#-핵심-성과)
3. [기술 스택](#-기술-스택)
4. [주요 기여](#-주요-기여)
5. [스크린샷](#-스크린샷)
6. [역할](#-역할)

---

## 📝 개요
비춤 0.1의 Firebase 기반 데이터 구조를
Supabase(PostgreSQL) 기반 백엔드로 전환한 프로젝트입니다.

Android 앱 개발뿐만 아니라 Supabase 프로젝트 구성,
DB 스키마 설계, Auth 및 Storage 설정 등
Supabase 백엔드 환경을 직접 구성했습니다.

또한 Google·Kakao·Naver SNS 로그인과
Android Biometric API 기반 생체 인증을 구현하여
서비스의 인증 기능을 확장했습니다.

![서비스 커버](https://github.com/chani01/portfolio_info/blob/main/images/bechoom/bechoom001_cover.png)

---
## 📈 핵심 성과

| 구분 | 성과 |
|------|------|
| Backend | Firebase에서 Supabase(PostgreSQL) 기반 백엔드로 전환 |
| DB 설계 | 서비스 데이터 구조에 맞는 PostgreSQL DB 스키마 직접 설계 |
| 인증 | Google · Kakao · Naver SNS 로그인 및 세션 관리 구현 |
| 보안 | Android Biometric API 기반 생체 인증 기능 구현 |
| AI 보안 | Supabase Edge Function 경유 호출로 앱에 OpenAI API 키를 두지 않고 JWT 검증 |
| 출시 | OpenAI 데이터 전송 고지 관련 App Store 반려(5.1.1 / 5.1.2) 해결 후 Play Store · App Store 출시 |
| 개발 범위 | Android 단독 개발 · Supabase 백엔드 구성 |

---

## 🛠 기술 스택

**Android**  
`Kotlin` `Jetpack Compose` `Room` `Hilt` `Biometric API`

**Architecture**  
`MVVM` `Clean Architecture`

**Backend & Database**  
`Supabase` `PostgreSQL` `Supabase Auth` `Supabase Storage` `Supabase Edge Functions`

**AI**  
`OpenAI Responses API` `WorkManager`

**Authentication**  
`Google Login` `Kakao Login` `Naver Login`

**AI Tools**  
`Claude Code` `Firebender`

**Design**  
`Figma`

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="/images/bechoom_architecture_mobile.svg">
    <img src="/images/bechoom_architecture.svg" alt="비춤 0.2 앱 아키텍처: app과 data 모듈이 domain에 의존하고, OpenAI는 Supabase Edge Function을 거쳐 호출" width="100%">
  </picture>
</p>

---

## 🚀 주요 기여

### 1. Firebase → Supabase 백엔드 마이그레이션

- 기존 Cloud Firestore 기반 데이터 구조를 Supabase(PostgreSQL) 기반으로 전환
- 서비스 요구사항을 기반으로 **PostgreSQL DB 스키마 직접 설계**
- Supabase 프로젝트 생성부터 Database · Auth · Storage 환경 구성
- Android 앱의 기존 Firebase 데이터 처리 로직을 Supabase 기반으로 전환
- Supabase와 Android 앱 간 데이터 저장·조회·수정 로직 구현

### 2. SNS 로그인 및 인증 시스템 개발

- **Google · Kakao · Naver SNS 로그인 기능 연동**
- Supabase Auth를 기반으로 SNS 인증 결과를 서비스 사용자 인증 체계와 연동
- 로그인 상태 유지를 위한 인증 토큰 및 세션 관리 로직 구현
- 인증 상태에 따른 Android 화면 및 사용자 흐름 처리

### 3. 생체 인식 인증 기능 개발

- Android **Biometric API를 활용한 지문·얼굴 인식 기능 구현**
- 로그인된 사용자가 생체 인식을 통해 앱에 접근할 수 있는 간편 인증 기능 개발
- 생체 인증 성공·실패 및 사용 가능 여부에 따른 인증 상태 처리
- 꿈 기록 등 사용자 데이터 접근 전 추가 인증 절차 구현

### 4. AI 분석 운영 고도화

- Supabase Edge Function을 거쳐 OpenAI를 호출하도록 설계해 **앱에 API 키를 두지 않고**, 사용자 JWT 검증으로 보호
- 심리학 논문을 참고해 프롬프트를 설계
- OpenAI Responses API의 JSON 구조화 응답으로 감정 리포트 UI 구성
- WorkManager 기반 백그라운드 분석, Room 저장 기반 재시도와 실패 히스토리 재요청, 입력 1,000자 제한
- OpenAI 데이터 전송 고지 관련 App Store 반려(5.1.1 / 5.1.2) 대응 및 해결

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="/images/bechoom_ai_flow_mobile.svg">
    <img src="/images/bechoom_ai_flow.svg" alt="비춤 0.2 AI 꿈 분석 호출 구조: Android 앱, Supabase Edge Function, OpenAI" width="100%">
  </picture>
</p>

---

## 🖼 스크린샷

<p align="center">
  <img src="https://github.com/chani01/portfolio_info/blob/main/images/bechoom/bechoom_login.png" width="100%">
</p>

---

## 📊 역할
- Android 단독 개발 · Supabase 백엔드 구성 | 기여도 100%

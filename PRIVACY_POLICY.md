# Wimming 개인정보처리방침

**시행일:** 2025년 2월 17일
**최종 수정일:** 2025년 2월 17일

Wimming(이하 "앱")은 사용자의 개인정보를 소중히 여기며, 관련 법령에 따라 개인정보를 보호하고 있습니다. 본 개인정보처리방침은 앱이 수집하는 정보, 사용 목적, 보호 방법에 대해 설명합니다.

---

## 1. 수집하는 정보

### 1.1 Apple HealthKit 데이터
앱은 사용자의 명시적 동의 하에 Apple HealthKit을 통해 다음 데이터를 읽어옵니다:

- 수영 워크아웃 기록
- 수영 거리
- 수영 스트로크 수
- 심박수
- 활동 에너지(칼로리)

### 1.2 사용자 제공 정보
앱 사용 과정에서 사용자가 직접 입력하는 정보:

- 닉네임
- 나이
- 성별
- 수영장 길이 (25m/50m)

### 1.3 앱 사용 데이터
앱 개선을 위해 Firebase Analytics를 통해 비식별화된 사용 통계를 수집합니다:

- 화면 조회 이벤트
- 기능 사용 빈도
- 앱 성능 데이터

이 데이터는 개인을 식별할 수 없는 집계된 형태로만 수집됩니다.

---

## 2. 정보의 사용 목적

수집된 정보는 다음 목적으로만 사용됩니다:

| 목적 | 사용 데이터 |
|------|------------|
| 수영 기록 분석 및 통계 제공 | HealthKit 데이터 |
| AI 코칭 피드백 생성 | 수영 기록, 사용자 프로필 |
| 맞춤형 훈련 플랜 생성 | 수영 기록, 사용자 프로필, 목표 |
| 앱 품질 개선 | 비식별 사용 통계 |

---

## 3. 제3자 데이터 공유

### 3.1 Google Gemini API
AI 코칭 및 훈련 플랜 생성을 위해 다음 데이터가 Google Gemini API로 전송됩니다:

- 수영 세션 데이터 (거리, 시간, 페이스, 심박수, 스트로크)
- 사용자 프로필 (나이, 성별, 수영장 길이)
- 훈련 목표 및 요청 사항

이 데이터는 HTTPS를 통해 암호화되어 전송되며, AI 응답 생성 목적으로만 사용됩니다. Google의 데이터 처리에 관한 자세한 내용은 [Google 개인정보처리방침](https://policies.google.com/privacy)을 참조하세요.

### 3.2 Firebase Analytics (Google)
비식별화된 앱 사용 통계가 Firebase를 통해 수집됩니다. 자세한 내용은 [Firebase 개인정보처리방침](https://firebase.google.com/support/privacy)을 참조하세요.

### 3.3 광고 목적 사용 금지
Apple HealthKit을 통해 수집된 건강 데이터는 광고, 데이터 마이닝, 또는 건강 관리 및 건강 연구 이외의 목적으로 사용되거나 제3자에게 공개되지 않습니다.

---

## 4. 데이터 저장

- **기기 내 저장:** 수영 기록 및 사용자 프로필은 사용자의 기기에 로컬로 저장됩니다.
- **클라우드 저장:** 건강 데이터는 iCloud 또는 외부 서버에 저장되지 않습니다.
- **서버 저장:** 앱은 별도의 서버를 운영하지 않으며, 사용자 데이터를 서버에 보관하지 않습니다.

---

## 5. 데이터 보관 및 삭제

- 앱을 삭제하면 기기에 저장된 모든 데이터가 삭제됩니다.
- HealthKit 데이터에 대한 접근 권한은 iOS 설정 > 건강 > 데이터 접근 및 기기에서 언제든지 철회할 수 있습니다.
- Firebase Analytics 데이터는 Google의 데이터 보관 정책에 따라 관리됩니다.

---

## 6. 아동의 개인정보

앱은 만 14세 미만 아동의 개인정보를 의도적으로 수집하지 않습니다.

---

## 7. 개인정보처리방침의 변경

본 방침이 변경되는 경우, 앱 내 공지 또는 본 페이지를 통해 알려드립니다.

---

## 8. 문의

개인정보 처리에 관한 문의사항이 있으시면 아래로 연락해 주세요:

- **이메일:** eddieollogue@gmail.com
- **GitHub:** [github.com/eddieollogue](https://github.com/eddieollogue)

---

# Wimming Privacy Policy

**Effective Date:** February 17, 2025
**Last Updated:** February 17, 2025

## Information We Collect

### Apple HealthKit Data
With your explicit consent, the app reads the following data from Apple HealthKit:
- Swimming workout records
- Swimming distance
- Swimming stroke count
- Heart rate
- Active energy burned (calories)

### User-Provided Information
- Nickname, age, gender, pool length preference

### Usage Analytics
Anonymous, aggregated usage statistics via Firebase Analytics.

## How We Use Your Information

- To analyze swimming records and provide statistics
- To generate AI coaching feedback and personalized training plans
- To improve app quality

## Third-Party Data Sharing

### Google Gemini API
Swimming session data and user profile information are sent to Google Gemini API via HTTPS for AI coaching and training plan generation. This data is used solely for generating AI responses. See [Google Privacy Policy](https://policies.google.com/privacy).

### Firebase Analytics
Anonymous app usage statistics are collected via Firebase. See [Firebase Privacy Policy](https://firebase.google.com/support/privacy).

### No Advertising Use
Health data collected through Apple HealthKit is never used for advertising, data mining, or any purpose other than health management and health research.

## Data Storage
- All data is stored locally on your device.
- Health data is not stored in iCloud or on external servers.
- The app does not operate its own servers.

## Data Retention and Deletion
- Deleting the app removes all locally stored data.
- HealthKit access can be revoked at any time through iOS Settings > Health > Data Access & Devices.

## Children's Privacy
The app does not intentionally collect personal information from children under 14.

## Contact
- **Email:** eddieollogue@gmail.com
- **GitHub:** [github.com/eddieollogue](https://github.com/eddieollogue)

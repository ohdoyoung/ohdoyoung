<p align="center">
  <img src="./profile-banner.svg" width="100%" alt="Oh Doyoung — Vision AI and Backend Engineer" />
</p>

## 👋 오도영 · Oh Doyoung

[포트폴리오](https://odoyoung-vision-studies.dhehdud45678.chatgpt.site/) · [이력과 프로젝트](https://odoyoung-vision-studies.dhehdud45678.chatgpt.site/profile.html) · [Tistory](https://dhehdud456.tistory.com/)

[주식회사 달구](https://dallgoo.com/about)에서 **AI 솔루션 개발자**로 일하고 있습니다. 카메라 영상으로 가슴압박 시점과 깊이를 추정하는 모델을 만들고, 여러 장치에서 촬영한 영상과 깊이 데이터를 수집하는 시스템을 개발합니다. 모델이 예측한 값은 마네킹 센서 기록과 대조하고, 소프트웨어를 배포한 뒤에는 장비를 재부팅해 서비스가 다시 시작되는지 확인합니다.

### 대표 프로젝트

#### [소생의 달인](https://odoyoung-vision-studies.dhehdud45678.chatgpt.site/sosaeng.html) · 심폐소생술 훈련 키오스크

- Python으로 작성된 경기·채점 엔진을 **C++20**으로 옮겼습니다. 개발 환경에서 같은 입력을 재생해 두 구현의 압박 채점 **7,592건**과 경기 요약 **160건**이 모두 일치하는 것을 확인했습니다.
- TCN으로 압박 시점을 찾고 ExtraTrees로 깊이를 추정하는 모델을 개발했습니다. 손이 내려갔다가 돌아오는 움직임을 특징으로 사용하고 ROCK 5C에서 추론을 최적화했습니다.
- 엔진과 운영 모니터를 패키징하고, 모니터를 닫아도 경기가 계속되도록 엔진과 영상 분석 서비스를 systemd로 관리했습니다.

#### [ABC 현장 촬영 시스템](https://odoyoung-vision-studies.dhehdud45678.chatgpt.site/capture.html) · 다중 장치 웹 촬영 도구

- IP 카메라 4대와 D435i의 녹화 구간을 맞추고, 촬영 후 받은 로키드 안경 영상까지 같은 회차에 묶어 저장했습니다.
- 서버 연결이 끊기면 현장 디스크에 원본을 보관하고 다음 실행 때 다시 전송하도록 구현했습니다. 파일이 온전히 도착했는지는 체크섬으로, 녹화 중 프레임에 문제가 없었는지는 장치별 기록으로 확인했습니다.

### 모바일 앱

| 프로젝트 | 개발 형태 | 담당한 일 |
| :--- | :--- | :--- |
| [SoundScape](https://github.com/ohdoyoung/SoundScape) | 1인 개발 · iOS · SwiftUI | 앨범과 곡을 검색하고 곡별로 감정과 메모를 남기는 음악 일기를 만들었습니다. |
| [MediBot](https://github.com/2024-SMHRD-KDT-LangIntelligence-1/MediBot) | 팀 개발 · Flutter | 앱 UI·UX를 설계하고 백엔드 API를 개발했으며 데이터베이스를 구성했습니다. |

### 이력

| 기간 | 소속 | 역할 |
| :--- | :--- | :--- |
| 2026.07 – 현재 | 주식회사 달구 | AI 솔루션 개발자 |
| 2025.10 – 2026.06 | 하이시큐어 | 정보보안 엔지니어 · 대전 지역 공공기관 유지보수 |

스마트인재개발원 수료(2024.09 – 2025.04) · 정보처리기능사(2019)

### 기술 스택

| 분야 | 기술 |
| :--- | :--- |
| 언어 | C++20 · Python · Java · Swift · Dart · JavaScript |
| 영상 처리 | OpenCV · FFmpeg |
| 모바일 | iOS · Android · Flutter · SwiftUI |
| 웹·백엔드 | React · Spring Boot · Spring Data JPA · FastAPI · Flask · WebSocket |
| 데이터 저장 | MySQL · SQLite · Core Data |
| 시스템 운영 | Rocky Linux · Debian · Ubuntu · Docker · systemd |

### 그 밖의 공개 프로젝트

| 프로젝트 | 소개 | 규모·기술 |
| :--- | :--- | :--- |
| **[Backend Field Manual](https://github.com/ohdoyoung/-backend-field-manual)** | 실패 재현과 완료 증거를 중심으로 설계한 백엔드·AI 실전 교재 | 160 classes · FastAPI · AI/CV/RAG |
| **[취약했네](https://github.com/ohdoyoung/secure-check)** | 코드 보안 결과를 건강검진처럼 보여주는 SAST MVP | 166 rules · Spring Boot · React |
| **[ctx](https://github.com/ohdoyoung/ctx-gc)** | 긴 에이전트 작업의 검증 가능한 상태를 보존하는 Codex skill | 60 valid evaluation runs |
| **[SkillResidue](https://github.com/ohdoyoung/-SkillResidue)** | 스킬이 무관한 후속 작업에 남기는 행동 잔류를 측정하는 실험 프로토콜 | 26/26 behavioral checks |

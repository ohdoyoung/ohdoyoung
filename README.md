<a href="https://ohdoyoung.github.io/"><img src="./pixel.svg" width="100%" alt="Doyoung Oh · AI Solutions Developer — 포트폴리오 열기"></a>

### 오도영 · AI Solutions Developer at DALLGOO

카메라가 읽은 움직임을 실시간 피드백으로 바꿉니다.<br>
동작을 추정하는 모델을 만들고, 엣지 장비에서 C++ 엔진이 한 프레임을 처리하는 시간을 줄입니다.

**[포트폴리오 ↗](https://ohdoyoung.github.io/)**　 [기술 노트](https://ohdoyoung.github.io/#notes)　 [Velog](https://velog.io/@ohdoyoung/posts)

### Tech Stack

<a href="https://ohdoyoung.github.io/#skills">
 <picture>
  <source media="(max-width: 740px)" srcset="./skills/mobile.svg">
  <img src="./skills/desktop.svg" width="100%" alt="AI · 컴퓨터 비전 — C++20, Python, OpenCV, PyTorch / 백엔드 · DB — Java, Spring Boot, FastAPI, MySQL / 프론트엔드 — JavaScript, TypeScript, React, Vue.js / 모바일 — Swift, Dart, Flutter, Firebase / 엣지 · 인프라 — NVIDIA Jetson, Linux, Docker, GitHub Actions">
 </picture>
</a>

### Modeling

- **Optical Flow**　[`cpr_motion`](https://ohdoyoung.github.io/#workflow)에서 손과 마네킹을 추적해 압박을 시작한 순간과 가장 깊이 누른 순간을 찾았습니다.
- **CNN 앙상블**　움직임과 윤곽 변화를 분석한 여러 CNN의 예측값을 합쳐 가슴압박 깊이를 추정했습니다.
- **Random Forest**　습관 추천 실험에서는 완료 횟수와 활동 시간을 담은 예시 데이터로 분류 모델을 학습하고 Core ML로 변환했습니다.

### Selected Projects

- **[소생의 달인](https://ohdoyoung.github.io/#motion)**　가슴압박 시점과 깊이를 추정하는 `cpr_motion`을 직접 구현했습니다. C++ 엔진의 프레임 처리와 전송을 최적화해 화면 지연 중앙값을 **109.1ms에서 71.1ms**로 줄였습니다.
- **[OSCE-EYE](https://ohdoyoung.github.io/#edge)**　Jetson과 DGX Spark의 C++ 엔진을 연결하고, 장비 제어용 에이전트와 FastAPI 서버, 실습 결과 대시보드를 개발했습니다.
- **[ABC 현장 촬영 시스템](https://ohdoyoung.github.io/#capture)**　여러 카메라의 영상과 연속 사진을 같은 시간축에서 재생하고, 필요한 파일만 NAS로 전송하도록 개선했습니다.

### Side Projects

**[MediBot](https://ohdoyoung.github.io/#medibot)**　복약 관리 앱의 UI·UX와 API, 데이터베이스를 담당했습니다.<br>
**[이면록](https://ohdoyoung.github.io/#ink)**　문양을 그려 이야기를 이어가는 취미 웹 RPG입니다.

---

<img src="./pixel-mark.svg" width="18" alt="">　**[픽셀](https://ohdoyoung.github.io/#pixel)**　Codex 사용량에 따라 자라는 제 포트폴리오 마스코트예요.

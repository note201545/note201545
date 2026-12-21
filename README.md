## 안녕하세요, 김철영입니다

자율주행 시뮬레이션, 실시간 백엔드, 딥러닝 모델을 설계부터 실험·발표까지 완성해 온 신입 소프트웨어 엔지니어입니다.

---

### [크라우드 소싱 기반 자율주행 커스터마이징 플랫폼](https://github.com/note201545/cits-autonomous-driving-platform)
> 캡스톤디자인 경진대회 포스터 발표 부문 **장려상**

<img src="assets/cits-platform.jpg" width="720" alt="웹 관제 대시보드와 CARLA 차량 실시간 연동 화면">

End-to-End 자율주행 에이전트 **TransFuser++** 가 같은 구간에서 반복 실패(56회 중 완주 2회)하는 문제를, 재학습 대신 현장 정보로 보완했습니다.
도로 제보를 **FastAPI** 서버로 모으고 **WebSocket** 으로 실시간 중계했으며, **Gemini API** 가 만든 주행 지침은 허용 행동 검증과 관리자 승인을 거쳐서만 **CARLA** 주행 루프에 주입되게 했습니다.

| 지표 (Leaderboard 2.0 시나리오 30, 지침 1건) | 적용 전 | 적용 후 |
|---|:---:|:---:|
| 문제 구간 통과 | 0/10 | **26/26** |
| 목적지 완주 | 0/10 | **22/26** |
| 평균 진행도 | 52.80% | **95.92%** |

---

### [Reality View 축소 재현 — 카메라 4대로 그리는 위에서 본 주행 화면](https://github.com/note201545/reality-view-bev)
> [데이터·모델 (Hugging Face)](https://huggingface.co/kcy15)

<img src="assets/reality-view.jpg" width="720" alt="CARLA 주행 화면과 모델이 그린 블록 화면 비교">

IPM(역원근 변환)은 높이가 있는 물체를 길게 늘어뜨리기 때문에, 카메라 4대를 함께 보고 BEV 지도를 추론하는 **VED(변분 인코더-디코더)** 를 **PyTorch** 로 만들고 블록 화면으로 렌더링했습니다.
공개 데이터셋 **Cam2BEV** 로 IPM·결정적 모델과 비교한 뒤, Ubuntu 노트북의 **CARLA** 에서 5만 장을 직접 수집해 확장했습니다.

- 학습 모델이 IPM보다 정확: mIoU **0.47 → 0.62**
- Cam2BEV 모델은 CARLA에서 0.205로 급락 → 직접 수집 데이터와 **IPM + U-Net 구조(ipm_ved)** 로 **0.775**
- 데이터 5배보다 구조 변경의 효과가 더 컸음 (1만 장 ipm_ved가 5만 장 모델보다 +0.16)

---

### 연락

- 포트폴리오: [note201545.github.io](https://note201545.github.io)
- 전화: 010-6775-4764
- Hugging Face: [huggingface.co/kcy15](https://huggingface.co/kcy15)

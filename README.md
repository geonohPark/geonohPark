### 안녕하세요, 박건오입니다

**Biomedical Physical AI**를 연구합니다. 다지 로봇 손을 단 양팔 로봇이 모방학습과 강화학습으로 정교한 조작을 배우고, 시뮬레이션에서 학습한 정책이 실물 로봇에서도 동작하도록 만드는 데 관심이 있습니다.

- 🎓 경희대학교 생체의공학과 학사 (2027.02 졸업 예정), 전자공학 다전공
- 🔬 경희대학교 생체의공학과 석사과정 입학 예정 (2027.03, 지도교수 김태성)
- 🤖 관심 분야: Robot Learning · Imitation Learning · Bimanual Manipulation · Sim-to-Real

---

### 📌 Projects

#### [ACT vs. Diffusion Policy for Bimanual Manipulation](https://github.com/geonohPark/bimanual-act-vs-diffusion)
학사학위논문 (생체의공학과) · `PyTorch` `LeRobot` `Isaac Lab` `ROS 2`

협력 방식이 다른 두 양팔 과제에서 ACT와 Diffusion Policy를 같은 조건으로 비교하고, 실물 OpenMANIPULATOR-X 양팔에 이식했습니다.
- 순차 협력 과제에서 ACT 58.4% vs Diffusion 39.2%. 단계별 분석으로 첫 단계의 차이가 곱으로 누적됨을 보임
- LeRobot 없이 PyTorch만으로 도는 추론 서버로 변환하고 원본과 출력이 비트 단위로 일치함을 검증 → 실물에서도 같은 경향 확인
- 원격 조작 시연 직접 수집, Diffusion Policy 직접 구현(초기 단계)

#### [Task-Progress Information for Bimanual Long-Horizon Imitation](https://github.com/geonohPark/bimanual-task-progress-imitation)
졸업 프로젝트 (전자공학과, 3인) · `PyTorch` `Isaac Lab` `ACT`

같은 장면이 반복되는 양팔 장기 작업에서, 정책에 진행 정보를 주는 33가지 방식을 같은 조건·비용 기준으로 비교했습니다.
- 최근 3–4초의 관절값만 추가해 성공률 1–5% → 79–89% (파라미터 +0.7%, 학습 시간 동일)
- 긴 기억이 오히려 손해인 이유(copycat)를 영상 의존도 실험으로 직접 측정
- 연구 설계, 환경·전문가 구현, 학습, 평가·분석 주도

#### [EMG Morse Typing Interface](https://github.com/geonohPark/emg-morse-typing-interface)
응용전자회로실험 프로젝트 (2인) · `Arduino` `OrCAD PSpice` `Analog Circuit`

주먹을 쥐는 근전도 신호만으로 모스부호를 입력하는 보조 타이핑 장치를 만들었습니다.
- 계측 증폭기, 대역통과·60 Hz 노치 필터, 정류 회로로 EMG 신호 처리 → 근전도만으로 "HELLO WORLD" 입력 성공
- 근육 피로를 줄이려고 단/장 판별을 수축 시간 대신 수축 세기로 바꾸고, 히스테리시스로 오입력 방지
- 펌웨어 전체 작성 (보정, 모스 디코딩, OLED·LCD 출력)

#### Other Projects
- [Chest X-ray Pneumonia Classification](https://github.com/geonohPark/chest-xray-pneumonia-classification) · 직접 설계한 CNN과 ResNet-50 전이학습 비교, Grad-CAM으로 판단 근거 시각화 · `PyTorch`

---

### 🛠 Tech Stack

| | |
|---|---|
| **Robot Learning** | PyTorch, LeRobot, ACT, Diffusion Policy |
| **Simulation** | Isaac Sim, Isaac Lab |
| **Robotics** | ROS 2, OpenMANIPULATOR-X (Dynamixel), Inverse Kinematics |
| **Signal · Embedded** | 생체신호 처리 (EMG, PPG), Arduino, MATLAB |
| **Languages** | Python, C++, MATLAB |

---

📫 Contact: pgo9481@khu.ac.kr

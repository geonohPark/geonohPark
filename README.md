### 안녕하세요, 박건오입니다 👋

**양팔 로봇 조작을 위한 모방학습**을 연구합니다. 시뮬레이션에서 학습한 정책을 실물 로봇까지 옮기는 과정에 관심이 많습니다.

- 🎓 경희대학교 생체의공학과 학사 (2027.02 졸업 예정), 전자공학 복수전공 <!-- TODO: 복수전공 여부 확인 -->
- 🔬 경희대학교 생체의공학과 석사과정 입학 예정 (지도교수 김태성) <!-- TODO: 입학 시기 확인 -->
- 🤖 관심 분야: Robot Learning · Imitation Learning · Bimanual Manipulation · Sim-to-Real

---

### 📌 Projects

#### [ACT vs. Diffusion Policy for Bimanual Manipulation](https://github.com/geonohPark/bimanual_act_vs_diffusion)
`학사학위논문 (생체의공학과)` · `PyTorch` `LeRobot` `Isaac Lab` `ROS 2`

협력 방식이 다른 두 양팔 과제에서 ACT와 Diffusion Policy를 같은 조건으로 비교하고, 실물 OpenMANIPULATOR-X 양팔에 이식했습니다.
- 순차 협력 과제에서 ACT 58.4% vs Diffusion 39.2%. 단계별 분석으로 첫 단계의 차이가 곱으로 누적됨을 보임
- LeRobot 없이 PyTorch만으로 도는 추론 서버로 변환하고 원본과 출력이 비트 단위로 일치함을 검증 → 실물에서도 같은 경향 확인
- 원격 조작 시연 직접 수집, Diffusion Policy 직접 구현(초기 단계)

#### [Task-Progress Information for Bimanual Long-Horizon Imitation](https://github.com/geonohPark/bimanual_task_progress_imitation)
`졸업 프로젝트 (전자공학과, 3인)` · `PyTorch` `Isaac Lab` `ACT`

같은 장면이 반복되는 양팔 장기 작업에서, 정책에 진행 정보를 주는 33가지 방식을 같은 조건·비용 기준으로 비교했습니다.
- 최근 3–4초의 관절값만 추가해 성공률 1–5% → 79–89% (파라미터 +0.7%, 학습 시간 동일)
- 긴 기억이 오히려 손해인 이유(copycat)를 영상 의존도 실험으로 직접 측정
- 연구 설계, 환경·전문가 구현, 학습, 평가·분석 주도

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

📫 Contact: <!-- TODO: 공개할 이메일 -->

# Hi, I'm Hojin 👋

로봇이 스스로 균형을 잡고 움직이게 만드는 일에 관심이 많습니다.
시뮬레이션에서 로봇을 만들고, 강화학습으로 제어를 가르치고, 실물로 옮길 수 있는 설계까지 고민합니다.

- 🔭 지금 하는 일: **날아다니는 사람형 로봇**의 자세 제어 학습, 그 제어를 실물에서 돌려 볼 **걷고 나는 휴머노이드** 설계
- 🌱 관심 분야: 다양한 형태의 로봇 제어 · 강화학습 · sim-to-real · 자율주행
- 📫 연락처: [hojinch@korea.ac.kr](mailto:hojinch@korea.ac.kr)

![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat&logo=nvidia&logoColor=white)
![Isaac Lab](https://img.shields.io/badge/Isaac%20Lab-76B900?style=flat&logo=nvidia&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-F5792A?style=flat&logo=blender&logoColor=white)

---

## 🛸 AEGIS-FLIGHT

<sub>**A**erial **E**nhanced **G**eneralized **I**ntelligent **S**tabilization for **FLIGHT**</sub>

**추진체만으로 공중에 떠서 균형을 잡는 사람형 로봇 — 강화학습 자세 제어**

<p align="center">
  <img src="media/aegis_hover.gif" width="560" alt="AEGIS-FLIGHT 호버"><br>
  <sub>학습된 정책으로 추진체 8개만 써서 떠 있는 모습 (Isaac Lab, 4배속)</sub>
</p>

로봇의 모양이나 추진체 배치가 달라도 같은 방식으로 공중 자세를 잡을 수 있을까?
이 질문에서 시작한 프로젝트입니다. 첫 실험체는 관절 없는 사람 모양 몸체(키 1.75 m, 80 kg)이고, 팔·다리·몸통에 추진체 8개를 달았습니다. 각 추진체의 추력만 조절해서 제자리에 떠 있도록 PPO로 학습시켰습니다.

다만 시뮬레이션만으로는 실제로 날 수 있는지까지 검증하기 어렵습니다. 그래서 AEGIS를 실물에서 작동시킬 로봇을 따로 설계하고 있습니다 → [Humanoid](#-humanoid)

| | |
|---|---|
| 시뮬레이터 | NVIDIA Isaac Sim 6.0 / Isaac Lab 3.0 — 병렬 환경 1,024개 |
| 학습 | PPO (rsl_rl) · 관찰 20차원 → 추진체 8개 추력 · MLP 64-64 |
| 상태 | 🟡 Phase 1 진행 중 (저고도 호버 단계 달성) |

**지금까지 결과** (시뮬레이션, 학습 seed 3개)

| 시험 | 결과 |
|---|---|
| 60초 연속 호버 | 3 / 3 |
| 시작 위치·자세·속도를 바꾼 23가지 경우 × seed 3개 | 69 / 69 |
| 무작위 시작 상태 (위치 / 자세 / 속도 / 셋 동시) | 300 / 300 |

<details>
<summary>개발 노트</summary>

- **단순한 기체로 먼저 확인했습니다.** 추진체 4개짜리 상자로 학습·평가 흐름을 먼저 만들었습니다. 이 과정에서 정책이 대각선 두 추진체만 세게 쓰는 "배분 쏠림" 현상을 발견했고, 사람형 기체의 추진체 배치를 정할 때 이를 미리 계산해 반영했습니다.
- **학습 전에 물리를 검증했습니다.** 시뮬레이터 초기화 직후 남아 있던 회전 속도가 측정을 흐리는 문제를 찾아 고쳤고, 힘·토크 적용부터 초기화까지 12단계 점검을 통과한 뒤 학습을 시작했습니다.
- **통과 기준을 먼저 정했습니다.** 시험마다 기준을 미리 적고, seed 3개가 모두 통과해야 인정했습니다. 실패한 실험도 지우지 않고 기록합니다.
- **다음 단계:** 목표 높이를 올렸을 때도 안정한지 확인 → 외란 대응 → 추진체 고장 대응 → 실물 기체(Humanoid)에 적용

</details>

---

## 🤖 Humanoid

**AEGIS를 실제로 띄워 볼 실물 로봇 — 걷기도 하고 날기도 하는 휴머노이드**

시뮬레이션에서 통과한 제어가 실제 기체에서도 통하는지는 시뮬레이션만으로 확인하기 어렵습니다. 그래서 AEGIS를 실제로 작동시키기 위해, 실물로 만들 로봇인 모델1과 모델2를 설계했습니다. 다리로 걷다가 필요하면 추진체로 나는 휴머노이드이고, 지금은 실물 제작 전 설계와 시뮬레이션 검증 단계입니다.

<p align="center">
  <img src="media/humanoid_flight.gif" width="480" alt="모델2 비행"><br>
  <sub>모델2 이륙 → 호버 → 착지 비행 시뮬레이션. 색 막대는 각 추진체의 추력 (Isaac Lab, 3배속)</sub>
</p>

<table align="center">
  <tr>
    <td align="center"><img src="media/humanoid_walk.gif" width="400" alt="모델2 걷기"></td>
    <td align="center"><img src="media/humanoid_grasp.gif" width="400" alt="왼팔 잡기"></td>
  </tr>
  <tr>
    <td align="center"><sub>강화학습으로 배운 걷기<br>(16,384개 병렬 환경에서 학습)</sub></td>
    <td align="center"><sub>설계한 왼팔로 1 L 생수병(1.05 kg) 옮기기<br>(물리 시뮬레이션, 2배속)</sub></td>
  </tr>
</table>

| 모델 | 크기 | 특징 | 상태 |
|---|---|---|---|
| 모델1 | 키 70~85 cm급 · 약 5 kg | 3D 프린팅 몸체, 서보 + 덕트 팬 | ⏸ 보류 |
| 모델2 | 키 약 175 cm · 약 52 kg (설계 추정) | 추진체 8개(아래팔 2 · 종아리 2 · 가슴 4), 구동기 직접 설계 | 🟢 진행 중 |

**한 일**

- 🌀 **추진체 설계** — 날개 요소 이론으로 110 mm 덕트 팬을 설계하고 SU2로 덕트 주변 공기 흐름을 해석
- ⚙️ **구동기·뼈대** — 3D 프린팅용 사이클로이드 감속기(39:1), 2D 위상 최적화(SIMP)로 뼈대 판 경량화
- ✈️ **비행 검증** — 팬 하나가 꺼지는 경우까지 넣어 Isaac Lab에서 비행 시험 반복
- 🚶 **걷기 학습** — 16,384개 병렬 환경 PPO, 평가 72회 넘어짐 0회 (발목 토크 한계 문제 개선 중)
- 🦾 **물건 잡기** — 손가락 관절 14개짜리 손으로 생수병·머그컵을 잡아 들어 옮기기 (역기구학 + PD 제어)
- ✍️ **팔 조작 학습** — 왼팔로 펜을 쥐고 글씨 쓰기, 펜 끝 평균 오차 0.36 mm

---

## 🖥️ 연구 환경

| 부품 | 사양 |
|---|---|
| CPU | AMD Ryzen 9 9950X3D2 (16코어 32스레드) |
| GPU | NVIDIA GeForce RTX 5090 32GB |
| RAM | DDR5 64GB (6000MHz) |
| 메인보드 | GIGABYTE X870E AORUS ELITE X3D |
| 저장장치 | WD_BLACK SN850X 2TB NVMe + Seagate IronWolf 4TB HDD |
| OS | Windows 11 Pro |
| 3D 프린터 | Bambu Lab P1S |

| 분야 | 도구 |
|---|---|
| 로봇 시뮬레이션 | NVIDIA Isaac Sim 6.0, Isaac Lab 3.0 |
| 강화학습 | PyTorch (CUDA 12.8), rsl_rl |
| 설계·해석 | build123d / OpenCASCADE, SU2, gmsh, Blender |
| 개발 | Python, Git, VS Code, Claude Code, Codex |

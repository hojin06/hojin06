# Hi, I'm Hojin 👋

로봇이 스스로 균형을 잡고 움직이게 만드는 일에 관심이 많습니다.
시뮬레이션에서 로봇을 만들고, 강화학습으로 제어를 가르치고, 실물로 옮길 수 있는 설계까지 고민합니다.

- 🔭 지금 하는 일: **날아다니는 사람형 로봇**의 자세 제어 학습, 그 제어를 실물에서 돌려 볼 **걷고 나는 휴머노이드** 설계
- 🎯 목표: 날 수 있는 모든 로봇이 함께 쓰는 **공용 비행 제어기**
- 🌱 관심 분야: 다양한 형태의 로봇 제어 · 강화학습 · sim-to-real · 자율주행
- 📫 연락처: [hojinch@korea.ac.kr](mailto:hojinch@korea.ac.kr)

![Isaac Sim](https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat&logo=nvidia&logoColor=white)
![Isaac Lab](https://img.shields.io/badge/Isaac%20Lab-76B900?style=flat&logo=nvidia&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-F5792A?style=flat&logo=blender&logoColor=white)

---

## 📖 여기까지 온 길

**시작.** 2024년 무렵, 피지컬 AI 붐 속에서 아틀라스가 덤블링하는 영상을 봤습니다. 크고 작은 휴머노이드를 직접 만드는 사람들의 영상도 보였습니다. LLM 덕분에 로봇 개발의 문턱이 낮아졌다는 생각이 들었고, 나도 할 수 있을 것 같았습니다.

**로봇의 눈.** 수중 로봇(ROV)을 만드는 모임에서 비전을 맡았습니다. 어두운 강바닥을 보려면 먼저 어두운 영상을 밝히는 법을, 그다음 물의 탁함을 걷어내는 법을 익혀야 했습니다. 그렇게 LUNA를 만들고, LUNA2로 보완하고, 그 위에 물속용 MARINE을 만들었습니다. 모임이 해산되면서 이 작업은 여기서 멈췄습니다.

**로봇의 몸.** 로봇이 스스로 관절을 움직여 무게중심을 옮기면서 안정적으로 날 수 있을까? 순수한 궁금증에서 AEGIS-FLIGHT를 시작했습니다. 왜 하필 사람 모양이냐면, 아이언맨이 떠올랐기 때문입니다.

**앞으로.** AEGIS를 완성해서, 날 수 있는 모든 로봇이 함께 쓰는 공용 제어기로 만들고 싶습니다. ROS 2 패키지나 ROS 같은 시스템으로 내놓아 많은 연구자가 쓸 수 있게 하는 것이 목표입니다. 넘어야 할 벽도 있습니다. 로켓 엔진이나 제트 엔진은 명령을 내린 뒤 추력이 나오기까지 지연이 큰 것으로 알고 있어서, 이 지연을 다루는 일은 앞으로 풀 과제입니다.

| 시기 | 한 일 |
|---|---|
| 2026.05 | 🌙 LUNA — 어두운 영상 밝히기 |
| 2026.06 | 🔦 LUNA2 · 📄 LUNA 논문 투고 · 🛸 AEGIS-FLIGHT 시작 |
| 2026.07 | 🌊 MARINE — 탁한 물속 영상 보정 |
| 2026.08 | 🛸 AEGIS 시뮬레이션에서 60초 연속 호버 |
| 2026.11 ~ | 🤖 AEGIS를 실물에서 돌릴 휴머노이드 설계 |

---

## 🛸 AEGIS-FLIGHT

<sub>**A**erial **E**nhanced **G**eneralized **I**ntelligent **S**tabilization for **FLIGHT**</sub>

**추진체만으로 공중에 떠서 균형을 잡는 사람형 로봇 — 강화학습 자세 제어**

<p align="center">
  <img src="media/aegis_hover.gif" width="560" alt="AEGIS-FLIGHT 호버"><br>
  <sub>학습된 정책으로 추진체 8개만 써서 떠 있는 모습 (Isaac Lab, 4배속)</sub>
</p>

최종 목표는 로봇의 모양이나 추진체 배치가 달라도, 관절까지 함께 쓰면서 공중 자세를 잡는 제어기입니다.
지금은 그 첫 단계로, 관절을 고정한 사람 모양 몸체(키 1.75 m, 80 kg)가 추진체만으로 균형을 잡는 문제를 풀고 있습니다. 추진체 8개의 추력만 조절해서 제자리에 떠 있도록 PPO로 학습시켰습니다.

<p align="center">
  <img src="media/aegis_thrusters.png" width="620" alt="AEGIS-0.1 추진체 배치도"><br>
  <sub>추진체 8개의 위치와 미는 방향. 손·발바닥·등 위쪽·종아리 뒤에 2개씩 (실제 시뮬레이션 치수)</sub>
</p>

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
- **다음 단계:** 목표 높이를 올렸을 때도 안정한지 확인 → 외란 대응 → 추진체 고장 대응 → 여러 기체에 통하는 제어 → 관절까지 함께 쓰는 비행. 실물 검증은 Humanoid에서 합니다.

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

## 🔬 그 밖의 프로젝트 — 어두운 곳·물속에서도 잘 보이게

수중 로봇의 카메라로 어두운 강바닥을 보는 것이 출발점이었습니다. 세 단계로 이어지고, 단계마다 앞에서 드러난 한계를 고쳤습니다.

> **LUNA** 밤 사진 밝히기 → **LUNA2** 검출이 잘 되도록 다시 설계 → **MARINE** 물속 환경으로 옮기기

### 🌊 MARINE — 탁한 물속을 또렷하게 · 저장소 비공개

<sub>**M**odified version of lun**A** **R**econstructed **I**n order to **N**avigate sea **E**nvironment</sub>

<p align="center">
  <img src="media/marine_dive.gif" width="800" alt="왼쪽 원본, 오른쪽 MARINE 보정"><br>
  <sub>스쿠버다이빙하며 직접 찍은 영상. 왼쪽이 원본, 오른쪽이 MARINE으로 보정한 화면</sub>
</p>

LUNA2 구조를 그대로 가져와, 탁한 물속 영상의 색 번짐과 뿌연 산란을 걷어내도록 다시 학습시켰습니다.

<details>
<summary>자세히</summary>

- 어두운 영상용 가중치를 그대로 쓰면 무처리보다도 나빴습니다(UIEB PSNR 18.0 → 15.3 dB). 이를 출발점으로 다시 학습해 **21.6 dB**(SSIM 0.795 → 0.888)까지 올렸습니다.
- 색이 심하게 틀어진 녹색·노란색 물처럼 학습 데이터에 드문 경우를 다루려고, 물리 모델로 탁한 물 영상을 합성해 함께 학습했습니다.
- 물속 물체 검출(DUO)에서는 검출 성능이 오르지 않았습니다(mAP@50 0.852 → 0.845). 그래서 MARINE의 쓸모는 사람이 보는 화질 개선 쪽이라고 결론 내렸습니다.

</details>

### 🔦 LUNA2 — "보기 좋은 사진"보다 "검출이 잘 되는 사진" · [저장소](https://github.com/hojin06/LUNA2)

LUNA로 밝힌 사진을 객체 검출기에 넣어 보니 오히려 물체를 더 놓쳤습니다. 사진을 256×256으로 줄였다 키우는 과정에서 작은 물체가 뭉개지는 것이 한 원인이었고, 그래서 원본 해상도 그대로 처리하는 구조로 다시 설계했습니다.

<table align="center">
  <tr>
    <td align="center"><img src="media/luna2_before.jpg" width="400" alt="LUNA2 적용 전: 밤 도로"></td>
    <td align="center"><img src="media/luna2_after.jpg" width="400" alt="LUNA2 적용 후"></td>
  </tr>
  <tr>
    <td align="center"><sub>전처리 전 — 밤 도로</sub></td>
    <td align="center"><sub>LUNA2 적용 후</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="media/luna2_zoom_luna.jpg" width="400" alt="확대: LUNA 결과"></td>
    <td align="center"><img src="media/luna2_zoom_luna2.jpg" width="400" alt="확대: LUNA2 결과"></td>
  </tr>
  <tr>
    <td align="center"><sub>확대 — LUNA: 256×256으로 줄였다 키워서 뭉개짐</sub></td>
    <td align="center"><sub>확대 — LUNA2: 원본 해상도 그대로, 표지판 글씨까지 보임</sub></td>
  </tr>
</table>

<details>
<summary>자세히</summary>

- LUNA로 밝힌 사진은 검출기(YOLOv8n) 성능이 ExDark mAP@50 0.447 → 0.346으로 떨어졌습니다. 향상 없이 256×256으로 줄였다 키우기만 해도 약 5포인트가 떨어졌습니다.
- bilateral grid 구조(HDRNet 방식)로 새로 설계했습니다. DARK FACE 6,000장 mAP@50: 원본 0.113 · LUNA 0.077 → **LUNA2 0.127**
- 다음 단계로, 고정된 검출기의 손실을 향상 모델 학습에 직접 넣는 학습 과정도 구현했습니다.
- 다만 Zero-DCE·SCI 같은 기존 방법보다는 아직 낮습니다. 또 검출기를 어두운 영상으로 다시 학습시키면 전처리하지 않은 원본이 가장 좋았습니다. "전처리는 검출기가 어두운 환경에 맞지 않을 때만 도움이 된다"는 결론까지 그대로 기록했습니다.

</details>

### 🌙 LUNA — 작은 보드에서 도는 저조도 영상 향상 · [저장소](https://github.com/hojin06/LUNA_Low_Light_Enhancement)

어두운 사진을 밝게 복원하는 작은 GAN입니다. Jetson Orin Nano 같은 소형 보드에서 돌리는 것을 목표로 파라미터를 약 20만 개로 줄였습니다.

<table align="center">
  <tr>
    <td align="center"><img src="media/luna_before.jpg" width="400" alt="LUNA 적용 전: 어두운 밤거리"></td>
    <td align="center"><img src="media/luna_after.jpg" width="400" alt="LUNA 적용 후"></td>
  </tr>
  <tr>
    <td align="center"><sub>전처리 전 — 어두운 밤거리</sub></td>
    <td align="center"><sub>LUNA 적용 후</sub></td>
  </tr>
</table>

<img align="right" src="media/award_tsum.jpg" width="240" alt="T-SUM 데이터분석/인공지능 경진대회 최우수상">

- 🏆 **최우수상** — 2026학년도 1학기 T-SUM 데이터분석/인공지능 경진대회 Track 2 (고려대학교 교내 대회, 팀 수상)
- 📄 **논문 투고** — 「LUNA: 임베디드 자율주행 인식을 위한 경량 도메인 정합 저조도 전처리 모듈」을 써서 제어·로봇·시스템학회에 투고했습니다(2026.06). 심사까지 받았지만 게재로 이어지지는 않았습니다.

<br clear="right">

<details>
<summary>자세히</summary>

- U-Net(깊이별 분리 합성곱) + PatchGAN, 지도학습으로 먼저 학습한 뒤 GAN으로 다듬는 2단계 학습
- LOL 평가셋 PSNR 19.72 dB · SSIM 0.823, ONNX FP16 변환 후 모델 크기 0.40 MB (화질 손실 0.003 dB)

</details>

<sub>LUNA·LUNA2의 전/후 이미지는 각 저장소 코드로 모델을 다시 학습시켜 처리한 결과입니다. 입력 사진(Wikimedia Commons):
밤거리 © <a href="https://commons.wikimedia.org/wiki/File:Vologda,_Vologda_Oblast,_Russia_-_panoramio_(40).jpg">Svetlov Artem</a>, <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a> ·
밤 도로 © <a href="https://commons.wikimedia.org/wiki/File:NHP_Traffic_Stop_on_Mount_Charleston.jpg">Noah Wulf</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.
처리한 이미지는 원본 사진과 같은 라이선스를 따릅니다.</sub>

### 🖐️ 작은 프로젝트

- **Camera-Based HandMouse** · [저장소](https://github.com/hojin06/Camera-Based-HandMouse) — 웹캠으로 손동작을 인식해 마우스를 움직이고 클릭·드래그·스크롤하는 프로그램 (MediaPipe)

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

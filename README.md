# Hojin

로봇을 만들고 시뮬레이션을 돌리면서 남기는 기록.

요즘은 추진체로 나는 사람형 로봇의 자세 제어를 학습시키고, 그걸 실물로 돌려 볼 휴머노이드를 설계하고 있다.
로봇 제어, 강화학습, sim-to-real, 자율주행에 관심이 있다.

연락은 [hojinch@korea.ac.kr](mailto:hojinch@korea.ac.kr)

---

## 어쩌다 시작했나

2024년쯤 피지컬 AI 붐이 일 때, 아틀라스가 덤블링하는 영상을 봤다. 크고 작은 휴머노이드를 직접 만드는 사람들 영상도 봤다. LLM 덕분에 개발이 쉬워지고 문턱도 낮아진 것 같았고, 그럼 나도 할 수 있겠다 싶었다.

먼저 만든 건 로봇의 눈 쪽이었다. 수중 ROV를 만드는 모임에서 비전 담당이었는데, 어두운 강바닥을 보려면 저조도 영상부터 다룰 줄 알아야 했고 탁도를 걷어내는 법도 익혀야 했다. 그래서 LUNA를 만들었고, 그걸 보완한 게 LUNA2, 물속용으로 옮긴 게 MARINE이다. 모임이 해산되면서 이 작업은 거기서 멈췄다.

AEGIS는 순전히 궁금해서 시작했다. 날아다니는 로봇이 스스로 관절을 움직여 무게중심을 옮기면서 안정적으로 날 수 있을까? 사람 모양인 건 그냥 아이언맨이 떠올라서다.

나중에는 AEGIS를 완성해서, 날 수 있는 로봇이면 다 같이 쓸 수 있는 공용 제어기로 만들고 싶다. ROS 2 패키지든 ROS 같은 시스템이든, 다른 연구자들이 가져다 쓸 수 있는 형태로. 걸리는 건 로켓 엔진이나 제트 엔진이다. 추력이 나오기까지 지연이 꽤 있는 걸로 아는데, 이건 나중에 풀 숙제로 남겨 둔다.

| 시기 | 한 일 |
|---|---|
| 2026.05 | LUNA |
| 2026.06 | LUNA2, LUNA 논문 투고, AEGIS-FLIGHT 시작 |
| 2026.07 | MARINE |
| 2026.08 | AEGIS, 시뮬레이션에서 60초 연속 호버 |
| 2026.11 ~ | AEGIS를 실물로 돌려 볼 휴머노이드 설계 |

---

## AEGIS-FLIGHT

<sub>**A**erial **E**nhanced **G**eneralized **I**ntelligent **S**tabilization for **FLIGHT**</sub>

추진체만으로 공중에 떠서 균형을 잡는 사람형 로봇. 자세 제어는 강화학습으로 가르친다.

<p align="center">
  <img src="media/aegis_hover.gif" width="560" alt="AEGIS-FLIGHT 호버"><br>
  <sub>학습된 정책이 추진체 8개만 써서 떠 있는 모습 (Isaac Lab, 4배속)</sub>
</p>

최종적으로는 로봇 모양이나 추진체 배치가 달라져도, 관절까지 같이 쓰면서 공중 자세를 잡게 하고 싶다.
지금은 그 첫 단계다. 관절을 고정한 사람 모양 몸체(키 1.75 m, 80 kg)를 두고, 추진체 8개의 추력만 조절해서 제자리에 떠 있도록 PPO로 학습시켰다.

<p align="center">
  <img src="media/aegis_thrusters.png" width="620" alt="AEGIS-0.1 추진체 배치도"><br>
  <sub>추진체 위치와 미는 방향. 손, 발바닥, 등 위쪽, 종아리 뒤에 2개씩 (실제 시뮬레이션 치수)</sub>
</p>

시뮬레이션만으로는 진짜 날 수 있는지까지 확인하기 어렵다. 그래서 실물로 돌려 볼 로봇을 따로 설계하고 있다. 아래 [Humanoid](#humanoid)가 그거다.

| | |
|---|---|
| 시뮬레이터 | NVIDIA Isaac Sim 6.0 / Isaac Lab 3.0, 병렬 환경 1,024개 |
| 학습 | PPO (rsl_rl), 관찰 20차원 → 추진체 8개 추력, MLP 64-64 |
| 상태 | Phase 1 진행 중. 저고도 호버까지 됐다 |

지금까지 나온 결과 (시뮬레이션, 학습 seed 3개)

| 시험 | 결과 |
|---|---|
| 60초 연속 호버 | 3 / 3 |
| 시작 위치·자세·속도를 바꾼 23가지 경우 × seed 3개 | 69 / 69 |
| 무작위 시작 상태 (위치 / 자세 / 속도 / 셋 동시) | 300 / 300 |

<details>
<summary>개발 노트</summary>

- 처음부터 사람형으로 하지 않고, 추진체 4개짜리 상자로 학습·평가 흐름부터 만들었다. 그때 정책이 대각선 두 추진체만 세게 쓰는 "배분 쏠림"이 나왔다. 사람형 추진체 배치를 정할 때는 이걸 미리 계산해서 반영했다.
- 학습 전에 물리부터 확인했다. 시뮬레이터 초기화 직후에 회전 속도가 남아 있어서 측정이 흐려지는 문제를 찾아 고쳤고, 힘·토크 적용부터 초기화까지 12단계 점검을 통과한 다음에 학습을 시작했다.
- 통과 기준은 시험 전에 적어 둔다. seed 3개가 모두 통과해야 인정하고, 실패한 실험도 지우지 않고 남긴다.
- 다음에 할 것: 목표 높이를 올려도 안정한지 확인 → 외란 대응 → 추진체 고장 대응 → 여러 기체에 통하는 제어 → 관절까지 같이 쓰는 비행. 실물 검증은 Humanoid에서 한다.

</details>

---

## Humanoid

AEGIS를 실제로 띄워 보려고 설계하는 로봇. 걷다가 필요하면 추진체로 난다.

모델1과 모델2 두 가지를 설계했다. 아직 실물은 없고, 만들기 전에 설계를 다듬으면서 시뮬레이션으로 확인하는 중이다.

<p align="center">
  <img src="media/humanoid_flight.gif" width="480" alt="모델2 비행"><br>
  <sub>모델2가 이륙해서 떠 있다가 착지하는 시뮬레이션. 색 막대는 추진체별 추력 (Isaac Lab, 3배속)</sub>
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
| 모델1 | 키 70~85 cm급, 약 5 kg | 3D 프린팅 몸체, 서보 + 덕트 팬 | 보류 |
| 모델2 | 키 약 175 cm, 약 52 kg (설계 추정) | 추진체 8개(아래팔 2, 종아리 2, 가슴 4), 구동기 직접 설계 | 진행 중 |

여기까지 해 본 것들

- 추진체: 날개 요소 이론으로 110 mm 덕트 팬을 설계하고, 덕트 주변 공기 흐름은 SU2로 해석했다.
- 구동기와 뼈대: 3D 프린팅용 사이클로이드 감속기(39:1)를 설계했다. 뼈대 판은 2D 위상 최적화(SIMP)로 무게를 줄였다.
- 비행: 팬 하나가 꺼지는 경우까지 넣어서 Isaac Lab에서 반복해 시험했다.
- 걷기: 16,384개 병렬 환경에서 PPO로 학습했고, 평가 72회 동안 넘어지지 않았다. 발목 토크가 한계에 걸리는 문제는 아직 고치는 중이다.
- 잡기: 손가락 관절 14개짜리 손으로 생수병과 머그컵을 들어 옮겼다. 이건 학습이 아니라 역기구학 + PD 제어다.
- 글씨 쓰기: 왼팔로 펜을 쥐고 쓰도록 학습시켰다. 펜 끝 평균 오차는 0.36 mm.

---

## 그 밖의 프로젝트 — 어두운 곳·물속에서도 잘 보이게

수중 로봇 카메라로 어두운 강바닥을 보려던 게 출발점이다. LUNA로 밤 사진을 밝히고, LUNA2에서 검출이 잘 되도록 다시 설계하고, MARINE에서 물속으로 옮겼다.

### MARINE (저장소 비공개)

<sub>**M**odified version of lun**A** **R**econstructed **I**n order to **N**avigate sea **E**nvironment</sub>

<p align="center">
  <img src="media/marine_dive.gif" width="800" alt="왼쪽 원본, 오른쪽 MARINE 보정"><br>
  <sub>스쿠버다이빙하면서 찍은 영상. 왼쪽이 원본, 오른쪽이 MARINE으로 보정한 화면</sub>
</p>

LUNA2 구조를 그대로 가져와서, 탁한 물속 영상의 색 번짐과 뿌연 산란을 걷어내도록 다시 학습시켰다.

<details>
<summary>자세히</summary>

- 어두운 영상용 가중치를 그대로 쓰니 아무 처리도 안 한 것보다 나빴다(UIEB PSNR 18.0 → 15.3 dB). 거기서부터 다시 학습해서 21.6 dB(SSIM 0.795 → 0.888)까지 올렸다.
- 녹색이나 노란색으로 심하게 틀어진 물은 학습 데이터에 드물다. 그래서 물리 모델로 탁한 물 영상을 합성해 같이 학습시켰다.
- 물속 물체 검출(DUO)에서는 성능이 오르지 않았다(mAP@50 0.852 → 0.845). MARINE은 사람이 보는 화질을 개선하는 데 쓰는 게 맞다고 결론 내렸다.

</details>

### LUNA2 · [저장소](https://github.com/hojin06/LUNA2)

LUNA로 밝힌 사진을 객체 검출기에 넣어 봤더니 오히려 물체를 더 놓쳤다. 사진을 256×256으로 줄였다 키우면서 작은 물체가 뭉개지는 게 원인 중 하나였다. 그래서 원본 해상도 그대로 처리하는 구조로 다시 설계했다.

<table align="center">
  <tr>
    <td align="center"><img src="media/luna2_before.jpg" width="400" alt="LUNA2 적용 전: 밤 도로"></td>
    <td align="center"><img src="media/luna2_after.jpg" width="400" alt="LUNA2 적용 후"></td>
  </tr>
  <tr>
    <td align="center"><sub>원본, 밤 도로</sub></td>
    <td align="center"><sub>LUNA2 적용 후</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="media/luna2_zoom_luna.jpg" width="400" alt="확대: LUNA 결과"></td>
    <td align="center"><img src="media/luna2_zoom_luna2.jpg" width="400" alt="확대: LUNA2 결과"></td>
  </tr>
  <tr>
    <td align="center"><sub>LUNA 확대. 256×256으로 줄였다 키워서 뭉개진다</sub></td>
    <td align="center"><sub>LUNA2 확대. 원본 해상도라 표지판 글씨까지 보인다</sub></td>
  </tr>
</table>

<details>
<summary>자세히</summary>

- LUNA로 밝힌 사진에서는 검출기(YOLOv8n) 성능이 ExDark mAP@50 0.447 → 0.346으로 떨어졌다. 밝히지 않고 256×256으로 줄였다 키우기만 해도 약 5포인트가 떨어졌다.
- bilateral grid 구조(HDRNet 방식)로 새로 설계했다. DARK FACE 6,000장 mAP@50은 원본 0.113, LUNA 0.077, LUNA2 0.127.
- 그다음으로, 고정된 검출기의 손실을 향상 모델 학습에 직접 넣는 과정도 구현해 뒀다.
- Zero-DCE나 SCI 같은 기존 방법보다는 아직 낮다. 검출기를 어두운 영상으로 다시 학습시키면 전처리하지 않은 원본이 제일 좋았다. 결국 전처리는 검출기가 어두운 환경에 맞지 않을 때만 도움이 된다.

</details>

### LUNA · [저장소](https://github.com/hojin06/LUNA_Low_Light_Enhancement)

어두운 사진을 밝게 복원하는 작은 GAN. Jetson Orin Nano 같은 소형 보드에서 돌리는 걸 목표로 파라미터를 약 20만 개까지 줄였다.

<table align="center">
  <tr>
    <td align="center"><img src="media/luna_before.jpg" width="400" alt="LUNA 적용 전: 어두운 밤거리"></td>
    <td align="center"><img src="media/luna_after.jpg" width="400" alt="LUNA 적용 후"></td>
  </tr>
  <tr>
    <td align="center"><sub>원본, 어두운 밤거리</sub></td>
    <td align="center"><sub>LUNA 적용 후</sub></td>
  </tr>
</table>

<img align="right" src="media/award_tsum.jpg" width="240" alt="T-SUM 데이터분석/인공지능 경진대회 최우수상">

2026년 1학기에 교내 T-SUM 데이터분석/인공지능 경진대회(Track 2)에 팀으로 나가서 최우수상을 받았다.

그걸 바탕으로 논문도 써 봤다. 「LUNA: 임베디드 자율주행 인식을 위한 경량 도메인 정합 저조도 전처리 모듈」이라는 제목으로 2026년 6월에 제어·로봇·시스템학회에 투고했는데, 심사에서 탈락했다.

<br clear="right">

<details>
<summary>자세히</summary>

- U-Net(깊이별 분리 합성곱) + PatchGAN. 지도학습으로 먼저 학습하고 GAN으로 다듬는 2단계로 학습시켰다.
- LOL 평가셋에서 PSNR 19.72 dB, SSIM 0.823. ONNX FP16으로 변환하면 0.40 MB이고 화질 손실은 0.003 dB였다.

</details>

<sub>LUNA·LUNA2의 전/후 이미지는 각 저장소 코드로 모델을 다시 학습시켜 처리한 결과다. 입력 사진(Wikimedia Commons):
밤거리 © <a href="https://commons.wikimedia.org/wiki/File:Vologda,_Vologda_Oblast,_Russia_-_panoramio_(40).jpg">Svetlov Artem</a>, <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a> ·
밤 도로 © <a href="https://commons.wikimedia.org/wiki/File:NHP_Traffic_Stop_on_Mount_Charleston.jpg">Noah Wulf</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.
처리한 이미지는 원본 사진과 같은 라이선스를 따른다.</sub>

### Camera-Based HandMouse · [저장소](https://github.com/hojin06/Camera-Based-HandMouse)

웹캠으로 손동작을 인식해서 마우스를 움직이고 클릭, 드래그, 스크롤하는 작은 프로그램. MediaPipe를 썼다.

---

## 연구 환경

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

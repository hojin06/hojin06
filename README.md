# Hojin

고려대학교 세종캠퍼스 미래모빌리티학과 학부생

로봇을 만들고 시뮬레이션을 돌리면서 남기는 기록.

<p align="center">
  <a href="#humanoid-코드-비공개"><img src="media/humanoid_flight.gif" width="480" alt="추진체로 나는 휴머노이드 시뮬레이션"></a><br>
  추진체로 나는 휴머노이드 시뮬레이션<br>(Isaac Lab, 3배속)
</p>

<p align="center">
  <a href="#luna">LUNA</a> ·
  <a href="#luna2">LUNA2</a> ·
  <a href="#marine-저장소-비공개">MARINE</a> ·
  <a href="#aegis-flight-저장소-비공개">AEGIS-FLIGHT</a> ·
  <a href="#humanoid-코드-비공개">Humanoid</a> ·
  <a href="#camera-based-handmouse">HandMouse</a>
</p>

요즘 하는 두 가지.

- 추진체로 나는 사람형 로봇의 자세 제어를 학습시키는 중
- 그걸 실물로 돌려 볼 휴머노이드를 설계하는 중

관심 있는 건 로봇 제어, 강화학습, sim-to-real, 자율주행.<br>
연락은 [hojinch@korea.ac.kr](mailto:hojinch@korea.ac.kr)

---

## 흐름

### 계기

2024년쯤 피지컬 AI 붐이 일 때, 아틀라스가 덤블링하는 영상을 봤습니다.<br>
크고 작은 휴머노이드를 직접 만드는 사람들 영상도 봤습니다.

LLM 덕분에 개발이 쉬워지고 문턱도 낮아진 것 같았습니다.<br>
그럼 나도 할 수 있겠다 싶었습니다.

### LUNA에서 MARINE까지

수중 ROV를 만드는 모임에서 비전 담당이었습니다.

어두운 강바닥을 보려면 저조도 영상부터 다룰 줄 알아야 했습니다.<br>
탁도를 걷어내는 법도 익혀야 했습니다.

그래서 LUNA를 만들고, 보완해서 LUNA2를 만들고, 물속용으로 옮겨 MARINE을 만들었습니다.<br>
모임이 해산되면서 이 작업은 거기서 멈췄습니다.

### AEGIS

수중로봇 팀에서 카메라 전처리 다음으로 부딪힌 게 자세 제어였습니다.<br>
이걸 해결하려고 범용 자세 제어 알고리즘을 만들기 시작했습니다.

그러다 아이디어가 더 커져서, 휴머노이드를 포함한 모든 로봇으로 목표를 넓혔습니다.<br>
그러면서 순수하게 궁금해진 것.

> 날아다니는 로봇이 스스로 관절을 움직여 무게중심을 옮기면서 안정적으로 날 수 있을까?

사람 모양인 건 아이언맨이 떠올라서입니다.

### 나중에 하고 싶은 것

AEGIS를 완성해서, 날 수 있는 로봇이면 다 같이 쓸 수 있는 공용 제어기로 만들고 싶습니다.<br>
ROS 2 패키지든 ROS 같은 시스템이든, 다른 연구자들이 가져다 쓸 수 있는 형태로.

걸리는 건 로켓 엔진이나 제트 엔진.<br>
추력이 나오기까지 지연이 꽤 있는 걸로 아는데, 이건 나중에 풀 숙제로 남겨 둡니다.

### 연표

| 시기 | 한 일 |
|---|---|
| 2026.05 | LUNA |
| 2026.06 | LUNA2, LUNA 논문 투고, AEGIS-FLIGHT 시작 |
| 2026.07 | MARINE |
| 2026.08 | AEGIS, 시뮬레이션에서 60초 연속 호버 |
| 2026.11&nbsp;~ | AEGIS를 실물로 돌려 볼 휴머노이드 설계 |
| 2026.12 | 학과 AI 자율주행 경진대회 "호랑이 택배" 대상(1위, 3인 팀) |

---

## 어두운 곳·물속에서도 잘 보이게

수중 로봇 카메라로 어두운 강바닥을 보려던 게 출발점.

- **LUNA**: 밤 사진을 밝힙니다
- **LUNA2**: 검출이 잘 되도록 LUNA를 재설계했습니다
- **MARINE**: LUNA2를 물속으로 옮겼습니다

### [LUNA](https://github.com/hojin06/LUNA_Low_Light_Enhancement)

**L**ightweight **U**-**N**et **A**dversarial Network

어두운 사진을 밝게 복원하는 작은 GAN.<br>
Jetson Orin Nano 같은 소형 보드에서 돌리는 걸 목표로 파라미터를 약 20만 개까지 줄였습니다.

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="media/luna_before.jpg" width="400" alt="LUNA 적용 전: 어두운 밤거리"></td>
    <td align="center" width="50%"><img src="media/luna_after.jpg" width="400" alt="LUNA 적용 후"></td>
  </tr>
  <tr>
    <td align="center">원본, 어두운 밤거리</td>
    <td align="center">LUNA 적용 후</td>
  </tr>
</table>

**T-SUM 대회**

2026년 1학기 교내 데이터분석/인공지능 경진대회(Track 2)에서 최우수상을 받았습니다.<br>
수중로봇 팀으로 나갔고, 출품한 내용인 이미지 전처리는 본인이 전부 만들었습니다.

<p align="center">
  <img src="media/award_tsum.jpg" width="280" alt="T-SUM 데이터분석/인공지능 경진대회 최우수상">
</p>

**논문**

대회 내용을 바탕으로 논문도 써 봤습니다.<br>
2026년 6월에 제어·로봇·시스템학회에 투고했는데 심사에서 탈락했습니다.<br>
왜 필요한지 배경 설명이 부족했던 게 이유였던 걸로 기억합니다.

「LUNA: 임베디드 자율주행 인식을 위한 경량 도메인 정합 저조도 전처리 모듈」

<p align="center">
  <a href="https://github.com/hojin06/LUNA_Low_Light_Enhancement/blob/main/paper/LUNA_manuscript_unpublished.pdf"><img src="media/luna_paper_preview.png" width="700" alt="LUNA 논문 원고 첫 쪽: 제목, 저자, 영문 초록"></a><br>
  <a href="https://github.com/hojin06/LUNA_Low_Light_Enhancement/blob/main/paper/LUNA_manuscript_unpublished.pdf">원고 전문 PDF (미게재, 8쪽)</a>
</p>

논문에서 확인한 건, 사진을 잘 밝히는 것과 검출이 잘 되는 것은 다르다는 점.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/luna_detection_dark.png">
    <img src="media/luna_detection_light.png" width="460" alt="ExDark 7,363장 YOLOv8n mAP@0.5: 원본 0.447, LUNA 실내 위주 학습 0.282, 거리 사진 4,000장 추가 0.311, 거리 사진 30,000장 추가 0.346">
  </picture>
</p>

- 실내 위주 사진으로 학습한 LUNA를 거치면 원본보다 검출 성능이 크게 떨어졌습니다
- 거리 사진을 더해 다시 학습시키니 떨어진 폭이 39% 줄었습니다
- 그래도 원본을 넘지는 못했고, 이게 LUNA2로 이어졌습니다

<details>
<summary>자세히</summary>

- 구조는 U-Net(깊이별 분리 합성곱) + PatchGAN
- 지도학습으로 먼저 학습하고 GAN으로 다듬는 2단계로 학습시켰습니다
- LOL 평가셋에서 저장소에 적어 둔 모델은 PSNR 19.72 dB, SSIM 0.823
- 거리 사진까지 더해 학습한 논문 최종 모델은 PSNR 20.95 dB, SSIM 0.837
- ONNX FP16으로 변환하면 0.40 MB, 화질 손실은 0.003 dB

</details>

### [LUNA2](https://github.com/hojin06/LUNA2)

LUNA로 밝힌 사진을 객체 검출기에 넣어 봤더니 오히려 물체를 더 놓쳤습니다.<br>
사진을 256×256으로 줄였다 키우면서 작은 물체가 뭉개지는 게 원인 중 하나였습니다.

그래서 원본 해상도 그대로 처리하는 구조로 다시 설계했습니다.

<table align="center">
  <tr>
    <td align="center" width="50%"><img src="media/luna2_before.jpg" width="400" alt="LUNA2 적용 전: 밤 도로"></td>
    <td align="center" width="50%"><img src="media/luna2_after.jpg" width="400" alt="LUNA2 적용 후"></td>
  </tr>
  <tr>
    <td align="center">원본, 밤 도로</td>
    <td align="center">LUNA2 적용 후</td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="media/luna2_zoom_luna.jpg" width="400" alt="확대: LUNA 결과"></td>
    <td align="center" width="50%"><img src="media/luna2_zoom_luna2.jpg" width="400" alt="확대: LUNA2 결과"></td>
  </tr>
  <tr>
    <td align="center">LUNA 확대<br>256×256으로 줄였다 키워서 뭉개집니다</td>
    <td align="center">LUNA2 확대<br>원본 해상도라 표지판 글씨까지 보입니다</td>
  </tr>
</table>

<details>
<summary>자세히</summary>

**LUNA의 문제**

- LUNA로 밝힌 사진에서는 검출기(YOLOv8n) 성능이 떨어졌습니다 (ExDark mAP@50 0.447 → 0.346)
- 밝히지 않고 256×256으로 줄였다 키우기만 해도 약 5포인트가 떨어집니다

**다시 설계한 결과**

- bilateral grid 구조(HDRNet 방식)로 새로 설계했습니다
- 고정된 검출기의 손실을 향상 모델 학습에 직접 넣는 과정도 그다음 단계로 구현해 두었습니다

| DARK FACE 6,000장 | mAP@50 |
|---|---|
| 원본 | 0.113 |
| LUNA | 0.077 |
| LUNA2 | 0.127 |

**한계**

- Zero-DCE나 SCI 같은 기존 방법보다는 아직 낮습니다
- 검출기를 어두운 영상으로 다시 학습시키면 전처리하지 않은 원본이 제일 좋았습니다
- 결국 전처리는 검출기가 어두운 환경에 맞지 않을 때만 도움이 됩니다

</details>

<sub>LUNA·LUNA2의 전/후 이미지는 각 저장소 코드로 모델을 다시 학습시켜 처리한 결과입니다.<br>
입력 사진(Wikimedia Commons):
밤거리 © <a href="https://commons.wikimedia.org/wiki/File:Vologda,_Vologda_Oblast,_Russia_-_panoramio_(40).jpg">Svetlov Artem</a>, <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a> ·
밤 도로 © <a href="https://commons.wikimedia.org/wiki/File:NHP_Traffic_Stop_on_Mount_Charleston.jpg">Noah Wulf</a>, <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a><br>
처리한 이미지는 원본 사진과 같은 라이선스를 따릅니다.</sub>

### MARINE (저장소 비공개)

**M**odified version of lun**A** **R**econstructed **I**n order to **N**avigate sea **E**nvironment

LUNA2 구조를 그대로 가져와서 물속 영상으로 다시 학습시켰습니다.<br>
탁한 물의 색 번짐과 뿌연 산란을 걷어내는 게 목적.

<p align="center">
  <img src="media/marine_dive.gif" width="640" alt="왼쪽 원본, 오른쪽 MARINE 보정"><br>
  스쿠버다이빙하면서 찍은 영상. 왼쪽이 원본, 오른쪽이 MARINE으로 보정한 화면
</p>

<details>
<summary>자세히</summary>

**재학습**

- 어두운 영상용 가중치를 그대로 쓰니 아무 처리도 안 한 것보다 나빴습니다 (UIEB PSNR 18.0 → 15.3 dB)
- 거기서부터 다시 학습해서 21.6 dB까지 올렸습니다 (SSIM 0.795 → 0.888)

**합성 데이터**

- 녹색이나 노란색으로 심하게 틀어진 물은 학습 데이터에 드뭅니다
- 그래서 물리 모델로 탁한 물 영상을 합성해 같이 학습시켰습니다

**한계**

- 물속 물체 검출(DUO)에서는 성능이 오르지 않았습니다 (mAP@50 0.852 → 0.845)
- 사람이 보는 화질을 개선하는 데 쓰는 게 맞다고 결론 내렸습니다

</details>

---

## AEGIS-FLIGHT (저장소 비공개)

**A**erial **E**nhanced **G**eneralized **I**ntelligent **S**tabilization for **FLIGHT**

추진체만으로 공중에 떠서 균형을 잡는 로봇.<br>
자세 제어는 강화학습으로 가르칩니다.

수중로봇 팀에서 겪은 자세 제어 문제가 출발점.

<p align="center">
  <img src="media/aegis_hover.gif" width="480" alt="AEGIS-FLIGHT 호버"><br>
  학습된 정책이 추진체 8개만 써서 떠 있는 모습<br>(Isaac Lab, 4배속, 발표용으로 확대한 영상)
</p>

최종 목표는 로봇 모양이나 추진체 배치가 달라져도, 관절까지 같이 쓰면서 공중 자세를 잡는 것.

지금은 그 첫 단계.

- 관절을 고정한 사람 모양 몸체를 씁니다 (키 1.75 m, 80 kg)
- 추진체 8개의 추력만 조절해서 제자리에 떠 있도록 PPO로 학습시켰습니다

<p align="center">
  <img src="media/aegis_thrusters.png" width="520" alt="AEGIS-0.1 추진체 배치도"><br>
  추진체 위치와 미는 방향. 손, 발바닥, 등 위쪽, 종아리 뒤에 2개씩 (실제 시뮬레이션 치수)
</p>

시뮬레이션만으로는 진짜 날 수 있는지까지 확인하기 어렵습니다.<br>
그래서 실물로 돌려 볼 로봇을 따로 설계하고 있습니다. 아래 [Humanoid](#humanoid-코드-비공개)가 그것.

<table>
  <tr><th nowrap>항목</th><th>내용</th></tr>
  <tr><td nowrap>시뮬레이터</td><td>NVIDIA Isaac Sim 6.0 / Isaac Lab 3.0, 병렬 환경 1,024개</td></tr>
  <tr><td nowrap>학습</td><td>PPO (rsl_rl), 관찰 20차원 → 추진체 8개 추력, MLP 64-64</td></tr>
  <tr><td nowrap>상태</td><td>Phase 1 진행 중, 저고도 호버까지 됩니다</td></tr>
</table>

지금까지 나온 결과 (시뮬레이션, 학습 seed 3개)

| 시험 | 결과 |
|---|---|
| 60초 연속 호버 | 3 / 3 |
| 시작 위치·자세·속도를 바꾼 23가지 경우 × seed 3개 | 69 / 69 |
| 무작위 시작 상태 (위치 / 자세 / 속도 / 셋 동시) | 300&nbsp;/&nbsp;300 |

<details>
<summary>개발 노트</summary>

**상자부터 시작했습니다**

- 처음부터 사람형으로 하지 않고, 추진체 4개짜리 상자로 학습·평가 흐름부터 만들었습니다
- 이때 정책이 대각선 두 추진체만 세게 쓰는 "배분 쏠림"이 나왔습니다
- 사람형 추진체 배치를 정할 때는 이걸 미리 계산해서 반영했습니다

**학습 전에 물리부터 확인했습니다**

- 시뮬레이터 초기화 직후 회전 속도가 남아 있어서 측정이 흐려지는 문제를 찾아 고쳤습니다
- 힘·토크 적용부터 초기화까지 12단계 점검을 통과한 다음에 학습을 시작했습니다

**통과 기준은 시험 전에 적어 둡니다**

- seed 3개가 모두 통과해야 인정합니다
- 실패한 실험도 지우지 않고 남깁니다

**다음에 할 것**

1. 목표 높이를 올려도 안정한지 확인
2. 외란 대응
3. 추진체 고장 대응
4. 여러 기체에 통하는 제어
5. 관절까지 같이 쓰는 비행

실물 검증은 Humanoid에서 합니다.

</details>

---

## Humanoid (코드 비공개)

AEGIS를 실제로 띄워 보려고 설계하는 로봇.<br>
걷다가 필요하면 추진체로 나는 방식.

모델1과 모델2 두 가지를 설계했습니다.<br>
아직 실물은 없고, 만들기 전에 설계를 다듬으면서 시뮬레이션으로 확인하는 중.

<p align="center">
  <img src="media/humanoid_flight.gif" width="480" alt="모델2 비행"><br>
  모델2가 이륙해서 떠 있다가 착지하는 시뮬레이션. 색 막대는 추진체별 추력 (Isaac Lab, 3배속)
</p>

<p align="center">
  <img src="media/humanoid_walk.gif" width="480" alt="모델2 걷기"><br>
  강화학습으로 배운 걷기<br>(16,384개 병렬 환경에서 학습)
</p>

<p align="center">
  <img src="media/humanoid_grasp.gif" width="480" alt="왼팔 잡기"><br>
  설계한 왼팔로 1 L 생수병(1.05 kg) 옮기기<br>(물리 시뮬레이션, 2배속)
</p>

<table>
  <tr><th nowrap>모델</th><th>모델1</th><th>모델2</th></tr>
  <tr><td nowrap>크기</td><td>키 70~85 cm급<br>약 5 kg</td><td>키 약 175 cm<br>약 52 kg (설계 추정)</td></tr>
  <tr><td nowrap>특징</td><td>3D 프린팅 몸체<br>서보 + 덕트 팬</td><td>추진체 8개 (아래팔 2, 종아리 2, 가슴 4)<br>구동기 직접 설계</td></tr>
  <tr><td nowrap>상태</td><td>보류</td><td>진행 중</td></tr>
</table>

여기까지 해 본 것들

<table>
  <tr><th nowrap>부분</th><th>한 일</th></tr>
  <tr><td nowrap>추진체</td><td>날개 요소 이론으로 110 mm 덕트 팬을 설계했습니다<br>덕트 주변 공기 흐름은 SU2로 해석했습니다</td></tr>
  <tr><td nowrap>구동기·뼈대</td><td>3D 프린팅용 사이클로이드 감속기(39:1)를 설계했습니다<br>뼈대 판은 2D 위상 최적화(SIMP)로 무게를 줄였습니다</td></tr>
  <tr><td nowrap>비행</td><td>팬 하나가 꺼지는 경우까지 넣어서 Isaac Lab에서 반복해 시험했습니다</td></tr>
  <tr><td nowrap>걷기</td><td>16,384개 병렬 환경에서 PPO로 학습했습니다<br>평가 72회 동안 넘어지지 않았습니다<br>발목 토크가 한계에 걸리는 문제는 아직 고치는 중</td></tr>
  <tr><td nowrap>잡기</td><td>손가락 관절 14개짜리 손으로 생수병과 머그컵을 들어 옮겼습니다<br>학습이 아니라 역기구학 + PD 제어로 했습니다</td></tr>
  <tr><td nowrap>글씨 쓰기</td><td>왼팔로 펜을 쥐고 쓰도록 학습시켰습니다<br>펜 끝 평균 오차 0.36 mm</td></tr>
</table>

---

## 그 밖의 프로젝트

### [Camera-Based HandMouse](https://github.com/hojin06/Camera-Based-HandMouse)

웹캠으로 손동작을 인식해서 마우스를 움직이고 클릭, 드래그, 스크롤하는 작은 프로그램.<br>
MediaPipe를 씁니다.

---

## 컴퓨팅 환경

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

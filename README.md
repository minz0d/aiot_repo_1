<div align="center">

# 🛡️ T-SAFE
### 요양시설 사고 감지 및 대응 모니터링 시스템

**Tianji — Smart Alert & Facial Security Environment**

**Physical AI 로보틱스 실전랩 부트캠프** · AIoT 프로젝트 1팀 티엔찌 (7인) · 2026.10

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?logo=qt&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![YOLO](https://img.shields.io/badge/Ultralytics_YOLO-111F68?logo=yolo&logoColor=white) ![InsightFace](https://img.shields.io/badge/InsightFace-512D-FF6F00) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white)

<sub>얼굴 인식으로 출입을 관리하고, CCTV로 쓰러짐을 감지해 관리자에게 바로 알리는 요양시설 모니터링 시스템입니다</sub>

</div>

---

## 한눈에 보기

| | |
|---|---|
| **문제** | 야간·휴게시간처럼 지켜보는 눈이 적을 때 입소자의 쓰러짐을 늦게 발견함. 외부인 출입과 입소자의 무단 외출도 직원이 일일이 확인해야 함 |
| **해결** | 출입 카메라가 얼굴을 따라가며 신원과 출입 권한을 확인해 문을 제어하고, CCTV가 자세를 분석해 쓰러짐을 관리자 GUI에 알림 |
| **구성** | PC 4대 + Arduino로 나눈 분산 시스템. 출입 카메라(PC4) → 얼굴 인식(PC2) → 중앙 서버·DB·관리자 GUI(PC1), CCTV 쓰러짐 감지(PC3) |
| **내 역할** | **얼굴 인식 서비스와 관리자 GUI 담당.** PC2 얼굴 임베딩 서비스, 출입 카메라 UDP 스트리밍, PyQt6 관리자 GUI, GUI–서버 연동 구현 |

<div align="center">
<img src="docs/assets/overview.jpg" width="820" alt="얼굴 인식 출입 관리 · 정보 통합 관리 · 쓰러짐 자동 감지">
</div>

---

## 시연

<div align="center">

| 얼굴 인식 출입 제어 | CCTV 쓰러짐 감지 · 관리자 대응 |
|:---:|:---:|
| <img src="docs/assets/access-demo.gif" width="400" alt="출입 시연"> | <img src="docs/assets/fall-demo.gif" width="400" alt="쓰러짐 감지 시연"> |
| 얼굴 확인 → 출입 권한 판정 → 문 열림 → 기록 표시 | `FALL` 알림 → 관리자 Confirm → 현장 확인 → 상황 종료 |

<sub>전체 영상: [출입 관리 시연 (MP4)](docs/T_SAFE_demo.mp4) · [통합 시연 하이라이트 (MP4)](docs/T_SAFE_highlights.mp4)</sub>

</div>

---

## 동작 방식

<img src="docs/assets/system-architecture.png" width="820" alt="시스템 아키텍처">

| 구성 | 역할 | 기술 |
|:---|:---|:---|
| **PC4** 출입 카메라·도어 | 출입 카메라 영상 송신, 팬·틸트·출입문 서보 제어 | OpenCV · UDP · TCP Bridge · Arduino |
| **PC2** 얼굴 인식 | 사람·얼굴 검출, 추적 좌표 전송, 512차원 얼굴 임베딩 추출 | YOLO11 · InsightFace `buffalo_l` · Docker |
| **PC3** 쓰러짐 감지 | 사람 추적, 17관절 추출, 쓰러짐 판정 | YOLO Pose · ByteTrack · LSTM |
| **PC1** 중앙 서버 | 신원·권한 판정, 이벤트 저장, 장치 명령, GUI API | FastAPI · PostgreSQL · pgvector |
| **PC1** 관리자 GUI | 인원 관리, 출입·문 상태, CCTV·쓰러짐 알림 | PyQt6 · SQLite 캐시 |

### 1. 얼굴 인식 출입 제어

| 특징 벡터 생성 | 신원 확인 및 출입 권한 |
|:---:|:---:|
| <img src="docs/assets/face-embedding.png" width="400" alt="512차원 특징 벡터 생성"> | <img src="docs/assets/access-permission.png" width="400" alt="식별과 출입 권한"> |

1. **얼굴 추적** — PC4 카메라 영상을 UDP로 받아 YOLO로 사람·얼굴을 검출하고, 얼굴 좌표를 TCP로 보내 팬·틸트 모터가 얼굴을 따라가게 함
2. **특징 추출** — 품질 조건을 통과한 정면 얼굴만 촬영해 InsightFace로 512차원 벡터 생성 (L2 정규화)
3. **신원 확인** — 중앙 서버가 pgvector 유사도 검색으로 등록 인물을 찾고, **식별 여부와 출입 허용 여부를 따로 판정**
4. **문 제어** — 허용된 경우에만 PC4로 문 열림 명령 전송. 미등록·권한 없음이면 명령 미전송

### 2. CCTV 쓰러짐 감지

<img src="docs/assets/cctv-gui.png" width="820" alt="CCTV 모니터링 GUI">

1. **인식·추적** — CCTV/RTSP 영상에서 YOLO Pose로 17관절을 뽑고 ByteTrack으로 사람별 Track ID 유지
2. **행동 판정** — Track별 40프레임 관절 특징을 LSTM에 넣고, 자세 기하 조건과 함께 `normal` → `possible_fall` → `fall_confirmed` 상태 계산
3. **알림** — 확정되면 JPEG·관절·판정 JSON과 사고 이벤트를 중앙 서버로 보내고, GUI에 `FALL` 경고와 시설 안내도 위치 표시
4. **대응** — 관리자 Confirm → 현장 확인 → 상황 종료. 알림 상태만 바뀌고 기록은 유지

> 발표자료의 `PoseC3D · 48프레임`은 설계 단계 기준이고, 저장소 코드는 `YOLO26 Pose + ByteTrack + LSTM · 40프레임`으로 구현되어 있습니다.

### 3. 입소자·직원 정보 관리

| 인원 목록 및 상세 정보 | 새 인원 등록 |
|:---:|:---:|
| <img src="docs/assets/people-gui.png" width="400" alt="People GUI"> | <img src="docs/assets/register.png" width="400" alt="Register GUI"> |

관리자 GUI에서 입소자·직원의 기본 정보와 건강 정보를 등록·조회·수정·삭제하면 중앙 서버 API를 거쳐 PostgreSQL DB에 반영됩니다. `persons`·`face_templates`에 인물과 얼굴 벡터를, `access_events`·`door_commands`에 출입 기록을, `fall_events`·`alerts`에 사고와 처리 이력을 저장합니다.

<details><summary><strong>DB 구조 · 시퀀스 다이어그램</strong> — 클릭하여 펼치기</summary>

<br>

![DB 개요](docs/assets/database.png)

| 인원 등록·수정·삭제 | 얼굴 인식 출입 제어 |
|:---:|:---:|
| ![인원 CRUD 시퀀스](docs/diagrams/people-crud.png) | ![얼굴 인식 출입 시퀀스](docs/diagrams/face-access.png) |
| **쓰러짐 감지·알림 생성** | **관리자 확인·알림 종료** |
| ![쓰러짐 감지 시퀀스](docs/diagrams/fall-event.png) | ![알림 종료 시퀀스](docs/diagrams/fall-resolve.png) |

</details>

---

## 저장소 구조

```
aiot_repo_1/
├── device/                       # PC4 · Arduino 장치
│   ├── door_face_camera/         # 출입 카메라 UDP 송신
│   ├── door_controller/          # 출입문 서보 제어
│   ├── cctv_tracking_servo/      # 팬·틸트 추적 서보
│   └── image_sender/
├── service/
│   ├── ai_service/
│   │   ├── face_recongnition/    # PC2 얼굴 검출 · 임베딩 · 좌표 전송
│   │   └── fall_detection/       # PC3 YOLO Pose · LSTM 쓰러짐 감지
│   └── main_service/             # PC1 FastAPI 중앙 서버 · PostgreSQL
├── ui/gui/Current/               # PyQt6 관리자 GUI
├── test/
└── docs/                         # 발표자료 · 시퀀스 다이어그램 · 시연 영상
```

## 실행

```bash
# 중앙 서버 + PostgreSQL (http://localhost:8101/docs)
cd service/main_service
docker compose up -d --build

# 관리자 GUI (서버 없이 샘플 데이터로 실행)
python3 -m venv ui/gui/.venv
ui/gui/.venv/bin/pip install -r ui/gui/Current/requirements.txt
bash ui/gui/Current/start_linux.sh

# 출입 카메라(PC4) → 얼굴 인식(PC2)
bash device/door_face_camera/start.sh --pc2-ip <FACE_AI_PC_IP> --camera 0
bash service/ai_service/face_recongnition/start.sh --pc1-host <MAIN_SERVER_IP> --udp-port 8766

# CCTV 쓰러짐 감지(PC3)
cd service/ai_service/fall_detection
python3 run_fall_detection.py --source <VIDEO_PATH>
```
> 얼굴 인식은 NVIDIA GPU와 Docker가 필요합니다. 모듈별 준비 사항은 [얼굴 인식](service/ai_service/face_recongnition/README.md) · [쓰러짐 감지](service/ai_service/fall_detection/README.md) · [GUI](ui/gui/README_KO.md) README에 있습니다. 결과는 프로토타입·데모 기준입니다.

---

## 팀원

| 이름 | 역할 |
|------|------|
| 장현우 (팀장) | 출입 관리 · 얼굴 추적 |
| **김민지** | **출입 관리 · 얼굴 인식 · 관리자 GUI** |
| 원지승 | 출입 관리 보조 |
| 장윤호 | 쓰러짐 감지 |
| 김진욱 | 입소자·직원 정보 등록·수정·삭제 |
| 윤중호 | 시스템 설계 · 시퀀스 다이어그램 |
| 이채민 | 시스템 설계 · 중앙 서버 · DB |

## 발표 자료

<div align="center">

[![발표자료 미리보기](presentation_preview.png)](presentation.pdf)

</div>

> 이미지를 클릭하면 [presentation.pdf](presentation.pdf) 전체(26쪽)를 GitHub PDF 뷰어로 볼 수 있습니다.

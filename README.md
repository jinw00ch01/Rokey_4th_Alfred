# ALFRED: 교통허브 다중 AMR 릴레이 에스코트 시스템

![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros)
![Nav2](https://img.shields.io/badge/Nav2-AMCL%20%2B%20SLAM-2E7D32)
![TurtleBot4](https://img.shields.io/badge/Robot-TurtleBot4%20%C3%97%202-6DB33F)
![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-React%2018-3178C6?logo=typescript&logoColor=white)
![YOLOv8n](https://img.shields.io/badge/YOLOv8n-OAK--D%20Depth-00FFFF)
![Flask](https://img.shields.io/badge/Flask-SQLite-000000?logo=flask&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Realtime-3ECF8E?logo=supabase&logoColor=white)

> 지하철역 같은 교통허브에서 층마다 한 대씩 둔 로봇이 승객 안내를 이어받아 목적지까지 동행한다.
> 시각장애인은 "헬로 알프레드"라고 부르면 화면을 만지지 않고 안내받고, 로봇은 옷에 붙인 ArUco 마커를 보며 걸음 속도를 맞춘다.

ROKEY 7기 지능1 프로젝트 · 2026-06-07 ~ 2026-06-12 · 팀 프로젝트 (Team ALFRED)

**바로 가기** · [인터페이스 정의서](docs/인터페이스_정의서_v2_1.md) · [키오스크 UI](src/alfred_interaction/README.md) · [키오스크 실행 가이드](src/alfred_interaction/RUN.md) · [관제 서버](src/alfred_monitor_server/README.md) · [비전 구조](src/alfred_vision/ARCHITECTURE.md) · [시스템 설계도 (draw.io)](docs/alfred_system_design.drawio) · [발표 자료 그림](docs/assets/presentation/)

https://github.com/user-attachments/assets/b988af48-3752-41f4-8be4-e3be68de9d6f

<p align="center"><sub>시연 영상. 일반인 층 이동 에스코트, 시각장애인 에스코트, 순찰 중 화재, 환자, 분실물 대응, 장애물 회피와 CCTV 위치 추정을 담았다. 팀원 이름 자막은 가렸다.</sub></p>

---

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [해결한 문제](#2-해결한-문제)
3. [시스템 구성](#3-시스템-구성)
4. [동작 흐름](#4-동작-흐름)
5. [핵심 기술](#5-핵심-기술)
6. [주요 설계 결정](#6-주요-설계-결정)
7. [문제 해결 사례](#7-문제-해결-사례)
8. [검증 결과](#8-검증-결과)
9. [담당 역할](#9-담당-역할)
10. [빠른 시작](#10-빠른-시작)
11. [리포지토리 구조](#11-리포지토리-구조)
12. [문서 지도](#12-문서-지도)
13. [한계와 다음 단계](#13-한계와-다음-단계)

---

## 1. 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 한 줄 설명 | 층마다 한 대씩 둔 TurtleBot4 두 대가 승객 안내를 이어받는 ROS 2 에스코트 시스템 |
| 사용자 흐름 | 키오스크 터치 또는 "헬로 알프레드" → 목적지 확인 → 로봇 동행 → 층이 다르면 환승 지점에서 다음 로봇이 인수 → 도착 안내 |
| 로봇 | TurtleBot4 2대. `robot2`는 1층 순찰과 에스코트, `robot4`는 2층 안내 |
| 센서 | OAK-D(RGB + Depth) · RPLIDAR A1M8 · Create3 IMU와 오도메트리 · 키오스크 웹캠(ArUco) · CCTV 역할의 Astra 카메라 |
| 소프트웨어 | ROS 2 Humble · Nav2 · Python · Ultralytics YOLOv8n · OpenCV ArUco · React 18 + TypeScript + Vite · Flask · SQLite · Supabase · Vercel · Three.js |
| 외부 서비스 | Soniox `stt-rt-v4`(STT) · Claude Haiku 4.5(LLM) · 브라우저 내장 음성 합성(TTS) |
| 트랙 | T1 Interaction · T2 Driving · T3 Server/UI/DB · T4 CV |
| 규모 | 개발 커밋 54건 · ROS 패키지 8개 · Python 약 6,900줄 · 키오스크 웹 약 9,100줄 |
| 발표 | 「지하철 에스코트 로봇 ALFRED」 최종 발표 (2026-06-12) |

발표 자료에서 가져온 그림과 내용은 설명에 "발표 자료"라고 적었다. 그림 파일은 [`docs/assets/presentation/`](docs/assets/presentation/)에 있다. 발표 자료와 코드가 다른 값은 코드를 따랐고, 차이는 해당 항목에 적었다.

**기획 배경 (발표 자료)**

<p align="center">
  <img src="docs/assets/presentation/background-demand.png" alt="교통약자와 고령화, 교통허브 수요, 외국인과 다국어 수요 수치와 다중 로봇 릴레이 구조" width="560"><br>
  <sub>주제를 정한 근거와 차별점 (발표 자료). 수치 출처는 발표 자료에 적힌 대로 국토교통부, 통계청, 서울교통공사, 문체부다.</sub>
</p>

| 수요 | 발표 자료의 근거 | 시스템에 반영한 것 |
|---|---|---|
| 교통약자와 고령화 | 교통약자 1,613만 명(31.5%), 65세 이상 20.3% | 시각장애인 음성 안내 모드, 걸음 속도 추종 |
| 교통허브 안내 수요 | 서울 지하철 1\~8호선 하루 669만 명. 이 중 0.1%만 길을 물어도 하루 6,692건 | 반복되는 길 안내를 로봇이 맡는다 |
| 외국인 | 외래 관광객 전망 1,870만 명, 2026년 1분기 476만 명 | 한국어, 영어, 일본어, 중국어 안내 |

서울 지하철은 2023년 12월 명동역에 투명 스크린 AI 통역 시스템을 처음 설치했고, 길 안내 민원이 많은 11개 역으로 넓혔다([서울시 자료](https://mediahub.seoul.go.kr/archives/2009762)). 발표에서는 이 사례를 역무원 말고도 안내 수단이 더 필요하다는 근거로 들었다.

<p align="center">
  <img src="docs/assets/presentation/service-concept.png" alt="사용자 호출 및 인식, 목적지 검색 및 안내, 동행 안내 및 상황 대응의 세 단계" width="760"><br>
  <sub>서비스 세 단계 (발표 자료). 호출을 받아 목적지를 확정하고, 로봇이 동행하며, 순찰 중 감지한 이벤트는 관제로 보고한다.</sub>
</p>

## 2. 해결한 문제

| 문제 | 왜 어려운가 | 이 시스템의 답 | 상세 |
|---|---|---|---|
| 층을 넘는 안내 | 로봇 한 대는 엘리베이터나 에스컬레이터를 타지 못한다 | 층마다 로봇을 두고 환승 지점에서 안내를 넘긴다. 두 로봇이 모두 도착한 뒤에 다음 단계로 간다 | [4. 동작 흐름](#4-동작-흐름) |
| 화면을 볼 수 없는 이용자 | 터치 키오스크는 시각장애인이 쓰기 어렵다 | 호출어로 진입하면 모든 단계를 음성으로 안내하고, 이동 중에는 비프음으로 로봇 위치를 알린다 | [키오스크 UI](src/alfred_interaction/README.md) |
| 사람마다 다른 걸음 속도 | 로봇이 일정한 속도로 가면 느린 사람은 뒤처진다 | 옷에 붙인 ArUco 마커가 화면에서 차지하는 크기로 거리를 가늠해 Nav2 속도 상한을 조절한다 | [5. 핵심 기술](#5-핵심-기술) |
| 브라우저와 ROS의 연결 | 브라우저는 ROS 노드가 될 수 없다 | rosbridge WebSocket 하나로 JSON 문자열 토픽을 주고받는다 | [UI 연동 계약](src/alfred_interaction/로봇상태_UI연동_계약.md) |
| 순찰 중 돌발 상황 | 감지한 물체가 지도의 어디에 있는지 알아야 출동하고 기록할 수 있다 | YOLO 검출 상자 중심의 깊이 값을 TF2로 지도 좌표로 바꿔 이벤트로 발행한다 | [비전 구조](src/alfred_vision/ARCHITECTURE.md) |
| LAN 밖에서 보는 관제 | DDS 토픽은 로봇과 같은 망에서만 보인다 | 수집 노드가 SQLite와 Supabase에 함께 적재하고, 외부에서는 Vercel 대시보드로 본다 | [관제 서버](src/alfred_monitor_server/README.md) |

## 3. 시스템 구성

<p align="center">
  <img src="docs/assets/presentation/system-architecture.png" alt="키오스크 노트북 두 대, 층별 터틀봇 두 대, 메인 PC, 클라우드 DB, 연산용 노트북의 연결" width="760"><br>
  <sub>시스템 구성 (발표 자료). 키오스크 노트북이 층별 TurtleBot4와 짝을 이루고, 메인 PC가 시나리오 관리, 관제 서버, ROS 2 통신, 관리자 UI, SQLite를 맡는다. 2층 로봇의 Nav2와 위치 추정은 연산용 노트북에서 따로 돌린다.</sub>
</p>

```
┌──────────────────────────────────────────┬───────────────────────────┐
│              관리자 PC                    │  키오스크 노트북 (층별)     │
│  (ROS2 허브 + 모니터링 대시보드)            │     (터치/음성 UI)         │
│                                          │                           │
│  alfred_bridge      rosbridge_server     │   alfred_interaction      │
│  alfred_driving     alfred_monitor_server│   (Node.js / React)       │
│  alfred_vision                           │                           │
└──────────────────────────────────────────┴───────────────────────────┘
        │  ROS2 DDS (토픽/액션)                  │
        │◄──────────────────────────────────────│ WebSocket (rosbridge :9090)
        │──────────────────────────────────────►│ WebSocket (state_ws   :9091)
```

| 로봇 | 역할 | 층 |
|---|---|---|
| `robot2` | 1층 순찰과 에스코트 | 1F |
| `robot4` | 2층 목적지 안내 | 2F |

| 포트 | 용도 |
|---|---|
| 9090 | rosbridge. 키오스크 UI와 ROS 토픽 사이의 WebSocket 게이트웨이 |
| 9091 | `state_ws_bridge_node`. 상태 변화를 웹 클라이언트에 알린다 |
| 5000 | 관제 서버(Flask)와 로컬 대시보드 |
| 8787 | 키오스크 백엔드 프록시. STT와 LLM의 API 키를 보관한다 |
| 8081 / 8082 | 로봇 카메라 영상(WebRTC) 시그널링 |
| 5173 | 키오스크 UI 개발 서버 |

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/hardware-components.jpg" alt="키오스크 노트북을 올린 TurtleBot4와 하드웨어 구성 목록"><br><sub>하드웨어 구성 (발표 자료). TurtleBot4 두 대, 로봇별 노트북, OAK-D 카메라와 2D LiDAR, 충전 독.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/software-modules.png" alt="사용자 인터랙션, 자율주행과 에스코트, 관제 서버와 DB, 비전과 이벤트 감지의 네 모듈"><br><sub>소프트웨어 모듈 네 개 (발표 자료). T1부터 T4까지의 트랙 이름은 이 구분을 따른다.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/presentation/tech-stack.png" alt="트랙별 기술 스택 로고" width="620"><br>
  <sub>트랙별 기술 스택 (발표 자료).</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/module-io.png" alt="T1부터 T4까지 각 모듈의 입력, 처리, 출력" width="760"><br>
  <sub>트랙별 입력, 처리, 출력 (발표 자료). T1의 요청이 시나리오 관리로 들어가 T2 주행을 움직이고, T4가 감지한 이벤트는 T3 관제 화면에 올라간다.</sub>
</p>

**키오스크와 로봇의 통신 (T1)**

<p align="center">
  <img src="docs/assets/presentation/t1-comm-structure.png" alt="1층과 2층 UI 노트북이 터틀봇 제어 노트북의 rosbridge 서버에 WebSocket으로 접속하는 구조" width="720"><br>
  <sub>통신 구조 (발표 자료). rosbridge 서버는 제어 노트북에 하나만 띄우고, 두 층의 키오스크가 클라이언트로 접속한다.</sub>
</p>

메시지는 모두 `std_msgs/String`의 `data`에 넣은 JSON 문자열이다. 받는 쪽은 `json.loads(msg.data)`로 푼다.

| 방향 | 토픽 | 내용 |
|---|---|---|
| UI → 로봇 | `/information` | 고객 요청(IF-01). `INTERACTING`(사용 시작), `ESCORT`(목적지 확정), `CANCEL` |
| 로봇 → UI | `/robotN/ui_state` | 로봇 상태(IF-02). `state`와 목적지, 진행률로 화면을 정한다 |
| 로봇 → UI | `/robotN/interacting_pose` | 로봇의 실시간 좌표. 지도에 현재 위치로 표시한다 |
| 로봇 → UI | `/detection` | 비상 감지(화재, 부상자, 거동 수상자). 전체 화면 경보를 띄운다 |

**주행 노드 (T2)**

<p align="center">
  <img src="docs/assets/presentation/t2-node-graph.png" alt="웹 요청이 rosbridge_node, server_request_node, scenario_manager_node를 거쳐 patrol_node와 navigation_node, Nav2로 이어지고 aruco_tracker_node가 speed governor로 이어지는 노드 그래프"><br>
  <sub>주행 노드 그래프 (발표 자료). 요청은 입력, 정규화, 판단과 계획, 실행, 하드웨어 순서로 흐른다. ArUco 속도 제어 줄은 시각장애인 모드에서만 켜진다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/t2-nodes-interfaces.png" alt="주행 노드 여덟 개의 역할과 입출력 토픽"><br>
  <sub>주행 노드별 입출력 (발표 자료).</sub>
</p>

**관제 서버 (T3)**

<p align="center">
  <img src="docs/assets/presentation/t3-overview.jpg" alt="관리자 UI, 수집 서버, 데이터 저장소의 세 부분" width="760"><br>
  <sub>관제 쪽 세 부분 (발표 자료). 관제 서버는 읽기 전용이다. 로봇을 제어하지 않고, 이벤트의 조치 완료만 기록한다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/t3-monitor-architecture.png" alt="로봇 유닛의 토픽이 ros_ingest와 store를 거쳐 SQLite와 Supabase로 가고, 영상은 WebRTC로 따로 가는 구조"><br>
  <sub>관제 구조 (발표 자료). 로컬 경로는 Flask(5000)가 SQLite를 읽어 관제 브라우저에 주고, 클라우드 경로는 Supabase를 거쳐 Vercel 대시보드로 간다. 영상은 WebRTC로 서버를 거치지 않는다.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-ros-nodes.png" alt="로봇이 발행한 토픽을 ros_ingest가 받아 registry, event, usage 서비스로 나누고 store가 저장하는 흐름"><br><sub>수집 흐름 (발표 자료). <code>ros_ingest</code> 한 노드가 토픽을 받아 상태, 이벤트, 이용 통계로 나눈다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-data-flow.png" alt="다섯 테이블에서 로컬 API와 클라우드 RPC를 거쳐 두 대시보드로 가는 데이터 흐름"><br><sub>DB에서 화면까지 (발표 자료). 로컬은 SQL 집계, 클라우드는 Postgres RPC와 Realtime 푸시를 쓴다.</sub></td>
  </tr>
</table>

| 테이블 | 용도 |
|---|---|
| `latest_robot_status` | 로봇별 최신 상태. 로봇마다 한 행 |
| `robot_status_log` | 상태가 바뀔 때마다 쌓이는 이력 |
| `events` | 이상 상황 이벤트. `SUPABASE_URL`이 있으면 로컬과 Vercel 화면이 같은 행을 본다 |
| `ui_usage_log` | 키오스크 이용 기록 |
| `monitor_counters` | 누적 집계 |

**지도와 위치 (T2)**

<p align="center">
  <img src="docs/assets/presentation/t2-maps.png" alt="2층 구조의 시연장 도면과 층별 SLAM 지도" width="820"><br>
  <sub>시연장 도면과 층별 SLAM 지도 (발표 자료). 지도 원본은 <a href="docs/maps/">docs/maps/</a>에 있다.</sub>
</p>

목적지와 경유지는 [`locations.py`](src/alfred_driving/alfred_driving/locations.py)에 이름과 좌표로 들어 있다. 1층은 `entrance`, `WC`, `info`, `entrance2`, `lift`, `esc`, `station`과 순찰 지점 네 곳, 2층은 `lift2`, `esc2`, `trans`, `gate`, `gate_b`, 승강장 세 곳, `station2`다.

## 4. 동작 흐름

<p align="center">
  <img src="docs/assets/presentation/scenario-flow.png" alt="패트롤 중, 목적지 선택, 요청 전달, 요청 정리, 시나리오 시작, 로봇 A 안내, 핸드오버 지점 도착, 로봇 B 호출, 최종 목적지 안내, 안내 완료, 패트롤 복귀의 열한 단계" width="820"><br>
  <sub>층간 에스코트 한 건의 흐름 (발표 자료).</sub>
</p>

| 요청 | 동작 |
|---|---|
| 1층 → 1층 | `robot2`가 혼자 안내하고 돌아온다 |
| 2층 → 2층 | `robot4`가 혼자 안내하고 돌아온다 |
| 1층 → 2층 | `robot2`가 환승 지점까지 안내하고, `robot4`가 이어받아 목적지까지 간다 |

환승 지점은 이용자에 따라 달라진다. [`scenario_planner.py`](src/alfred_driving/alfred_driving/scenario_planner.py)는 시각장애인 요청이면 엘리베이터(`lift` → `lift2`)와 `gate_b`를, 그 밖에는 에스컬레이터(`esc` → `esc2`)와 `gate`를 고른다.

<p align="center">
  <img src="docs/assets/handover-relay.gif" alt="1층 로봇과 2층 로봇이 각자 환승 지점으로 움직이는 시연 장면" width="560"><br>
  <sub>릴레이 장면. 두 로봇이 각 층의 환승 지점으로 동시에 움직인다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/t2-handover-steps.jpg" alt="핸드오버 다섯 단계와 시연장 사진" width="820"><br>
  <sub>핸드오버 다섯 단계 (발표 자료).</sub>
</p>

| 단계 | 내용 |
|---|---|
| 동시 출동 | `robot2`가 이용자를 1층 환승 지점으로 안내하는 동안 `robot4`가 2층 대응 지점으로 먼저 간다 |
| 도착 동기화 | 두 로봇이 모두 도착할 때까지 기다린다. 한쪽만 도착한 상태로 넘어가면 이용자가 혼자 남기 때문이다 |
| 인계 대기 | 이용자가 층을 옮기는 동안 양쪽 로봇이 기다린다. 코드의 대기 시간은 3초다 |
| 책임 인계 | `robot4`가 안내를 이어받아 게이트를 지나 목적지로 간다. 시각장애인 모드에서는 ArUco 속도 제어를 켠다 |
| 복귀 | `robot2`는 스테이션으로 돌아가 1층 순찰을 다시 시작한다 |

<p align="center">
  <img src="docs/assets/presentation/t1-relay-screens.jpg" alt="릴레이 네 단계에서 1층과 2층 키오스크가 띄우는 화면" width="760"><br>
  <sub>릴레이 중 두 층의 키오스크 화면 (발표 자료). 로봇이 보낸 상태에 따라 각 층의 화면이 따로 바뀐다.</sub>
</p>

**로봇 상태 전이**

```
                    고객이 로봇을 호출 (화면 터치 / "헬로 알프레드")
                                      │
              ┌───────────────────────▼────────────────────────┐
              │                    PATROL                       │
              │                   (순찰 중)                     │◄──────────────┐
              └───────────────────────┬────────────────────────┘               │
                                      │ stop_request                            │
                                      ▼                                         │
              ┌────────────────────────────────────────────────┐               │
              │                 INTERACTING                     │               │
              │         (고객 응대 · 목적지 음성/터치 입력 중)    │               │
              └───────────────────────┬────────────────────────┘               │
                                      │ ESCORT 요청 수신                        │
                                      ▼                                         │
              ┌────────────────────────────────────────────────┐               │
              │                  ESCORTING                      │               │
              │                (에스코트 이동 중)                │               │
              └───────────────────────┬────────────────────────┘               │
                                      │ 목적지 도착                             │
                                      ▼                                         │
              ┌────────────────────────────────────────────────┐               │
              │                  RETURNING                      │               │
              │             (정거장 / HOME으로 복귀 중)           │               │
              └───────────────────────┬────────────────────────┘               │
                                      │ resume_patrol_request                   │
                                      └─────────────────────────────────────────┘
```

릴레이 에스코트(1층 → 2층)에서 두 로봇의 상태는 이렇게 맞물린다.

```
  robot2 (1층)                                    robot4 (2층)
  ──────────────────────────────────────────────────────────────────
  PATROL
    │
    │ 고객 요청 수신 (목적지: 2층)
    ▼
  ESCORT_1F ──────────────────────────────────── (환승 지점에서 대기)
  (환승 지점으로 이동)
    │
    │ 환승 지점 도착
    ▼
  WAITING_1F ── handoff 신호 ───────────────► ESCORT_2F
    │                                            (목적지로 이동)
    │ 인계 완료                                      │
    ▼                                              │ 목적지 도착
  ESCORT_1F_FINISHED                           ESCORT_COMPLETED
    │                                              │
    │ station 복귀                                station2 복귀
    ▼
  PATROL 재개
```

| 상태 | 설명 |
|---|---|
| `PATROL` | 순찰 지점을 차례로 도는 중 |
| `INTERACTING` | 고객 응대 중. 순찰을 멈추고 목적지를 기다린다 |
| `ESCORT_1F` | `robot2`가 1층 목적지나 환승 지점으로 이동 중 |
| `WAITING_1F` | `robot2`가 환승 지점에 도착해 `robot4`를 기다리는 중 |
| `ESCORT_1F_FINISHED` | `robot2`에서 `robot4`로 인계 완료 |
| `ESCORT_2F` | `robot4`가 2층 목적지로 이동 중 |
| `ESCORT_COMPLETED` | 최종 목적지 도착 |
| `RETURNING` | 스테이션으로 복귀 중 |
| `DOCKING` / `UNDOCKING` | 도킹, 언도킹 액션 실행 중 |
| `FIRE` / `INJURED` / `SUSPICIOUS` | 화재, 부상자, 위험물 감지에 대응 중 |

**시각장애인 에스코트**

<p align="center">
  <img src="docs/assets/presentation/t2-vi-escort-flowchart.png" alt="일반 주행 모드와 시각장애인 안내 모드로 갈리는 순서도" width="820"><br>
  <sub>시각장애인 안내의 설계 순서도 (발표 자료). 구현은 속도 값을 직접 정하지 않고 Nav2 속도 상한의 비율을 조절한다. 방식은 <a href="#5-핵심-기술">5. 핵심 기술</a>에 있다.</sub>
</p>

**순찰 중 이벤트 대응**

<p align="center">
  <img src="docs/assets/presentation/event-flow.png" alt="패트롤 중 이벤트를 감지해 긴급 상황과 분실물로 나누어 처리하는 흐름" width="560"><br>
  <sub>이벤트 대응 흐름 (발표 자료).</sub>
</p>

| 감지 클래스 | 이벤트 | 로봇 행동 |
|---|---|---|
| `fire` | `FIRE` | 순찰을 멈추고 `emergency_exit` 파라미터로 정한 비상구로 이동한 뒤 조치 완료를 기다린다 |
| `patient` | `INJURED_PERSON` | 부상자 위치로 접근한 뒤 관리자의 조치 완료 신호를 기다린다 |
| `pistol2`, `knife` | `SUSPICIOUS_PERSON` | 관제 대시보드에 알리고 기록한다 |
| `wallet`, `bag`, `phone` | `LOST_ITEM` | 감지 위치를 기록한다 |

```
  PATROL / ESCORTING
       │
       │ YOLO 감지: 화재 / 부상자 / 위험물
       ▼
  ┌──────────────────────────────────────────────────────────────────┐
  │              EMERGENCY  (FIRE / INJURED / SUSPICIOUS)            │
  │                                                                  │
  │  FIRE        → 비상구(emergency_exit)로 이동 후 대기               │
  │  INJURED     → 부상자에 접근 → 관리자 조치완료 신호 대기            │
  │  SUSPICIOUS  → 관리자 대시보드 알림 로깅                           │
  └──────────────────────────────┬───────────────────────────────────┘
                                 │ emergency_resolve 수신 (관리자 확인)
                                 ▼
                            PATROL 재개
```

<p align="center">
  <img src="docs/assets/presentation/t4-response-scenarios.png" alt="화재, 부상자, 거동 수상자, 분실물 네 가지 이벤트의 대응 단계" width="760"><br>
  <sub>이벤트별 대응 단계 (발표 자료). 이동이 필요한 화재와 부상자는 정지, 이동, 대기, 순찰 재개 순서로 가고, 위험물과 분실물은 기록과 알림으로 끝난다.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/fire-response.gif" alt="순찰하던 로봇이 화재 모형을 감지하고 멈춘 뒤 비상구 쪽으로 이동하는 장면"><br><sub>화재 대응. 감지 뒤 순찰을 멈추고 비상구로 간다. 2.5배속.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/lost-item-detect.gif" alt="바닥의 지갑을 로봇이 지나가며 감지하는 장면"><br><sub>분실물 감지. 바닥의 지갑을 보고 위치를 기록한 뒤 순찰을 이어 간다.</sub></td>
  </tr>
</table>

## 5. 핵심 기술

### T1 Interaction: 키오스크 UI

<p align="center">
  <img src="docs/assets/presentation/t1-state-screens.jpg" alt="로봇 상태와 UI 화면의 대응 표, 순찰과 안내와 도착과 비상 화면 예시" width="820"><br>
  <sub>로봇 상태와 화면의 대응 (발표 자료). 화면은 로봇이 보낸 <code>state</code>로만 바뀐다.</sub>
</p>

| 로봇이 보낸 `state` | 화면 |
|---|---|
| `PATROL` | 순찰 화면(집사 얼굴) |
| `ESCORT_1F` / `ESCORT_2F` | "○○로 안내 중"과 진행 막대 |
| `WAITING` / `GO_HANDOVER` | "잠시만 기다려 주세요" / "곧 모시러 갈게요" |
| `ESCORT_..._FINISHED` | "N층으로 이동해 주세요" |
| `ESCORT_COMPLETED` | "도착했어요!" 뒤 순찰 화면으로 복귀 |
| `DOCKING` / `UNDOCKING` | 충전 화면과 배터리 잔량 |
| `FIRE` / `INJURED` / `SUSPICIOUS` | 비상 경보 화면 |

<p align="center">
  <img src="docs/assets/presentation/t1-voice-pipeline.jpg" alt="노이즈 게이트, 실시간 STT, 끝말 자동 감지, LLM 의도 이해, 시설 확인과 응답의 다섯 단계와 화면 예시" width="820"><br>
  <sub>음성 안내 파이프라인 (발표 자료).</sub>
</p>

| 단계 | 구현 |
|---|---|
| 노이즈 게이트 | 임계값보다 작은 마이크 입력을 STT로 보내기 전에 막는다 |
| 실시간 STT | Soniox `stt-rt-v4`. 브라우저는 프록시가 발급한 임시 키로 접속한다 |
| 끝말 감지 | 새 단어가 1.5초 동안 없으면 발화가 끝난 것으로 본다. 듣는 시간은 최대 12초다 |
| 의도 이해 | Claude Haiku 4.5가 시설 안내 요청인지 일반 대화인지 가르고, 목적지를 시설 ID로 맞춘다 |
| 응답 | 시설이 확인되면 안내를 시작하고, 아니면 짧게 답한다 |

API 키는 [`server/proxy.mjs`](src/alfred_interaction/server/proxy.mjs)만 가진다. 브라우저는 프록시를 거쳐 STT와 LLM을 부른다.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t1-wake-word-vi-mode.jpg" alt="호출어와 시각장애인 모드 설명, 호출어를 인식한 브라우저 콘솔"><br><sub>호출어와 시각장애인 모드 (발표 자료). 호출어는 브라우저 내장 음성 인식으로 듣는다. 대기 중에 유료 STT를 켜 두지 않기 위해서다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t1-multilingual.jpg" alt="한국어, 영어, 일본어, 중국어 화면 예시와 언어별 처리 방식"><br><sub>다국어 (발표 자료). 화면 문구, 음성 인식, LLM 답변이 같은 언어로 맞춰진다. 고른 언어와 다른 언어로 말해도 인식한다.</sub></td>
  </tr>
</table>

시각장애인 모드는 "헬로 알프레드"로 들어간다. 이 모드에서는 인사부터 도착까지 모든 단계를 음성으로 읽어 주고, 이동 중에는 1초 간격 비프음으로 로봇 위치를 알린다. 일반 터치 모드는 소리를 내지 않는다. 로봇 요청(IF-01)에는 고객 프로필 `VISUALLY_IMPAIRED`가 함께 실려 주행 쪽이 엘리베이터 경로와 속도 추종을 고른다. TTS는 브라우저 내장 합성(`speechSynthesis`)이라 키가 필요 없다.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t1-llm-intent.png" alt="화장실이 어디예요라는 발화가 LLM을 거쳐 의도, 목적지, 언어, 답변으로 바뀌는 예"><br><sub>LLM이 하는 일 (발표 자료). 의도 분류, 목적지 매칭, 언어 감지, 응답 생성.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t1-layered-architecture.png" alt="alfred_interaction의 폴더 구조와 화면, 코어, 외부 경계, 데이터와 설정 레이어"><br><sub>코드 구조 (발표 자료). 의존은 화면 → 코어와 서비스 → 설정 한 방향이다.</sub></td>
  </tr>
</table>

rosbridge 연결이 끊기면 클라이언트가 간격을 늘려 가며 다시 접속하고, 끊긴 동안의 송신은 큐에 두었다가 보내며, 재접속 뒤 구독을 다시 건다([`RosBridgeClient.ts`](src/alfred_interaction/src/services/ros/RosBridgeClient.ts)). API 키 없이 시연할 때는 `VITE_USE_MOCKS=true`로 목 STT와 LLM을 쓴다.

### T2 Driving & Escort: 주행과 속도 추종

| 기능 | 내용 |
|---|---|
| 경로 계획 | 목적지 이름을 좌표로 바꿔 Nav2 `NavigateToPose`를 부른다. 위치 추정은 AMCL이고 시작할 때 초기 자세를 준다 |
| 순찰 | `robot2`가 고정 지점 네 곳을 돈다. 요청이 오면 현재 목표를 취소하고 멈춘다 |
| 동행 제어 | 웹캠으로 이용자 옷의 ArUco 마커를 보고 Nav2 속도 상한을 조절한다 |
| 장애물 회피 | LiDAR 스캔으로 costmap을 갱신하고 Nav2 컨트롤러가 피한다 |

<p align="center">
  <img src="docs/assets/presentation/t2-aruco-escort.jpg" alt="ArUco 마커를 단 이용자를 로봇이 앞에서 안내하는 개념도와 세 단계" width="820"><br>
  <sub>ArUco 속도 추종 (발표 자료). 마커를 찾고, 거리에 따라 속도를 조절하고, 마커를 놓치면 가장 느린 속도로 기다린다.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t2-aruco-pipeline.jpg" alt="마커 검출, 2D 코너 좌표, solvePnP, 결과 출력의 네 단계"><br><sub>검출에서 거리까지 (발표 자료). 코너 네 점과 마커 크기로 <code>solvePnP</code>가 카메라와 마커 사이의 벡터를 구한다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t2-solvepnp-io.png" alt="solvePnP의 입력과 출력"><br><sub><code>cv2.solvePnP</code>의 입력과 출력 (발표 자료). 깊이 카메라 없이 마커 크기만으로 거리를 계산한다.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/presentation/t2-solvepnp-steps.png" alt="정규화, 호모그래피, R과 t 분해, SVD 직교화, LM 최적화의 다섯 단계" width="760"><br>
  <sub><code>SOLVEPNP_IPPE_SQUARE</code>의 계산 단계 (발표 자료). 정사각형 마커에 맞춘 방식이라 해 두 개 가운데 나은 쪽을 고른다.</sub>
</p>

속도는 마커가 화면에서 차지하는 면적비로 정한다. 같은 마커는 가까우면 크게, 멀면 작게 찍힌다.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t2-bbox-area-speed.png" alt="가까울 때와 멀 때 마커 상자의 크기와 면적비에 따른 속도"><br><sub>면적비와 속도 (발표 자료). 면적비는 (상자 너비 × 높이) / (영상 너비 × 높이)다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t2-speed-mapping.png" alt="거리에 따른 speed_limit 비율 그래프와 구간별 설명"><br><sub>solvePnP 거리를 쓸 때의 속도 매핑 (발표 자료). 0.4 m 안쪽은 100%, 1.5 m까지 선형으로 줄인다.</sub></td>
  </tr>
</table>

[`marker_speed_governor.py`](src/alfred_driving/alfred_driving/marker_speed_governor.py)의 기본값은 이렇다.

| 파라미터 | 값 | 뜻 |
|---|---|---|
| `use_bbox_area` | `True` | 면적비로 속도를 정한다. 끄면 solvePnP 거리를 쓴다 |
| `close_fast_area_ratio` | 0.070 | 면적비가 이 값 이상이면 속도 상한 100% |
| `far_stop_area_ratio` | 0.005 | 면적비가 이 값 이하이면 가장 느린 속도 |
| `slow_pct` | 35 | 두 값 사이에서는 35%부터 100%까지 선형으로 올린다 |
| `lost_pct` | 1 | 마커를 놓쳤을 때의 속도 상한(%) |
| `lost_timeout` | 0.8초 | 이 시간 동안 마커가 안 보이면 놓친 것으로 본다 |
| `near_dist` / `far_dist` | 0.4 m / 1.5 m | 거리 모드의 선형 구간 |
| `min_pct` / `max_pct` | 10 / 100 | 거리 모드의 속도 범위(%) |

속도 조절은 `/blind_mode`가 켜졌을 때만 동작한다. 마커 크기 기본값은 0.165 m, 사전은 `DICT_4X4_1000`, 카메라 해상도는 640×480이다.

### T3 Server/UI/DB: 관제

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-dashboard-overview.jpg" alt="로컬 대시보드 개요 탭. 상단 지표, 3D 관제 뷰, 로봇별 상태"><br><sub>로컬 대시보드 개요 탭 (발표 자료). 2초마다 갱신하고, 탭은 개요, 통계, 로봇, 이벤트, 3D, 영상, 시스템, 검색이다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-dashboard-search.jpg" alt="로컬 대시보드 검색 탭. 열 머리글 필터와 정렬"><br><sub>검색 탭 (발표 자료). 열 머리글에서 값을 골라 거르고 정렬한다.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-vercel-board.jpg" alt="Vercel 상황판. 어두운 관제실 테마와 큰 3D 지도"><br><sub>Vercel 상황판 (발표 자료). 보안팀이 밖에서 보는 읽기 전용 화면이다. 브라우저가 Supabase에 직접 접속하고 로그인(RLS)이 필요하다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-vercel-mobile.jpg" alt="모바일 화면. 하단 탭 바와 카드형 이벤트 목록"><br><sub>모바일 화면 (발표 자료). 표를 카드 목록으로 바꾸고 탭 바를 아래에 고정했다.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/presentation/t3-viz3d-floors.jpg" alt="1층, 2층, 통합 3D 관제 뷰" width="820"><br>
  <sub>3D 관제 뷰 (발표 자료). Three.js로 그린 지도에서 층을 바꿔 보고, 통합 뷰는 2층을 위로 띄워 두 층을 함께 보여 준다. 로봇 마커는 실제 좌표를 따라 움직인다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/t3-viz3d-build-pipeline.png" alt="floor_data JSON에서 makeItem, 종류별 빌더, 층 그룹, Scene 조립, 렌더로 이어지는 흐름" width="720"><br>
  <sub>3D 뷰를 만드는 순서 (발표 자료). 배치는 <code>floor_data</code>(JSON)에 두고, 항목마다 종류에 맞는 빌더가 물체를 만든다.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/monitor-lost-item-alarm.gif" alt="관제 화면에 분실물 경보가 뜨고 3D 지도에 위치가 표시되는 화면 녹화"><br><sub>분실물(휴대폰) 이벤트가 들어온 관제 화면. 상단에 경보가 뜨고 3D 지도에 위치가 찍힌다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/patrol-dashboard.gif" alt="순찰하는 로봇과 같은 시점의 관제 화면"><br><sub>순찰 중인 로봇과 같은 시점의 관제 화면.</sub></td>
  </tr>
</table>

### T4 CV: 이벤트 감지와 위치

<p align="center">
  <img src="docs/assets/presentation/t4-detect-localize-respond.png" alt="Detect, Localize, Respond의 세 단계와 관련 토픽" width="760"><br>
  <sub>감지, 위치, 대응 (발표 자료). 일곱 클래스를 검출하고, 깊이와 TF2로 지도 좌표를 구하고, 네 가지 핸들러가 로봇 명령으로 바꾼다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/t4-detector-node.png" alt="DetectorNode의 입력 명세와 CONF_MAP, 2-frame Confirm, Event Dedup, 좌표 변환" width="820"><br>
  <sub><code>detector_node</code>의 입력과 네 가지 원칙 (발표 자료).</sub>
</p>

| 원칙 | 코드의 값 ([`vision_resource.py`](src/alfred_vision/alfred_vision/vision_resource.py), [`detector_node.py`](src/alfred_vision/alfred_vision/detector_node.py)) |
|---|---|
| 입력 동기화 | RGB와 깊이를 압축 영상으로 받아 0.1초 안의 프레임끼리 짝짓는다 |
| 추론 주기 | 1초에 한 번. 그 사이 프레임은 건너뛴다 |
| 클래스별 임계값 | `fire` 0.8 · `patient` 0.8 · `bag` 0.8 · `pistol2` 0.7 · `knife` 0.7 · `wallet` 0.7 · `phone` 0.7 (기본 0.7) |
| 2프레임 확인 | 연속 두 프레임에서 검출돼야 이벤트를 발행한다 |
| 중복 억제 | 같은 종류가 1 m 이내에서 600초 안에 다시 나오면 발행하지 않는다. 관리자가 조치 완료를 누르면 기록을 지운다 |
| 좌표 변환 | 검출 상자 중심의 깊이 값을 3D 점으로 바꾸고 TF2로 지도 좌표를 구한다 |
| 독 근처 | 독에서 1 m 안에서는 추론하지 않는다 |

<p align="center">
  <img src="docs/assets/presentation/t4-output-handlers.png" alt="/detection/info JSON의 필드, 카메라별 라우팅, 핸들러 표" width="820"><br>
  <sub>출력과 핸들러 (발표 자료). <code>/detection/info</code>는 이벤트 종류, 클래스, 로봇 ID, 신뢰도, 위치, 스냅샷 이름, 시각을 담은 JSON이다.</sub>
</p>

<p align="center">
  <img src="docs/assets/presentation/t4-detection-samples.jpg" alt="화재, 위험물, 부상자, 분실물 검출 예시 화면" width="720"><br>
  <sub>검출 예시 (발표 자료). 화재 모형, 칼, 쓰러진 사람, 지갑. 얼굴은 흐리게 처리했다.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t4-cctv-depth-position.png" alt="CCTV 역할의 Astra 카메라에서 바닥 평면과 닮은 삼각형으로 물체 위치를 구하는 방법"><br><sub>CCTV 시점의 위치 계산 (발표 자료). 화면 구간마다 바닥까지의 거리를 미리 구해 두고, 검출 상자 아래쪽이 바닥과 만나는 점으로 좌표를 얻는다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t4-suspicious-position-result.jpg" alt="CCTV 깊이 화면과 관제 화면"><br><sub>위험물 위치 결과 (발표 자료). 왼쪽은 CCTV 깊이 화면, 오른쪽은 같은 이벤트가 올라온 관제 화면이다.</sub></td>
  </tr>
</table>

## 6. 주요 설계 결정

| 결정 | 버린 대안 | 얻은 것 | 치른 대가 |
|---|---|---|---|
| 브라우저와 ROS는 rosbridge 하나로 잇고 메시지는 JSON 문자열로 | 커스텀 `.msg`, 별도 API 서버 | 형식이 바뀌어도 다시 빌드하지 않는다 | 형식 오류를 실행 중에야 안다 |
| 관제 서버는 관측만 한다 | 초기 설계의 MQTT 기반 FMS가 임무를 배정 | 서버가 멈춰도 주행은 계속된다 | 로봇 재할당 같은 중앙 제어가 없다 |
| 속도는 Nav2 `speed_limit`으로 조절 | `cmd_vel`을 직접 고쳐 쓰기 | Nav2의 경로 추종과 회피를 그대로 쓴다 | 0.0이 "제한 없음"이라 정지를 표현하지 못한다 |
| 속도 기준은 마커 면적비 | solvePnP 거리만 사용 | 카메라 보정과 마커 실측 없이 동작하고 코너 노이즈에 덜 흔들린다 | 절대 거리를 모른다 |
| 카메라는 640×480, YUYV | 320×240, MJPG | 3 m에서도 마커를 놓치지 않는다 | 처리할 화소가 네 배다 |
| `robot2`는 navigator 하나로 순찰과 에스코트 | 순찰용과 에스코트용을 따로 | 두 navigator의 목표가 부딪히지 않는다 | 전환할 때 취소가 끝나기를 기다린다 |
| 검출 모델은 YOLOv8n-aug | YOLO11n, YOLO26n, 더 긴 학습 | 신뢰도 임계값을 바꿔도 F1이 유지되는 구간이 가장 넓다 | mAP50은 모델 사이에 차이가 거의 없다 |
| 영상은 WebRTC로 직접 | 관제 서버 경유 | 서버가 영상 부하를 지지 않는다 | 브라우저가 로봇 IP에 직접 닿아야 한다 |
| 호출어는 브라우저 내장 음성 인식으로 | 유료 STT를 계속 켜 두기 | 대기 중 STT 비용이 없다 | 브라우저의 음성 인식 지원에 기댄다 |

초기 설계 문서([인터페이스 정의서](docs/인터페이스_정의서_v2_1.md), [FMS 서버 구현 가이드](docs/FMS_서버_구현가이드.md))는 MQTT 브로커와 임무 배정 서버(FMS)를 전제로 쓰였다. 최종 구현은 rosbridge와 `scenario_manager_node`, 관측 전용 관제 서버로 바뀌었고, 이 문서들은 인터페이스 의미(IF-01\~05)의 기준으로 남아 있다.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t2-camera-format-resolution.png" alt="YUYV와 MJPG 비교, 해상도별 마커 인식률 표와 막대 그래프"><br><sub>카메라 설정 (발표 자료). 320×240은 3 m에서 인식률이 83%로 떨어졌다. YUYV와 MJPG는 실험하지 않고 압축 방식의 특성으로 골랐다고 발표 자료에 적혀 있다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t2-fov-sweep.png" alt="수평 시야각에 따른 거리 오차 그래프"><br><sub>시야각 실험 (발표 자료). 2 m에서 거리 오차가 가장 작은 값은 67°(1.28 cm)였다. 코드의 <code>horizontal_fov_deg</code> 기본값은 35.0이라 실행할 때 파라미터로 넘겨야 한다.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t4-model-comparison.png" alt="일곱 모델의 mAP 표와 F1 고원 폭 막대 그래프"><br><sub>모델 비교 (발표 자료). mAP50은 0.988에서 0.991 사이로 비슷했고, F1이 최고값에서 0.01 안에 머무는 신뢰도 구간은 YOLOv8n-aug가 0.870으로 가장 넓었다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t4-confidence-threshold.png" alt="YOLOv8n-aug의 F1 곡선과 클래스별 권장 임계값 표"><br><sub>임계값 제안 (발표 자료). 그림의 값은 F1 곡선에서 뽑은 권장값이고, 코드에 들어간 값은 <a href="#t4-cv-이벤트-감지와-위치">위 표</a>와 같이 더 높다.</sub></td>
  </tr>
</table>

## 7. 문제 해결 사례

| 증상 | 근본 원인 | 조치 |
|---|---|---|
| 순찰에서 에스코트로 넘어갈 때 `robot2`가 Nav2와 연결이 끊김 | 순찰 목표의 취소가 끝나기 전에 새 목표를 보냄 | `cancel_and_wait()`로 취소 완료를 확인하고 `patrol_stopped`를 발행한 뒤에만 에스코트 목표를 받는다 |
| 속도 상한을 0으로 내려도 로봇이 서지 않음 | Nav2 `SpeedLimit`에서 0.0은 "제한 없음"이다 | 가장 낮은 값을 1%로 두고, 마커를 놓치면 이 값으로 내린다 |
| 3 m 거리에서 마커를 자주 놓침 | 320×240에서는 마커가 너무 작게 찍힌다 | 해상도를 640×480으로 올렸다 |
| 같은 화재가 새 이벤트로 계속 올라옴 | 프레임마다 검출 결과를 그대로 발행 | 연속 2프레임 확인과 600초, 1 m 기준의 중복 억제를 넣었다 |
| 키오스크가 연결이 끊긴 뒤 멈춤 | rosbridge 연결이 끊기면 구독도 사라진다 | 자동 재접속, 오프라인 송신 큐, 재구독을 클라이언트에 넣었다 |
| 장애물이 엉뚱한 자리에 생김 (챌린지) | YOLO와 깊이를 잰 시점과 TF를 조회한 시점이 달라, 이동한 뒤의 로봇 자세로 좌표를 바꿨다 | 깊이를 잰 시점의 TF로 변환한다 |
| 우회 경로와 원래 경로를 오가며 반복 (챌린지) | 시야에서 벗어난 장애물이 costmap에서 바로 지워져 원래 경로로 돌아간다 | 관측되는 동안은 그 자리에 두고, 안 보이면 5초 뒤에 지운다 |

**챌린지: YOLO와 깊이로 만든 장애물 (발표 자료)**

LiDAR 높이보다 낮은 물체는 스캔에 잡히지 않는다. 챌린지에서는 카메라로 찾은 물체를 점 구름으로 만들어 Nav2 costmap에 넣었다. 이 기능은 단위 시험까지 했고 전체 시나리오에는 합치지 못했으며, 코드는 이 리포지토리에 없다.

<p align="center">
  <img src="docs/assets/presentation/obstacle-pipeline.jpg" alt="카메라 입력, YOLO 탐지와 깊이 거리 계산, PointCloud2 변환, costmap 반영, 경로 재계획의 다섯 단계" width="760"><br>
  <sub>처리 순서 (발표 자료). 물체를 찾아 거리를 재고, 원형 점 구름으로 바꿔 costmap에 넣으면 Nav2가 경로를 다시 짠다.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/obstacle-depth-position.jpg" alt="YOLO 상자와 깊이 영상에서 장애물 거리를 구하는 네 가지 방법"><br><sub>거리 계산 (발표 자료). 상자 안의 가까운 값과 중심 구역 평균을 쓰고, 카메라 높이와 각도로 바닥 거리를 보정한다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/obstacle-pointcloud.jpg" alt="점 구름의 반지름, 밀도, 중복 생성 방지 방법"><br><sub>점 구름 만들기 (발표 자료). 반지름은 0.1 m로 고정하고, 이미 있는 장애물 근처에는 다시 만들지 않는다.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/obstacle-lifecycle.jpg" alt="타임스탬프 불일치 문제, 장애물의 수명, RViz 잔상 문제"><br><sub>장애물 관리 (발표 자료). 관측 시점의 TF를 쓰고, 안 보이는 장애물은 5초 뒤에 지운다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/obstacle-costmap-strategy.jpg" alt="전역 costmap과 지역 costmap의 역할 구분"><br><sub>costmap 설정 (발표 자료). 전역은 팽창 반경을 작게 해 우회 경로를 고르게 하고, 지역은 크게 해 가까이에서 안전하게 피하게 했다.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/obstacle-problem.jpg" alt="장애물이 잘못된 위치에 생긴 RViz 화면과 문제 설명"><br><sub>처음 겪은 문제 (발표 자료). 좌표가 어긋나 장애물이 다른 자리에 생겼고, 장애물이 지워지면 원래 경로로 되돌아갔다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/obstacle-fix.jpg" alt="수정 뒤의 RViz 화면과 시연장"><br><sub>수정 뒤 (발표 자료). 관측이 이어지는 동안 장애물을 유지한다.</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/obstacle-avoid-success.gif" alt="로봇이 바닥의 낮은 장애물을 피해 지나가는 시연 장면"><br><sub>회피 성공 장면. 낮은 장애물을 돌아서 간다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/obstacle-avoid-costmap.gif" alt="같은 주행의 RViz costmap 화면"><br><sub>같은 주행의 RViz 화면. 장애물이 costmap에 생기고 경로가 바뀐다. 1.5배속.</sub></td>
  </tr>
</table>

## 8. 검증 결과

| 항목 | 결과 | 근거 |
|---|---|---|
| 검출 모델 (YOLOv8n-aug) | mAP50 0.988 · mAP50-95 0.950 · Precision 0.999 · Recall 0.991 | 발표 자료의 모델 비교 표 |
| 임계값 안정성 | F1 고원 폭 0.870. 비교한 일곱 모델 가운데 가장 넓다 | 같은 출처 |
| 마커 인식률 (640×480) | 1 m, 2 m, 3 m 모두 100%. 320×240은 3 m에서 83% | 발표 자료의 해상도 실험 |
| 거리 추정 (시야각 67°) | 1 m에서 평균 0.982 m(오차 1.8 cm), 2 m에서 1.938 m(6.2 cm), 3 m에서 2.903 m(10.0 cm) | 발표 자료의 거리 검증 표 |
| 단위 시험 | 트랙마다 대상, 조건, 기대 결과를 정해 확인했다 | 발표 자료의 단위 테스트 표 |
| 실기 시연 | 시나리오 다섯 가지와 챌린지 두 가지 | 시연 영상 |

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t2-distance-accuracy.png" alt="거리별 인식률, 평균 추정, 편향, 평균 절대 오차 표와 그래프"><br><sub>거리 추정 검증 (발표 자료). 추정값은 실제보다 조금 짧게 나오고, 오차율은 1.8%에서 3.3% 사이다.</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/unit-tests.png" alt="T1부터 T4까지 단위 테스트의 대상, 조건, 결과"><br><sub>트랙별 단위 시험 (발표 자료).</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-fire-event-log.jpg" alt="이벤트 탭의 FIRE 이력과 운영 통계 화면"><br><sub>화재 감지가 이벤트 이력과 운영 통계에 반영된 화면 (발표 자료).</sub></td>
    <td width="50%" align="center"><img src="docs/assets/presentation/t3-state-transition-log.jpg" alt="로봇 현재 상태와 상태 전이 로그 화면"><br><sub>에스코트와 순찰 동안 쌓인 상태 전이 로그 (발표 자료).</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/presentation/v-model.png" alt="요구사항부터 수락 검증까지의 V 모델" width="720"><br>
  <sub>개발 단계 (발표 자료). 설계를 내려가며 정한 기준을 단위, 통합, 수락 검증에서 다시 확인했다.</sub>
</p>

**시연 영상에 담은 것**

| 장면 | 내용 |
|---|---|
| 시나리오 1 | 일반인 층 이동 에스코트. 1층 현재 위치에서 2층 승강장까지 |
| 시나리오 2 | 시각장애인 에스코트. 호출어로 진입하고 ArUco 마커로 간격을 유지한다 |
| 시나리오 3 | 순찰 중 화재 발견 |
| 시나리오 4 | 순찰 중 환자 발견 |
| 시나리오 5 | 순찰 중 분실물 발견 |
| 챌린지 1 | 깊이 카메라로 낮은 장애물을 인식하고 피한다 |
| 챌린지 2 | CCTV 역할의 깊이 카메라로 이벤트 위치를 구한다 |

리포지토리에 자동 테스트는 없다. 발표 자료의 통합 시험 수치(평균 응답 속도, 패킷 성공률, 시나리오 성공 횟수, 주행 속도)는 측정 방법이 남아 있지 않아 옮기지 않았다. 설계 문서의 성능 요구사항(주행 10회 가운데 9회 이상 완주, 핸드오버 지연 3초 이내, 음성 응답 2.5초 이내)은 목표값이고 달성 기록은 없다.

## 9. 담당 역할

T1 Interaction 트랙을 맡았다. 커밋 기록(`jinw00ch01`, 3건)에 근거한 본인 작업이다.

| 영역 | 내용 | 커밋 |
|---|---|---|
| 키오스크 UI | 순찰, 홈, 지도, 음성, 안내 중 화면과 상태 기계, 네 언어 문구, STT와 LLM 프록시 | `a36854d` |
| ROS 패키지 편입 | UI를 `src/alfred_interaction`으로 옮겨 작업 공간에 넣었다 | `e431910` |
| 로봇 연동 | rosbridge 클라이언트(재접속, 송신 큐), IF-01 발행, 감지 토픽 구독, 비상 경보 화면 | `95fec49` |

발표 자료의 역할 분담에서 본인 담당은 사용자 UI로, 사용자 인터랙션 개발과 STT, LLM, TTS 연동이다.

## 10. 빠른 시작

> 작업 공간은 `~/alfred_ws`로 가정한다. 키오스크 쪽 단계별 안내는 [RUN.md](src/alfred_interaction/RUN.md), 관제 서버의 백엔드 전환은 [관제 서버 README](src/alfred_monitor_server/README.md)에 있다.

**사전 준비**

| 항목 | 버전 |
|---|---|
| Ubuntu | 22.04 LTS |
| ROS 2 | Humble Hawksbill |
| Python | 3.10 이상 |
| Node.js | 18 이상 (20 권장) |
| CUDA | 11.8 이상 (YOLO를 GPU로 추론할 때) |

**설치**

```bash
# ROS 2 패키지
sudo apt update && sudo apt install -y \
  ros-humble-nav2-bringup \
  ros-humble-nav2-msgs \
  ros-humble-turtlebot4-navigation \
  ros-humble-turtlebot4-msgs \
  ros-humble-rosbridge-server \
  ros-humble-tf2-ros \
  ros-humble-tf2-geometry-msgs \
  ros-humble-cv-bridge \
  ros-humble-image-transport \
  ros-humble-irobot-create-msgs \
  ros-humble-lifecycle-msgs \
  python3-colcon-common-extensions

# Python 패키지
pip install \
  ultralytics \
  opencv-python \
  numpy \
  aiortc \
  aiohttp \
  av \
  Flask==3.0.3 \
  Flask-Cors==4.0.1 \
  PyYAML==6.0.2

# Supabase 연동 시 추가
pip install supabase
```

```bash
# Node.js 20 (nvm 권장)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 20 && nvm use 20

# 키오스크 의존성
cd ~/alfred_ws/src/alfred_interaction
npm install
```

| 영역 | npm 패키지 |
|---|---|
| UI | `react`, `react-dom`, `vite`, `typescript` |
| STT | `@soniox/speech-to-text-web` |
| 프록시 서버 | `express`, `cors`, `dotenv`, `@anthropic-ai/sdk` |

**환경 변수**

```bash
cp ~/alfred_ws/src/alfred_interaction/.env.example \
   ~/alfred_ws/src/alfred_interaction/.env
```

```env
ANTHROPIC_API_KEY=sk-ant-...       # Claude Haiku (LLM 응답)
SONIOX_API_KEY=...                 # Soniox 실시간 STT
VITE_ROSBRIDGE_HOST=192.168.0.42   # 관리자 PC IP (rosbridge가 실행 중인 PC)
VITE_ROSBRIDGE_PORT=9090
VITE_FLOOR=1                       # 1층 노트북: 1  /  2층 노트북: 2
```

API 키 없이 시험할 때는 `VITE_USE_MOCKS=true`만 넣는다.

**YOLO 가중치**

`best.pt`를 `colcon build` 뒤에 아래 경로에 둔다. 감지 클래스는 `fire`, `patient`, `pistol2`, `knife`, `wallet`, `bag`, `phone`이다.

```
alfred_ws/install/alfred_vision/share/alfred_vision/resource/best.pt
```

**빌드**

```bash
cd ~/alfred_ws
colcon build
source install/setup.bash
```

**관리자 PC**

```bash
# ① rosbridge: 키오스크 UI ↔ ROS 토픽 WebSocket 게이트웨이 (포트 9090)
ros2 launch rosbridge_server rosbridge_websocket_launch.xml

# ② 모니터링 서버: 로봇 상태·이벤트 대시보드 REST API (포트 5000)
ros2 run alfred_monitor_server server
# 브라우저: http://localhost:5000

# ③ 에스코트 전체 상태 관찰 → /escort_state, /{robot}/ui_state 발행
ros2 run alfred_bridge escort_state_bridge_node

# ④ AMCL 위치 + 배터리 → /{robot}/robot_state 1Hz 발행
ros2 run alfred_bridge robot_state_publisher_node

# ⑤ 상태 변화 → 연결된 웹 클라이언트에 WebSocket broadcast (포트 9091)
ros2 run alfred_bridge state_ws_bridge_node

# ⑥ 주행
ros2 launch alfred_driving web_scenario.launch.py use_aruco:=true start_bridge:=false

# ⑦ 비전
ros2 run alfred_vision detector_node        # YOLO 이상감지 → /{ns}/detection/info
ros2 run alfred_vision event_handler_node   # 화재/부상자/위험물/분실물 대응
ros2 run alfred_vision video_sender_node    # WebRTC VP8 영상 (포트 8081)
```

주행 런치 파일이 띄우는 노드는 다음과 같다.

| 노드 | 역할 |
|---|---|
| `patrol_node` | `robot2` 순찰 루프와 에스코트 인터럽트 처리 |
| `rosbridge_node` | WebSocket 포트 9090. 키오스크 JSON 요청 수신 |
| `server_request_node` | `/information`을 `/scenario_request` 형식으로 변환 |
| `scenario_manager_node` | `/scenario_request`를 받아 릴레이 에스코트 실행 |
| `aruco_tracker_node` | 웹캠으로 ArUco 마커 추적. 사용자 ID와 거리 추정 |
| `marker_speed_governor` ×2 | 마커 크기를 Nav2 SpeedLimit으로 변환 |

`navigation_node`(`robot4`)는 런치 파일에서 주석 처리되어 있다. `robot4`를 단독 주행으로 쓸 때만 따로 실행한다.

```bash
ros2 run alfred_driving navigation_node --ros-args -p robot_namespace:=robot4
```

`video_sender_node`는 로봇(TurtleBot4)에서 실행한다. 관리자 PC의 브라우저가 로봇과 직접 WebRTC로 연결하므로, 아래 파일의 `signal_url`에 각 로봇의 실제 LAN IP를 넣어야 한다. 포트는 `video_sender_node`의 `signal_port` 기본값 8081과 같아야 한다.

```
src/alfred_monitor_server/alfred_monitor_server/web/video_sources.json
```

```json
{
  "sources": [
    { "robot_id": "robot2", "signal_url": "http://<robot2_IP>:8081/offer" },
    { "robot_id": "robot4", "signal_url": "http://<robot4_IP>:8081/offer" }
  ]
}
```

**키오스크 노트북 (층별)**

키오스크는 관리자 PC가 연 rosbridge(9090)에 접속한다. `.env`의 `VITE_ROSBRIDGE_HOST`가 관리자 PC의 LAN IP여야 `/information` 전송이 된다.

```bash
cd ~/alfred_ws/src/alfred_interaction

# 터미널 A: 백엔드 프록시 (API 키 보관, 포트 8787)
npm run server

# 터미널 B: 1층 UI (robot2)
npm run dev          # → http://localhost:5173

# 터미널 B: 2층 UI (robot4)
npm run dev:2f       # → http://localhost:5173
```

브라우저에서는 `http://localhost:5173`으로 연다. LAN IP 주소로 열면 브라우저가 마이크를 허용하지 않는다.

**실행 순서 요약**

```
[관리자 PC]                                            [키오스크 노트북]
────────────────────────────────────────────────       ──────────────────
① rosbridge (:9090)                                    ⑧ npm run server
② monitor_server (:5000)                               ⑨ npm run dev[:{2f}]
③ escort_state_bridge_node
④ robot_state_publisher_node
⑤ state_ws_bridge_node (:9091)
⑥ ros2 launch alfred_driving
     web_scenario.launch.py
     use_aruco:=true start_bridge:=false
⑦ alfred_vision detector_node
   alfred_vision event_handler_node
   alfred_vision video_sender_node
```

## 11. 리포지토리 구조

```
alfred_ws/
├── src/
│   ├── alfred_interfaces/           # ROS 2 커스텀 메시지 정의 (IF-01~05)
│   │   └── msg/
│   │       ├── Request.msg          # IF-01 고객 요청 (ESCORT / CANCEL)
│   │       ├── RobotState.msg       # IF-02 로봇 상태 보고
│   │       ├── Task.msg             # IF-03 임무 할당
│   │       ├── TaskAck.msg          # IF-04 수락/거절 응답
│   │       ├── Event.msg            # IF-05 이상상황 알림
│   │       └── MissionSignal.msg    # 로봇 간 예외 전파 (ABORT / EMERGENCY)
│   │
│   ├── alfred_bridge/               # 상태 관찰 + WebSocket 브리지
│   │   └── alfred_bridge/
│   │       ├── escort_state_bridge_node.py    # 에스코트 전체 상태 → /escort_state, /{robot}/ui_state
│   │       ├── robot_state_publisher_node.py  # AMCL 위치 + 배터리 → /{robot}/robot_state (1Hz)
│   │       └── state_ws_bridge_node.py        # 상태 변화 → WebSocket broadcast (포트 9091)
│   │
│   ├── alfred_driving/              # 로봇 주행 제어
│   │   ├── alfred_driving/
│   │   │   ├── patrol_node.py              # robot2 순찰 루프 + 에스코트 인터럽트
│   │   │   ├── navigation_node.py          # robot4 단독 목적지 주행
│   │   │   ├── web_request_node.py         # /information JSON → 릴레이 에스코트
│   │   │   ├── rosbridge_node.py           # WebSocket /information 수신 (:9090)
│   │   │   ├── aruco_tracker_node.py       # ArUco 마커 추적 (사용자 ID + 거리)
│   │   │   ├── marker_speed_governor.py    # 마커 크기 → Nav2 SpeedLimit
│   │   │   ├── scenario_manager_node.py    # /scenario_request → 릴레이 에스코트
│   │   │   ├── scenario_planner.py         # 요청 해석, 환승 지점과 경유지 결정
│   │   │   ├── server_request_node.py      # /information → /scenario_request 변환
│   │   │   ├── escort_node.py              # 단일 에스코트 Action 실행
│   │   │   ├── behavior_node.py            # 행동 상태 머신 (인터페이스 계층)
│   │   │   ├── locations.py                # POI 좌표, 순찰 경로, 환승 지점 정의
│   │   │   └── nav_to_pose.py              # Nav2 NavigateToPose Action 헬퍼
│   │   └── launch/
│   │       └── web_scenario.launch.py      # 주행 전체 런치 파일
│   │
│   ├── alfred_vision/               # 비전 감지 + 영상 스트리밍
│   │   └── alfred_vision/
│   │       ├── detector_node.py            # YOLO 이상감지 → /{ns}/detection/info
│   │       ├── event_handler_node.py       # 감지 이벤트 → 핸들러 호출
│   │       ├── video_sender_node.py        # WebRTC VP8 영상 스트리밍 (:8081)
│   │       ├── vision_resource.py          # 모델 경로, 클래스 매핑, 신뢰도 임계값
│   │       └── handlers/
│   │           ├── fire_handler.py         # 화재: 비상구로 이동
│   │           ├── injured_handler.py      # 부상자: 접근 후 조치완료 대기
│   │           ├── suspicious_handler.py   # 위험물: 관리자 알림 로깅
│   │           └── lost_item_handler.py    # 분실물: 감지 로깅
│   │
│   ├── alfred_monitor_server/       # 관리자 모니터링 웹 서버
│   │   ├── alfred_monitor_server/
│   │   │   ├── main.py             # Flask + ROS 2 ingest 엔트리포인트
│   │   │   ├── api.py              # REST API (로봇 상태, 이벤트, POI)
│   │   │   ├── ros_ingest.py       # ROS 2 구독 → 레지스트리 갱신
│   │   │   ├── robot_registry.py   # 로봇 실시간 상태 레지스트리
│   │   │   ├── event_service.py    # 이벤트 처리
│   │   │   ├── usage_service.py    # 키오스크 이용 통계
│   │   │   ├── db.py               # SQLite 이벤트 이력 저장
│   │   │   ├── store.py            # SQLite / Supabase 저장 추상화
│   │   │   ├── web/                # 로컬 대시보드 (dashboard.html)
│   │   │   └── viz_3d/             # Three.js 3D 관제 뷰
│   │   ├── supabase/               # 클라우드 스키마와 RPC
│   │   └── web-vercel/             # Vercel 정적 대시보드
│   │
│   ├── alfred_interaction/          # 키오스크 UI (Node.js / React)
│   │   ├── src/                    # React + TypeScript
│   │   ├── server/                 # Express 프록시 서버 (:8787)
│   │   └── RUN.md                  # 상세 실행 가이드
│   │
│   ├── astra_camera/               # Astra 카메라 ROS 2 드라이버
│   └── astra_camera_msgs/          # Astra 커스텀 메시지
│
└── docs/
    ├── 인터페이스_정의서_v2_1.md     # IF-01~05 원본 명세
    ├── alfred_system_design.drawio  # 시스템 설계도
    ├── maps/                        # 층별 SLAM 지도와 좌표
    └── assets/                      # 시연 GIF
        └── presentation/            # 발표 자료에서 가져온 그림
```

## 12. 문서 지도

### 설계와 인터페이스

| 문서 | 내용 |
|---|---|
| [인터페이스 정의서 v2.1](docs/인터페이스_정의서_v2_1.md) | 상태 모델과 IF-01\~05 원본 명세 |
| [인터페이스 계약](docs/INTERFACE_CONTRACT.md) | 초기 설계의 MQTT 전송 기준 계약 |
| [FMS 서버 구현 가이드](docs/FMS_서버_구현가이드.md) | 초기 설계의 임무 배정 서버 구현 규칙 |
| [구성요소 분석](docs/구성요소_분석_fms_viz_monitor.md) | fms_server, viz_3d, monitor_server 코드 분석 |
| [시스템 설계도](docs/alfred_system_design.drawio) | 노드와 토픽을 모두 그린 설계도. draw.io로 연다 |
| [시스템 흐름도](docs/alfred_system_flow.drawio) | 이전 판 흐름도 |
| [전체 통신 구조](docs/SYSTEM_ARCHITECTURE.png) · [배치 토폴로지](docs/DEPLOYMENT_TOPOLOGY.png) · [로봇 유닛 노드](docs/ROBOT_UNIT_NODES.png) | 초기 설계(MQTT, FMS 기준)의 구성도 |
| [alfred_bridge 구조](docs/alfred_bridge_architecture.png) | 브리지 노드 세 개와 주변 노드의 연결 |

### 패키지별 문서

| 패키지 | 문서 |
|---|---|
| 키오스크 UI | [README](src/alfred_interaction/README.md) · [실행 가이드](src/alfred_interaction/RUN.md) · [로봇 상태와 UI 연동 계약](src/alfred_interaction/로봇상태_UI연동_계약.md) · [경보 모듈 가이드](src/alfred_interaction/경보모듈_가이드.md) · [rosbridge 노트북 매뉴얼](src/alfred_interaction/ROSBRIDGE_노트북_매뉴얼.md) |
| 키오스크 UI 설계 | [UI 구조](src/alfred_interaction/docs/UI_구조_정리.md) · [시나리오](src/alfred_interaction/docs/시나리오_정리.md) · [핵심 코드 설명](src/alfred_interaction/docs/핵심코드_설명.md) |
| 관제 서버 | [README](src/alfred_monitor_server/README.md) · [Supabase 설정](src/alfred_monitor_server/supabase/README.md) |
| 비전 | [구조 설명](src/alfred_vision/ARCHITECTURE.md) |

[비전 구조 설명](src/alfred_vision/ARCHITECTURE.md)의 추론 주기와 임계값은 이후 코드 변경을 반영하지 못했다. 현재 값은 [5. 핵심 기술](#5-핵심-기술)의 표와 코드에 있다.

### 발표와 시연

| 자료 | 내용 |
|---|---|
| [`docs/assets/presentation/`](docs/assets/presentation/) | 최종 발표 자료에서 가져온 구성도, 화면, 그래프 |
| [`docs/assets/`](docs/assets/) | 시연 장면과 관제 화면 GIF |

## 13. 한계와 다음 단계

| 구분 | 내용 |
|---|---|
| 측정 | 시스템 수준의 성공률과 응답 시간 기록이 없다. 자동 테스트도 없다 |
| 음성 | 시끄러운 곳에서는 STT 인식이 떨어진다 (발표의 자체 평가) |
| 화면 연동 | 로봇 상태를 받지 못한 구간에서는 키오스크 화면이 시나리오를 따라가지 못했다 (발표의 자체 평가) |
| 장애물 | YOLO와 깊이로 만든 장애물 회피는 전체 시나리오에 합치지 못했다. 아주 좁은 구간에서는 이동이 늦어진다 |
| 배터리 | 발표 자료와 설계도에는 배터리가 20% 아래로 내려가면 도킹하는 분기가 있다. 이 리포지토리의 `patrol_node.py`에는 그 분기가 없다 |
| 인계 | 층을 옮긴 이용자가 같은 사람인지 다시 확인하지 않는다 |
| 문서 | `docs/`의 설계 문서 일부는 MQTT와 FMS를 전제로 한 초기 설계 그대로다 |
| 발표에서 꼽은 다음 단계 | 인계할 때 이용자 재인증 · 시스템 부하를 고려한 통신 구조 · 역사 통합 관제(CCTV, 열차 정보)와의 실시간 연동 · 임베디드 환경에 맞춘 모델 경량화 |

---

이 리포지토리는 팀 리포지토리 [sungyu-sung/rokey_alfred](https://github.com/sungyu-sung/rokey_alfred)의 포크다. 라이선스는 [MIT](LICENSE)다.

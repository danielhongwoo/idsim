# idsim 인터페이스

이 문서는 idsim의 레이어 사이 인터페이스를 필드와 동작 단위로 정한다. 앞 부분은 PX4와 ROS 2 사이(기준 버전, 공통 규칙, 시간 기준, 좌표계, PX4 토픽, 기체 식별, 명령, setpoint, SITL 파라미터, 포트)이고, 뒷 부분은 `idsim_interfaces`의 정의별 계약이다. 설계의 배경과 고정 원칙은 `docs/architecture.md` "인터페이스 계약" 절에 있다.

각 절의 첫 줄에 그 절의 고정 상태를 적는다. "고정 전"인 절의 문장은 지금의 정의와 동작이며, 첫 소비자의 구현에서 드러난 문제에 한해 바뀔 수 있다.

## 고정 상태

PX4 인터페이스("PX4 쪽 기준 버전", "좌표계", "PX4 토픽", "기체 식별과 네임스페이스", "VehicleCommand", "Offboard setpoint", "SITL 파라미터", "포트" 절)와 공통 규칙("공통 규칙", "시간 기준", "정의 작성 규칙", "변경 절차와 계약 테스트" 절)은 고정이다. 예외는 "계약 토픽 QoS"의 `VehicleState` 상태 행이고 고정 전이다. `idsim_interfaces`의 정의 파일(msg 10개, action 1개)은 모두 있고, 고정은 첫 소비자가 생기는 Phase의 완료에 맞춰 파일 단위로 나눈다.

| 파일 | 묶음 | 상태 |
| --- | --- | --- |
| `action/ExecuteMission.action` | 미션 실행 | 고정 |
| `msg/Mission.msg` | 미션 실행 | 고정 |
| `msg/MissionItem.msg` | 미션 실행 | 고정 |
| `msg/YawSetpoint.msg` | 미션 실행 | 고정 |
| `msg/TakeoffItem.msg` | 미션 실행 | 고정 |
| `msg/LoiterItem.msg` | 미션 실행 | 고정 |
| `msg/GoToItem.msg` | 미션 실행 | 고정 |
| `msg/TrackEntityItem.msg` | 미션 실행 | 고정 |
| `msg/TargetState.msg` | 표적 | 고정 |
| `msg/VehicleState.msg` | 기체 요약 | 고정 전(Phase 2 완료에 고정. WebSocket JSON 스키마 고정과 함께) |
| `msg/MissionEvent.msg` | 미션 기록 | 고정 전(Phase 2 완료에 고정. 기록물 인덱스가 필드를 검증한 뒤) |

"고정"의 정의.

- 고정의 단위는 타입이 아니라 파일이다. 한 파일이 고정되면 그 파일의 직접 필드(이름, 타입, 순서, 기본값)와 상수(이름, 값), 그리고 이 문서에 적힌 그 필드와 상수의 의미가 고정된다. 중첩된 타입의 내용은 그 타입의 파일이 고정될 때 고정된다.
- 중첩 타입이 바뀌면 그것을 담은 타입의 type hash(RIHS01)와 펼친 정의도 바뀐다. 이 전파는 상위 타입의 변경으로 보지 않으며, 그 중첩 타입이 고정되기 전까지만 허용된다. 미션 타입은 모두 고정이라 어떤 golden 변경도 계약 변경이다.
- `MissionItem`의 직접 필드에는 `go_to`, `track_entity` 자리와 `TYPE_GOTO`, `TYPE_TRACK_ENTITY`, `TYPE_RTL`의 값이 있고 이것은 고정이다. 이 서브메시지를 다른 타입으로 바꾸는 것은 고정된 계약의 변경이다.
- 상수(enum 값, 비트, 이름)는 고정 전후 모두 추가만 한다. 상수의 의미는 그 상수를 처음 쓰는 소비자가 생기는 묶음과 함께 고정된다(`VehicleState`의 `WARN_*`는 Phase 2).
- 고정 전인 파일은 첫 소비자의 구현에서 드러난 문제에 한해 바꿀 수 있고, 고정 뒤에는 새 요구가 있어야 한다. 어느 쪽이든 "변경 절차와 계약 테스트" 절을 따른다.
- 의미 문장 가운데 실측이나 소스로 확인하지 않은 경계 상황의 기체 동작은 "미확인"으로 표시하고, 그때 노드가 택하는 보수적 동작을 함께 적는다. 미확인 표시는 고정을 막지 않는다. 관찰된 문제가 그 동작을 반증하면 변경 절차로 고친다.

## PX4 쪽 기준 버전

고정 상태: 고정.

| 항목 | 값 | 출처 |
| --- | --- | --- |
| PX4 | `v1.17.0` | `docker/versions.env` `PX4_TAG` |
| px4_msgs | `86d8239e962f6939e05c3737784f60c02fa884db` | `docker/versions.env` `PX4_MSGS_REF`, `tests/fixtures/px4/v1.17.0/env.txt` |
| uXRCE-DDS Agent | `v2.4.3` | `docker/versions.env` `XRCE_AGENT_TAG` |
| ROS 2 | Jazzy | `docker/versions.env` `ROS_DISTRO` |
| rmw | `rmw_cyclonedds_cpp`(모든 ROS 2 컨테이너의 `RMW_IMPLEMENTATION`) | `tools/gen_compose.py` `RMW`, `tests/fixtures/px4/v1.17.0/env.txt` |
| PX4 golden | `tests/fixtures/px4/v1.17.0/`(`topics.txt`, `qos/`, `env.txt`) | 환경 스모크 golden 단계가 만든다(`docs/smoke-test.md`) |

- PX4 태그를 올리는 조건은 환경 스모크 golden 단계의 통과다. 새 태그의 golden은 `tests/fixtures/px4/<PX4_TAG>/`에 새로 두고, 이 문서의 토픽 표를 그 golden으로 다시 만든다.
- `PX4_MSGS_REF`는 세 곳(`docker/versions.env`, golden `env.txt`, ros-ws 이미지의 `IDSIM_BUILD_PX4_MSGS_REF`)이 같아야 하고 `idsim_common`의 `test_topics_golden`이 판정한다. 셋이 다르면 토픽은 보이지만 역직렬화가 조용히 실패할 수 있기 때문이다.
- 이 문서의 PX4 소스 행 번호는 PX4 `v1.17.0` 태그의 원문 기준이다.

## 공통 규칙

고정 상태: 고정. 단 "계약 토픽 QoS"의 `VehicleState` 상태 행은 고정 전.

`idsim_interfaces`의 모든 정의와 그 정의를 쓰는 노드에 적용된다. 정의별 문장은 각 정의의 절에 있다.

- 단위는 SI다(m, m/s, rad, s). 스칼라 필드 이름에 단위 접미사(`_m`, `_rad`, `_deg`, `_s` 등)를 붙이고, geometry_msgs 필드는 주석에 단위를 적는다.
- 계약 프레임은 `"world"` 하나다. 원점은 `config/fleet.yaml`의 `world.origin`이 가리키는 점(Gazebo 월드 (0, 0, 0))이고, 축은 x 동, y 북, z 위(ENU)이며, yaw는 ENU yaw(동 0, 반시계 양, `[-pi, pi)`)다. `header.frame_id`는 그 메시지의 `FRAME_ID` 상수와 같고, 소비자는 다르면 버린다.
- 기체 로컬 NED, 동체 FRD, 위경도는 미션과 표적 계약에 나오지 않는다(`VehicleState`만 지도 표시용 WGS84를 함께 싣는다). PX4 timestamp(us)와 PX4의 enum 값(`nav_state`, `arming_state`)은 어떤 필드에도 넣지 않는다. PX4 값에서 계약 값으로의 변환표는 생산자 한 곳에만 둔다.
- NaN과 무한대는 어떤 필드에도 넣지 않는다. 값이 없으면 짝이 되는 `*_valid`가 false이고 값은 0이다. NaN을 "제어 안 함"으로 쓰는 PX4 `TrajectorySetpoint`의 관례는 `idsim_mission` 안에서만 번역한다.
- enum은 uint8 상수이고 0은 "모름 또는 무효"다. 기본 생성된 메시지가 유효한 값이 되지 않는다. 소비자는 모르는 값을 UNKNOWN 또는 OTHER로 다룬다. 상수는 추가만 하고 값을 재사용하지 않는다.
- 의존은 `builtin_interfaces`, `std_msgs`, `geometry_msgs`뿐이다. 위치와 속도는 `std_msgs/Header` + `geometry_msgs/Point`, `geometry_msgs/Vector3`로 싣는다. 좌표가 없는 메시지(`MissionEvent`, `ExecuteMission` feedback)는 Header 대신 `builtin_interfaces/Time stamp`를 둔다.
- 시각은 "시간 기준" 절을 따른다.

### 이름과 식별자

이름의 고정 부분(토픽, action, 프레임 이름)은 메시지의 string 상수(`ACTION_NAME`, `TOPIC_NAME`, `TOPIC_PREFIX`, `TOPIC_SUFFIX`, `FRAME_ID`)로 둔다. C++ 노드와 Python 판정 코드는 문자열을 다시 쓰지 않고 같은 상수로 전체 이름을 조립한다. 전체 이름의 조립과 id 검증은 C++은 `idsim_common`, Python은 판정 코드의 `tests/support`와 표적 어댑터의 `idsim_sim`이 한다.

| 이름 | 전체 이름 | 상수 |
| --- | --- | --- |
| 미션 실행 action | `/<vehicle_id>/execute_mission` | `Mission.ACTION_NAME` |
| 미션 기록 토픽 | `/<vehicle_id>/mission_event` | `MissionEvent.TOPIC_NAME` |
| 기체 요약 토픽 | `/<vehicle_id>/vehicle_state` | `VehicleState.TOPIC_NAME` |
| 표적 토픽 | `/targets/<target_id>/state` | `TargetState.TOPIC_PREFIX`, `TargetState.TOPIC_SUFFIX` |
| 계약 프레임 | `world` | `VehicleState.FRAME_ID`, `TargetState.FRAME_ID`(같은 값) |

| 식별자 | 규칙 |
| --- | --- |
| `vehicle_id` | 기체 네임스페이스에서 앞의 "/"를 뗀 ROS 이름 토큰 하나. 출처는 `config/fleet.yaml`에서 생성된 `stack.json`과 노드 params이고, 노드와 테스트는 계산하지 않고 읽는다("기체 식별과 네임스페이스" 절). 소비자는 내용을 해석하지 않는다(번호를 뽑거나 sysid를 계산하지 않는다) |
| `mission_id` | `^[a-z0-9][a-z0-9_-]{0,63}$`. 불투명 문자열. Executor는 해석하지 않는다. 같은 값이 재사용될 수 있다 |
| `target_id` | `^[a-z][a-z0-9_]{0,31}$`. 시뮬레이션에서는 `fleet.yaml`의 `targets[].id` = Gazebo 엔티티 이름 = 토픽 토큰 = 메시지 필드다. `idsim_common::TargetId::parse`가 이 규칙을 검사하고 `target_state_topic(id)`가 상수 두 개로 토픽을 조립한다(`target.hpp`) |

### 계약 토픽 QoS

QoS 계약은 reliability와 durability 둘이다. 사건 행과 `TargetState` 상태 행은 고정이고, `VehicleState` 상태 행은 발행자와 구독자로 확인한 뒤 Phase 2 완료에 고정한다. 상태 행은 토픽마다 그 메시지 파일과 함께 고정한다. history와 depth는 구현 값이고 계약이 아니다. DDS deadline과 liveliness로 신선도를 판정하지 않는다(벽시계 기준이다). PX4 토픽의 QoS는 "PX4 토픽 QoS" 절에 있다.

| 토픽 묶음 | 발행 | 구독 | 구현(`idsim_common`) |
| --- | --- | --- | --- |
| 상태(`VehicleState`, `TargetState`) | RELIABLE, VOLATILE | BEST_EFFORT, VOLATILE | `state_pub_qos()`, `state_sub_qos()`(`contract_qos.hpp`. KEEP_LAST 5). `TargetState`는 표적 어댑터(Python. 같은 값을 다시 적는다)가 발행하고 Executor가 구독한다. `VehicleState`는 아직 발행하거나 구독하는 노드가 없다 |
| 사건(`MissionEvent`) | RELIABLE, VOLATILE | RELIABLE, VOLATILE | `event_pub_qos()`, `event_sub_qos()`(`contract_qos.hpp`. KEEP_LAST 10) |

- 상태 토픽 구독이 BEST_EFFORT인 것은 라이브 발행자와 rosbag2 재생 발행자 어느 쪽과도 맞게 하려는 것이다. 상태 토픽의 주기는 계약이 아니다.
- 사건 토픽은 구독이 BEST_EFFORT이면 사건을 잃으므로 양쪽 모두 RELIABLE이다. TRANSIENT_LOCAL은 쓰지 않는다(지난 실행의 사건이 새 구독자에게 현재 사건으로 보인다). TRANSIENT_LOCAL 구독은 이 발행자와 맞지 않는다.
- 사건 토픽은 VOLATILE이라 늦게 붙은 구독자는 지난 사건을 받지 않는다. 구독을 만드는 순서는 "MissionEvent" 절의 발행 규칙에 있다.

## 시간 기준

고정 상태: 고정.

- 정식 기준은 ROS 시각이다. `use_sim_time`이 true이면 노드 시계는 `/clock`을 따르고, idsim의 모든 운용 노드는 true로 돈다(생성기가 `params/ops-N.yaml`의 `/**`에 `use_sim_time: true`를 싣고, Executor는 configure에서 false를 거부한다). 판정, 집계, 계약 메시지의 모든 시각 필드와 시간 길이 필드, 기록물 timestamp는 모두 ROS 시각이다. 벽시계가 아니다.
- 이 문서에서 "ROS 시각"은 이 뜻이다. 메시지는 시뮬레이터에 의존하지 않으므로 "시뮬레이션 시각"이라고 쓰지 않는다.
- `/clock`의 공급자는 `bridge` 서비스의 ros_gz_bridge다(bridge가 넘기는 토픽은 `/clock` 하나다).
- 벽시계를 쓰는 곳과 그 이유는 `docs/architecture.md` "인터페이스 계약" 절의 목록이 정본이다. 어느 것도 판정 기준이 아니고 hang 방지와 시계 이상 검출이다.

PX4 timestamp.

- PX4 메시지의 `timestamp` 필드(us)는 PX4 hrt 시각이다. SITL에서 PX4 hrt는 Gazebo `/world/<월드>/clock`의 `sim` 시간(us)이다(PX4 gz_bridge가 이 토픽의 clock callback에서 PX4 lockstep 시계에 쓴다. 첫 callback은 `CLOCK_REALTIME`에만 쓰고 lockstep 시계에는 두 번째 callback부터 쓴다. `src/modules/simulation/gz_bridge/GZBridge.cpp` 331-347행, `platforms/posix/src/px4/common/drv_hrt.cpp` 106-110행, 484-491행. `drv_hrt.cpp`의 이 경로는 `ENABLE_LOCKSTEP_SCHEDULER`가 정의된 빌드의 것이다. `boards/px4/sitl/sitl.cmake` 4-13행은 환경변수 `replay`가 없으면 이것을 켜고 `CMakeLists.txt` 203-204행이 정의를 더하며, `docker/Dockerfile.px4`의 `make px4_sitl_default`는 `replay`를 주지 않는다. CMake 소스를 읽은 결과이고 빌드 로그로 확인하지는 않았다). ROS `/clock`은 ros_gz_bridge가 gz `/clock`을 변환한 것이다(`tools/gen_compose.py`의 `bridge` 서비스). gz `/clock`과 `/world/<월드>/clock`은 gz-sim 서버의 SimulationRunner가 `PublishStats()`에서 같은 clock 메시지 하나를 두 토픽에 연달아 발행하므로 같은 `sim` 시간을 싣는다(sim-base 이미지에 설치된 gz-sim의 `src/SimulationRunner.cc`. 8.15.0은 553-567행, 8.16.0은 553-574행이고 두 판은 clock 메시지의 sim 필드와 발행 구조가 같다. 8.16.0은 system 필드를 채우는 코드만 다르다. `docker/versions.env`는 릴리스 이름 `GZ_RELEASE=harmonic`과 기대하는 gz-sim 버전을 플랫폼마다 적는다(amd64 `GZ_SIM_VERSION=8.16.0`, arm64 `GZ_SIM_VERSION_ARM64=8.15.0`). apt 설치를 그 버전으로 고정하지는 않는다). 단 `/clock`은 gz-transport에 `/clock`의 다른 발행자가 없을 때만 만들어진다(같은 파일 8.15.0은 845-871행, 8.16.0은 852-878행. 월드 수는 보지 않으므로 월드를 더해도 `/clock`은 만들어진다). 이 검사는 SimulationRunner 생성 시점에 한 번만 하므로 먼저 만들어진 월드의 시간만 싣는다. idsim은 월드 하나이고 bridge가 `/clock`을 gz->ROS 한 방향(`[`)으로만 연결해 gz 쪽에 발행자를 만들지 않으며 bridge가 gazebo 뒤에 뜨므로 만들어진다. bridge를 양방향이나 ROS->gz로 바꾸거나, bridge를 gazebo보다 먼저 띄우거나, 월드를 더하면 이 문장을 다시 본다. 월드를 더하면 `/clock`은 먼저 만들어진 월드의 시간만 싣고, PX4는 `/world/<PX4_GZ_WORLD>/clock`을 쓰므로 두 토픽이 같은 `sim` 시간이라는 문장이 깨진다. [실측] 명령 전송 뒤 처음 받은 `vehicle_status` 표본의 `timestamp - Px4Timestamp`(표본의 PX4 시각 빼기 그 명령에 실은 노드의 ROS 시각)는 SITL 실측의 169건 모두 +8에서 +20 ms였고 부호가 섞이지 않았다. 그래서 두 시각 사이에 이보다 큰 상수 오프셋은 없다. `/clock`은 gz-transport, bridge, DDS를 거치는 전달 경로만큼 늦으므로 같은 순간의 두 값은 같지 않다. 이 지연만 따로 측정하지는 않았다(위 차이에는 지연, 명령 처리, 표본 publish 간격이 섞여 있다).
- 그래서 판정과 신선도 검사의 경과 시간은 PX4 `timestamp`를 ROS 시각과 비교하지 않고 메시지를 받은 시점의 ROS 시각으로 잰다. PX4 `timestamp`는 ULog 정렬, PX4 쪽 묵은 setpoint 판정, 같은 토픽 표본끼리의 순서 비교(Executor의 "N회 연속 확인"에서 같은 표본 건너뛰기)에 쓴다.
- 예외 하나: 취소의 지상 분기에서 DISARMED 표본을 셀 때 Executor는 표본의 PX4 `timestamp`를 첫 disarm에 실은 timestamp(노드의 ROS 시각)와 비교한다("취소" 절). `/clock`이 늦으므로 이 비교만으로는 disarm 처리 뒤의 표본임이 보장되지 않는다(그 지연은 따로 재지 않았다). `ros_ws/src/idsim_mission/src/core/rules.cpp`의 `is_after_disarm_send`는 이 timestamp 조건(표본 `timestamp`가 첫 disarm의 timestamp보다 엄격히 큼)과 수신 tick 조건(표본을 받은 tick이 첫 disarm을 보낸 tick보다 뒤)을 함께 본다. tick 조건은 전송한 tick과 그 이전 tick에 받은 표본만 거른다. 처리 전 DISARMED 표본 하나는 지연 창에서 통과할 수 있고, 이를 막는 것은 서로 다른 `timestamp`를 가진 DISARMED 표본 3개의 연속 확인(`kConfirmSamples = 3`)과, arm과 disarm이 같은 `vehicle_command` queue에서 FIFO로 처리된다는 점이다([소스] `Commander.cpp` 1888-1902행은 루프 한 번에 명령 하나를 꺼내 처리하고 generation이 연속인지 검사해 끊기면 오류를 기록하고 처리는 계속한다. 꺼내는 순서가 publish 순서인 것은 uORB queue의 동작이다(`platforms/common/uORB/uORBDeviceNode.hpp` 225-263행. queue 길이 8은 `msg/versioned/VehicleCommand.msg` 181행이고, 구독자가 그보다 뒤처지면 오래된 명령을 잃는다). [실측] arm 직후에 disarm을 보낸 10회가 모두 DISARMED로 끝났다). 처리 전 표본이 확인에 들어갈 수 있는 창은 arm이 처리되기 전이고, 그 폭은 W_arm(arm에 실은 timestamp에서 그 arm의 `vehicle_command_ack.timestamp`까지) 이하다. 잘못된 확인에는 이 창 안에 서로 다른 timestamp의 DISARMED `vehicle_status` publish 3개, 즉 publish 간격 두 개가 들어가야 한다. W_arm이 그보다 좁으므로 이 규칙을 유지한다([실측] `run_sitl.sh` 1회의 ULog에서 arm, Offboard 전환, NAV_LAND의 W는 모두 16 ms 이하이고 W_arm은 8 ms 이하였다. ULog의 `vehicle_command.timestamp`는 실은 값 이하이므로 이 값은 상한이다). 이 판단은 지상 arm 진입이 arm 앞에 이 goal의 명령을 남기지 않는다는 순서("준비 단계" 절)에 기댄다. tick 주기가 W보다 길다는 시간 여유에는 기대지 않는다(그 여유는 SITL 1 스택에서만 근거가 있다). 이 goal 밖의 출처(GCS 등)가 기체를 arm하지 않는다는 것도 전제한다. 이 조건이 깨지는 관측(Phase 2 다중 스택 부하 등)이 나오면 받아들여진 disarm ack의 `timestamp` 이상인 DISARMED 표본만 세도록 바꾼다. 같은 확인 함수를 공중 종료 단계의 지상 대기 disarm에도 쓴다("공중에서 끝나는 미션" 절).
- 공통 SITL 파라미터 `UXRCE_DDS_SYNCT=0`(`config/px4/sitl_params.env`)으로 uXRCE-DDS 세션의 시간 동기화를 끈다. 그러면 세션 `time_offset`이 0이다.
- PX4는 /fmu/in 메시지를 받을 때 `timestamp`가 0이면 수신 시각으로 채우고, 아니면 `min(timestamp - time_offset, 수신 시각)`으로 쓴다(`Tools/msg/templates/ucdr/msg.h.em` 167-169행. `config/px4/sitl_params.env`의 근거 주석). 그래서 0이나 벽시계 값을 넣으면 PX4에는 "지금"으로 보이고, 묵은 setpoint를 `COM_OF_LOSS_T`로 판정하는 경로가 조용히 꺼진다. ROS 시각은 PX4 hrt보다 늦으므로 노드가 넣은 값은 이 `min`에서 잘리지 않는다. 근거는 전달 경로 구조와 위의 [실측](전송 뒤 첫 표본의 `timestamp`가 169건 모두 전송에 실은 값보다 8-20 ms 컸다. 노드 값이 PX4 hrt보다 크게 앞섰다면 나오지 않는 값이다)이고, 잘림 여부를 직접 본 것은 아니다. 시나리오 T(묵은 `timestamp`의 Offboard 신호를 PX4가 묵은 것으로 판정한다)는 노드 값이 그대로 쓰인다는 간접 근거다.
- 규칙: 노드가 /fmu/in에 넣는 `timestamp`는 노드 시계의 ROS 시각(us)이다. 0과 벽시계 값은 보내지 않는다. `idsim_common::Px4Timestamp::now(clock)`가 유일한 생성 경로이고, 시계가 `RCL_ROS_TIME`이면서 ROS 시간 override가 켜져 있고(`/clock` 구독 중) 값이 1 us 이상일 때만 값을 만든다. 그 밖(override가 꺼진 ROS 시계, `RCL_SYSTEM_TIME`, `RCL_STEADY_TIME`, `/clock` 수신 전의 0)에서는 값이 없고, 값이 없으면 /fmu/in에 아무것도 보내지 않는다. Executor는 activate 때 값을 만들 수 없으면 activate를 실패시키고, goal 실행 중에 만들 수 없으면 그 tick의 발행과 명령을 버리고 goal을 ABORTED로 끝낸다(정리 중이 아니면 `REASON_INTERNAL`, 정리 중이면 원래 reason을 유지하고 detail에 적는다. `ros_ws/src/idsim_mission/src/core/mission_runner.cpp`). `VehicleCommandBuilder`와 setpoint helper는 `Px4Timestamp` 인자로만 timestamp를 받는다(`ros_ws/src/idsim_common/include/idsim_common/px4_timestamp.hpp`, `test/test_px4_timestamp.cpp`).
- `UXRCE_DDS_SYNCT=0`에서 uXRCE-DDS client는 시간 callback으로 세션 `time_offset`에 0만 쓰는 `on_time_no_sync`를 달고 `Timesync`를 갱신하지 않으므로(`src/modules/uxrce_dds_client/uxrce_dds_client.cpp` 69-73행, 206행, 318-323행) client 쪽의 `timesync_status` 발행이 없다. DDS writer는 만들어지므로 `fmu/out/timesync_status` 토픽은 그래프에 남지만 표본은 오지 않는다. MAVLink 모듈이 같은 uORB 토픽에 쓰는 경우(GCS가 TIMESYNC를 보낼 때)는 확인하지 않았다. 이 토픽으로 시간 동기 상태를 판정하지 않고, 이 토픽의 수신을 기다리지 않는다.
- `UXRCE_DDS_SYNCT=0`은 시뮬레이션 환경 때문에 둔 값이고 실기체의 값은 정하지 않았다. 1이면 uXRCE-DDS client가 세션 `time_offset`(Agent 호스트 OS 시각과 PX4 시각의 차. `src/modules/uxrce_dds_client/module.yaml` 93행, `src/lib/timesync/Timesync.cpp` 51행)을 적용한다. /fmu/in은 `min(timestamp - time_offset, 수신 시각)`으로 읽고(`Tools/msg/templates/ucdr/msg.h.em` 169행), /fmu/out은 `timestamp`와 `timestamp_sample`에 `time_offset`을 더해 낸다(같은 파일 139-144행). 그래서 1로 바꾸려면 다음이 함께 바뀌어야 한다. (1) 노드가 /fmu/in에 넣는 `timestamp`의 기준이 Agent 호스트 OS 시계여야 한다. 지금 노드의 값은 `/clock`에서만 나오므로(이 절의 `Px4Timestamp` 생성 조건과 아래 항목의 `use_sim_time` 강제), 이 조건은 그 생성 조건, `use_sim_time` 강제, `/clock`의 출처 가운데 어느 것이 바뀌어야 채워진다. 어느 것을 바꿀지는 정하지 않았다. (2) 노드와 Agent가 같은 호스트에 있거나 두 호스트의 시계가 동기되어 있어야 한다. (3) /fmu/out의 `timestamp`가 PX4 hrt 축이 아니게 되므로 ULog와 정렬하려면 offset을 기록해야 한다. client는 세션을 만들 때 시간 동기화가 수렴할 때까지 반복해 기다리고 timeout이 거듭되면 오류를 낸다(`src/modules/uxrce_dds_client/uxrce_dds_client.cpp` 326-353행). 그 오류 뒤의 동작은 [미확인]이다. Agent v2.4.3은 시간 동기화 응답에 `std::chrono::high_resolution_clock::now().time_since_epoch()`를 싣는다(Micro-XRCE-DDS-Agent `include/uxr/agent/utils/Time.hpp` 25-31행, `src/cpp/processor/Processor.cpp` 731-736행). 이 시계가 무엇인지는 표준 라이브러리 구현에 달려 있다. xrce-agent 이미지(Ubuntu 24.04)의 Agent 실행 파일과 라이브러리는 libstdc++ 14.2.0에 링크되어 있고(`ldd`), 같은 Ubuntu 24.04의 libstdc++ 헤더 `bits/chrono.h` 1289행은 `high_resolution_clock`을 `system_clock`의 별칭으로 둔다. 그래서 이 이미지의 Agent 시계는 epoch 기준의 system_clock으로 본다 [추정: 헤더는 Agent의 build stage가 아니라 같은 배포판의 다른 이미지에서 읽었다]. PX4 `timestamp`를 노드의 ROS 시각과 직접 비교하는 곳(위 예외의 `is_after_disarm_send`)은 노드를 그대로 두고 PX4만 1로 바꾸면 같은 축에 있지 않다(표본의 `timestamp`는 `time_offset`이 더해진 Agent 호스트 시각 축이고, 첫 disarm에 실은 값은 `/clock` 축이다. `time_offset`의 부호는 `uxrce_dds_client.cpp` 58-67행의 `on_time`이 `-timesync->offset()`으로 정한다). 그때 timestamp 조건과 /fmu/in의 `min`이 실제로 어떻게 동작하는지는 실행으로 확인하지 않았다 [미확인]. 조건 (1)과 (2)를 채우면 양쪽이 Agent 호스트 시각 축에 놓인다 [추정: 소스에서 도출했고 이 구성을 실행해 보지 않았다]. 그때 남는 차이(시간 동기화의 추정 오차. 두 호스트면 호스트 간 동기 오차도 든다)에서 timestamp 조건의 엄격 비교가 성립하는지는 확인하지 않았다 [미확인]. 보수적 동작: 이 절의 규칙은 0에서만 성립하는 것으로 두고, 위 조건과 미확인 항목을 정하기 전에는 1로 바꾸지 않는다. 1로 둔 기체는 이 계약 밖이다("SITL 파라미터" 절).
- 이와 별개로 운용 노드는 `/clock`이 있어야 돈다. Executor는 `use_sim_time`이 true가 아니면 configure를 거부하고(`ros_ws/src/idsim_mission/src/node/mission_executor_node.cpp`), `Px4Timestamp`는 위 규칙대로 ROS 시간 override가 꺼진 시계에서 값을 만들지 않는다. 이것은 `UXRCE_DDS_SYNCT`와 무관한 노드 쪽 조건이다.

## 정의 작성 규칙

고정 상태: 고정.

`idsim_interfaces`의 정의 파일을 고치거나 더할 때 지킨다. 앞의 둘은 계약 테스트의 guard가 잡고, 나머지는 검토 항목이다.

- string 상수와 기본값에 "#"을 넣지 않는다. rosidl 파서는 따옴표 안의 "#"도 주석으로 처리한다.
- 줄 끝 주석에 그 줄 앞부분과 같은 문자열을 쓰지 않는다. `ros2 interface show`가 그 자리에서 줄을 잘라 펼친 정의가 틀려진다("uint8 status  # status"가 "uint8"이 된다). 여러 줄에 걸친 의미 주석은 줄 전체 주석으로 쓴다.
- 이름 상수는 C++에서 namespace 범위 static 변수의 초기화식에 쓰지 않는다(함수와 생성자 안에서만 쓴다). rosidl string 상수는 동적 초기화라 초기화 순서가 정해지지 않는다.
- 필드 이름에 C, C++, Python 예약어를 쓰지 않는다(`goto`는 C 생성기에서 컴파일이 실패해 `go_to`다).
- 주석은 한국어로 쓰고 단위와 좌표계를 필드마다 적는다. `.msg`, `.action`에는 저작권 머리말을 넣지 않는다(type description 원문에 들어간다).
- bounded string이나 공백이 든 기본값을 가진 필드를 더할 때는 계약 테스트의 상수 줄 판정(`"=" in line`)을 상수 정규식 기준으로 바꾼다. 지금은 그런 필드가 없다.

## 변경 절차와 계약 테스트

고정 상태: 고정.

- 메시지 안에 버전 필드나 버전 상수를 두지 않는다. `package.xml` 버전을 계약 식별에 쓰지 않는다. 타입 식별은 type hash(RIHS01)가 한다(상수는 hash에 들어가지 않는다).
- 필드는 끝에 추가만 하고 기존 필드의 이름, 타입, 의미, 단위를 바꾸지 않는다. 상수 값은 재사용하지 않는다. 예약 필드를 미리 두지 않는다(CDR은 위치 기반이라 자리를 잡아도 호환이 생기지 않는다).
- 계약 테스트(`idsim_interfaces/test/`)의 golden은 세 종류다.

| golden | 내용 | 잡는 것 |
| --- | --- | --- |
| `test/golden/type_hashes.txt` | 타입별 RIHS01 한 줄 | 필드 변경. 중첩 타입의 변경이 상위 타입에 번진다 |
| `test/golden/<msg 또는 action>/<Type>.txt` | `ros2 interface show --no-comments` 출력(펼친 정의) | hash가 잡지 못하는 상수 값, 상수 추가, 기본값 변경. 출력의 최상위 줄이 직접 정의와 같은지를 먼저 단정한다 |
| `test/golden/direct/<msg 또는 action>/<Type>.txt` | 그 파일의 직접 필드와 상수만(주석과 빈 줄을 빼고 공백을 정규화) | "고정"의 판정 단위. 고정된 파일의 이 golden이 바뀌면 고정된 계약의 변경이고, 앞의 둘만 바뀌면 중첩 타입에서 온 전파다 |

- 상수 검사: `MissionItem`의 `TYPE_*` 집합, 값 0을 가진 상수는 `*_UNKNOWN` 또는 `*_NONE`뿐, 이름 상수가 이름 규칙과 맞음, `VehicleState.FRAME_ID == TargetState.FRAME_ID`, `MissionEvent`의 `STATUS_*`가 `action_msgs/GoalStatus`의 같은 이름 상수와 같은 값.
- golden이 다르면 테스트가 diff와 어느 종류의 golden인지를 출력하고 실패한다. 자동 갱신은 하지 않는다. 갱신은 `tools/ros_ws.sh shell` 안에서 `IDSIM_UPDATE_GOLDEN=1 colcon test --packages-select idsim_interfaces`로만 되고, 달라진 golden만 쓰며 파일마다 경고를 낸다.
- 주석은 golden에 들어가지 않는다. 의미 문장만 바뀌는 변경은 golden을 바꾸지 않으며, 이 문서와 정의 주석을 함께 고친다.
- 계약 변경 PR에는 golden 갱신, 이 문서, PR 본문의 결정 근거, (Phase 3 뒤) proto와 왕복 테스트, 영향받는 replay fixture 갱신이 함께 들어가고 계약 owner의 승인이 필요하다.

## 좌표계

고정 상태: 고정.

PX4 쪽은 지구 NED, 동체 FRD이고 ROS와 Gazebo 쪽은 지구 ENU, 동체 FLU다. 변환은 `idsim_common::frames`(`ros_ws/src/idsim_common/include/idsim_common/frames.hpp`) 한 곳에 두고, setpoint를 보낼 때와 표적 속도를 setpoint로 바꿀 때 축 치환은 이 함수를 쓴다.

| 대상 | PX4 <-> ROS | 함수 |
| --- | --- | --- |
| 지구 벡터(위치, 속도, 가속도) | (n, e, d) <-> (e, n, -d) | `ned_to_enu`, `enu_to_ned` |
| 동체 벡터(각속도, 동체 속도) | (f, r, d) <-> (f, -r, -d) | `frd_to_flu`, `flu_to_frd` |
| 자세 | `q_enu_flu = R_enu_ned * q_ned_frd * R_frd_flu` | `px4_to_ros_orientation`, `ros_to_px4_orientation` |
| yaw | `yaw_enu = wrap_pi(pi/2 - yaw_ned)`, 역변환도 같은 식 | `ned_to_enu_yaw`, `enu_to_ned_yaw` |
| 대각 분산 | 축 치환만, 부호 유지 | `ned_to_enu_variance`, `enu_to_ned_variance` |

- NED yaw는 북 0, 시계방향 양이고 ENU yaw는 동 0, 반시계방향 양이다. 결과는 `[-pi, pi)`다(`wrap_pi`).
- PX4 쿼터니언은 Hamilton 규약, 배열 순서 (w, x, y, z), FRD 동체 -> NED 지구 회전이다. q와 -q는 같은 회전으로 본다.
- 벡터 변환은 축 치환과 부호만 쓰므로 NaN은 그 축에만 남는다(`TrajectorySetpoint`의 NaN은 "제어하지 않음"이다). 비대각 공분산은 다루지 않는다.
- px4_ros_com `frame_transforms`는 래핑하지 않고 `test/test_frames.cpp`의 차등 비교 기준으로만 쓴다(공분산 변환 오류와 NaN 번짐이 있다).
- 원점 이동(world ENU <-> 기체 로컬 NED)은 `idsim_common::geo`(`geo.hpp`)에 있다. 사슬은 gz LOCAL2 -> WGS84 -> PX4 MapProjection이고, `world_enu_to_local_ned`와 `local_ned_to_world_enu`가 한 번에 거친다. 입력은 PX4가 실제로 쓰는 원점(`LocalReference`)과 params로 받은 `world.origin`(`WorldOrigin`. Executor는 누락, 비유한, 범위 밖이면 configure를 거부한다)이다. 기준이 유효한지 보는 술어는 호출하는 px4 어댑터가 먼저 거친다. 이 변환을 쓰는 곳은 Executor의 `Px4FramePort`(`ros_ws/src/idsim_mission/include/idsim_mission/px4/frame_port.hpp`)다. GOTO와 TRACK_ENTITY의 world ENU 점과 표적 속도를 그 tick의 기준(`vehicle_local_position`의 `ref_lat`, `ref_lon`, `ref_alt`)과 `world.origin`으로 로컬 NED로 바꾼다. 기준은 `xy_global`과 `z_global`이 true이고 `ref_lat`, `ref_lon`, `ref_alt`가 유한하며 `ref_alt`가 정확히 0.0이 아닐 때만 유효하다(PX4는 고도 원점이 없을 때 `ref_alt`에 NaN이 아니라 0을 낸다). 기준이 무효이거나 결과를 `trajectory_setpoint`에 실을 수 없으면(비유한 또는 float32 범위 밖) 변환은 값 없음이다. 기준은 그 tick의 위치와 같은 `vehicle_local_position` 표본에서 읽는다.
- world ENU는 `world.origin`에서의 접평면 직교 좌표다(사슬의 첫 단계가 그 뜻을 정한다). z는 접평면 위 높이이고 타원체 고가 아니다. 그래서 원점에서 수평으로 멀어질수록 같은 z의 점이 타원체 위로 높아진다([계산] 원점에서 수평으로 1e4 m 떨어진 곳은 약 7.8 m, 좌표 상한(1e5 m)의 끝은 약 783 m, 상한 상자의 수평 꼭짓점(약 1.41e5 m)은 약 1.57 km 더 높다). 사슬은 이 차이를 고치지 않고 그대로 옮긴다. 미션의 좌표 상한("GoToItem과 TrackEntityItem" 절)은 float32 정밀도와 PX4의 확인된 동작 범위를 묶는 값이고 이 높이 차를 묶지 않는다. 높이 차는 원점에서의 수평 거리의 제곱에 비례하므로 world z를 지면 위 높이로 읽을 수 있는 곳은 원점 근처뿐이다.
- 고도 기준(datum). PX4의 `ref_alt`는 AMSL이다. EKF2가 GNSS 표본의 `altitude_msl_m`을 높이로 쓰고, 높이 기준이 GNSS(`EKF2_HGT_REF=1`)일 때 원점 고도를 그 값에서 정한다. 원점 고도는 아직 정해지지 않았을 때 한 번만 정한다. 그 시점에 로컬 수직 위치가 유효하지 않으면 측정값 그대로이고, 유효하면 측정값에서 EKF의 그때 높이 추정값(`_gpos.altitude()`, 위쪽이 양수)을 뺀 값이다. 이 추정값은 원점 고도가 정해지기 전의 값이므로 전역 고도가 아니라 로컬 높이로 읽는다 [추정: `EKF/ekf_helper.cpp` 137-140행이 같은 값에 원점 고도를 더해 전역 고도로 바꾸는 데서 도출]. 측정값은 `altitude_msl_m`에 (GNSS 안테나 위치 - IMU 위치)를 earth NED로 돌린 벡터의 z 성분(아래쪽이 양수)을 더한 것이다(v1.17.0 `src/modules/ekf2/EKF2.cpp` 2452-2459행, 1597행, `EKF/aid_sources/gnss/gnss_height_control.cpp` 63-67행, 140행, `EKF/ekf_helper.cpp` 225-232행). 높이 기준이 기압계(0)이면 기압계 측정값이 원점 고도가 된다(`EKF/aid_sources/barometer/baro_height_control.cpp` 163-168행). `idsim_common::geo`는 `world.origin.alt`와 `ref_alt`를 같은 datum의 값으로 보고 gz-math의 식대로 타원체 고로 다루며 geoid 보정을 하지 않는다. SITL에서는 GZBridge가 gz NavSat의 altitude 한 값을 `altitude_msl_m`과 `altitude_ellipsoid_m`에 똑같이 넣으므로(`GZBridge.cpp` 726행, 780-781행) AMSL과 타원체 고가 같은 수이고 구분이 드러나지 않는다. gz NavSat의 altitude는 센서의 world 위치를 WGS84 타원체 위 높이로 옮긴 값이다. gz는 월드 `<spherical_coordinates>`의 `<elevation>`(`world.origin.alt`에서 온 수)을 원점의 타원체 고로 다루고 geoid 처리를 하지 않는다([소스] sim-base 이미지에 설치된 gz-math 7.7.0 `src/SphericalCoordinates.cc` 521-527행, 578-583행, 601-626행, gz-sim `src/Util.cc` 724-743행, `src/systems/navsat/NavSat.cc` 256-266행. 두 파일은 8.15.0과 8.16.0에서 같다. [실측] 스택 1회, 원점 하나(고도 38), `<noise>`가 없는 x500 navsat sensor, 센서 z 0.227에서 altitude 38.227003340609, gz-math로 계산한 값 38.227003525011). gz는 `<elevation>`에 적은 수를 datum과 무관하게 같은 식으로 다루므로(소스에서 도출. `<elevation>` 값을 바꿔 본 실측은 없다) SITL만으로는 `world.origin.alt`의 datum을 정할 근거가 생기지 않는다. 실제 GNSS에서는 두 값이 그 지점의 geoid 높이만큼 다르므로 `world.origin.alt`와 `ref_alt`의 datum이 다르면 world z가 그만큼 어긋난다. `world.origin.alt`를 어느 datum으로 적는지는 정하지 않았다.
- 기체 로컬 NED의 원점은 월드 원점이 아니라 그 기체의 EKF 원점이다. SITL에서 EKF 원점은 EKF2가 첫 GNSS fix를 받는 순간의 GNSS 위치다(`src/modules/ekf2/EKF/aid_sources/gnss/gps_control.cpp`의 `resetHorizontalPositionToGnss`, 226-239행, 442-445행). 기체가 스폰 지점에 정지한 채 부팅하므로 스폰 지점 근처지만, GNSS 잡음만큼의 오차가 있을 수 있고 그 크기는 측정하지 않았다. 또 이 원점은 월드 `spherical_coordinates`가 첫 fix 전에 적용되어 있어야 의미가 있다. 그래서 변환 입력은 스폰 pose가 아니라 `vehicle_local_position`의 `ref_lat`, `ref_lon`, `ref_alt`로 한다. 비행 중 EKF 원점이 다시 정해지는 조건은 확인하지 않았다.
- PX4로 가는 setpoint는 기체 로컬 NED 위치(m)와 NED yaw(rad)이고, TRACK_ENTITY는 여기에 로컬 NED 속도(m/s)를 더한다(`px4_setpoint.hpp`). ENU 값은 호출자가 `frames`로 바꿔서 넘긴다. 미션의 yaw 입력(`YawSetpoint`)은 ENU yaw이고 `idsim_mission` core가 같은 식으로 NED yaw로 바꾼다(`ros_ws/src/idsim_mission/include/idsim_mission/core/rules.hpp`의 `enu_to_ned_yaw`. core는 ROS 비의존이라 식을 따로 두고 단위 테스트로 덮는다).

## PX4 토픽

고정 상태: 고정.

### 이름 규칙

- 실제 토픽 이름은 `/<기체 네임스페이스>/fmu/{in,out}/<논리 이름>[_v<N>]`이다. 예: `/px4_1/fmu/out/vehicle_status_v1`.
- `_v<N>` 접미사는 px4_msgs 타입의 `MESSAGE_VERSION` 상수에서 파생한다. 상수가 없거나 0이면 접미사가 없다(PX4 `dds_topics.h.em`과 같은 규칙). 접미사는 PX4 태그마다 바뀔 수 있으므로 어디에도 하드코딩하지 않는다.
- C++에서 토픽 이름은 `idsim_common`의 기술자(`idsim_common::px4::topics::*`)로만 얻는다. 기술자는 메시지 타입, 방향, 논리 이름, 발행 허용을 하나로 묶고, 논리 이름에 `_v<N>`을 쓰면 컴파일 오류다. 기술자 목록은 `ros_ws/src/idsim_common/include/idsim_common/detail/px4_topic_list.inc` 하나다. 공개 API는 `px4_io.hpp`의 `topic_name`, `create_subscription`, `create_publisher`다.
- Python(통합 테스트, 스모크)에서는 `tests/support/px4_topic.py`가 같은 규칙으로 이름을 조립한다.
- `tools/ci/lint.sh`의 `px4-api` 검사는 `ros_ws/src`(`idsim_common` 밖의 C++, .py, yaml 파일), 생성기 golden의 params 파일, `tests/sitl/`과 `tests/support/` 아래의 .py, yaml 파일에서 `fmu/in/`, `fmu/out/` 문자열이 생기면 실패한다. 예외는 파일 이름으로만 둔다(`tests/support/px4_topic.py`, `tests/support/test_px4_topic_names.py`). 환경 스모크(`tests/smoke/`)와 `tools/`는 이 검사의 범위 밖이다. 스모크는 `tests/support/px4_topic.py`를 쓰지 않고 토픽을 정규식(`check_px4.py`의 `topic_regex`)으로 찾는다. 스모크의 발행은 lint 대신 `tests/support/test_px4_publishers_pinned.py`가 고정한다("공개 /fmu/in 목록과 허용 절차" 절).
- golden 비교 테스트: `idsim_common`의 `test_topics_golden`(C++)과 `tests/support/test_px4_topic_names.py`(Python)가 기술자 또는 조립 규칙이 만든 이름 집합과 golden `topics.txt`의 집합을 양방향으로 비교한다. golden 디렉터리가 없으면 실패한다. 그래서 PX4 태그를 올려 접미사가 바뀌면 이 테스트가 먼저 실패하고, 소스는 바꾸지 않아도 이름이 따라간다.

### 토픽 표

`tools/to_interface.py`가 `tests/fixtures/px4/v1.17.0/`과 환경 스모크의 원시 산출물에서 만든 표에서 측정 주기 열을 뺀 것이다. 측정 주기는 계약이 아니라 이 표에 넣지 않는다. 토픽 이름은 네임스페이스를 뗀 상대 이름이다. QoS 열은 golden의 발행자 값(reliability, durability, history(depth))이고, /fmu/in 토픽은 golden에 발행자가 없어 "-"다. PX4 쪽 /fmu/in reader의 QoS는 "PX4 토픽 QoS" 절에 있다. 이 표의 토픽 이름은 참고용이며 코드는 이 표가 아니라 기술자로 이름을 얻는다.

| 토픽 | 방향 | 타입 | 발행자 QoS |
| --- | --- | --- | --- |
| `fmu/in/actuator_motors` | ROS 2 -> PX4 | `px4_msgs/msg/ActuatorMotors` | - |
| `fmu/in/actuator_servos` | ROS 2 -> PX4 | `px4_msgs/msg/ActuatorServos` | - |
| `fmu/in/arming_check_reply_v1` | ROS 2 -> PX4 | `px4_msgs/msg/ArmingCheckReply` | - |
| `fmu/in/aux_global_position` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleGlobalPosition` | - |
| `fmu/in/config_control_setpoints` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleControlMode` | - |
| `fmu/in/config_overrides_request` | ROS 2 -> PX4 | `px4_msgs/msg/ConfigOverrides` | - |
| `fmu/in/distance_sensor` | ROS 2 -> PX4 | `px4_msgs/msg/DistanceSensor` | - |
| `fmu/in/fixed_wing_lateral_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/FixedWingLateralSetpoint` | - |
| `fmu/in/fixed_wing_longitudinal_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/FixedWingLongitudinalSetpoint` | - |
| `fmu/in/goto_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/GotoSetpoint` | - |
| `fmu/in/landing_gear` | ROS 2 -> PX4 | `px4_msgs/msg/LandingGear` | - |
| `fmu/in/lateral_control_configuration` | ROS 2 -> PX4 | `px4_msgs/msg/LateralControlConfiguration` | - |
| `fmu/in/longitudinal_control_configuration` | ROS 2 -> PX4 | `px4_msgs/msg/LongitudinalControlConfiguration` | - |
| `fmu/in/manual_control_input` | ROS 2 -> PX4 | `px4_msgs/msg/ManualControlSetpoint` | - |
| `fmu/in/message_format_request` | ROS 2 -> PX4 | `px4_msgs/msg/MessageFormatRequest` | - |
| `fmu/in/mode_completed` | ROS 2 -> PX4 | `px4_msgs/msg/ModeCompleted` | - |
| `fmu/in/obstacle_distance` | ROS 2 -> PX4 | `px4_msgs/msg/ObstacleDistance` | - |
| `fmu/in/offboard_control_mode` | ROS 2 -> PX4 | `px4_msgs/msg/OffboardControlMode` | - |
| `fmu/in/onboard_computer_status` | ROS 2 -> PX4 | `px4_msgs/msg/OnboardComputerStatus` | - |
| `fmu/in/register_ext_component_request` | ROS 2 -> PX4 | `px4_msgs/msg/RegisterExtComponentRequest` | - |
| `fmu/in/rover_attitude_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/RoverAttitudeSetpoint` | - |
| `fmu/in/rover_position_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/RoverPositionSetpoint` | - |
| `fmu/in/rover_rate_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/RoverRateSetpoint` | - |
| `fmu/in/rover_speed_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/RoverSpeedSetpoint` | - |
| `fmu/in/rover_steering_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/RoverSteeringSetpoint` | - |
| `fmu/in/rover_throttle_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/RoverThrottleSetpoint` | - |
| `fmu/in/sensor_optical_flow` | ROS 2 -> PX4 | `px4_msgs/msg/SensorOpticalFlow` | - |
| `fmu/in/telemetry_status` | ROS 2 -> PX4 | `px4_msgs/msg/TelemetryStatus` | - |
| `fmu/in/trajectory_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/TrajectorySetpoint` | - |
| `fmu/in/unregister_ext_component` | ROS 2 -> PX4 | `px4_msgs/msg/UnregisterExtComponent` | - |
| `fmu/in/vehicle_attitude_setpoint_v1` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleAttitudeSetpoint` | - |
| `fmu/in/vehicle_command` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleCommand` | - |
| `fmu/in/vehicle_command_mode_executor` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleCommand` | - |
| `fmu/in/vehicle_mocap_odometry` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleOdometry` | - |
| `fmu/in/vehicle_rates_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleRatesSetpoint` | - |
| `fmu/in/vehicle_thrust_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleThrustSetpoint` | - |
| `fmu/in/vehicle_torque_setpoint` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleTorqueSetpoint` | - |
| `fmu/in/vehicle_visual_odometry` | ROS 2 -> PX4 | `px4_msgs/msg/VehicleOdometry` | - |
| `fmu/out/airspeed_validated_v1` | PX4 -> ROS 2 | `px4_msgs/msg/AirspeedValidated` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/arming_check_request_v1` | PX4 -> ROS 2 | `px4_msgs/msg/ArmingCheckRequest` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/battery_status_v1` | PX4 -> ROS 2 | `px4_msgs/msg/BatteryStatus` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/collision_constraints` | PX4 -> ROS 2 | `px4_msgs/msg/CollisionConstraints` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/estimator_status_flags` | PX4 -> ROS 2 | `px4_msgs/msg/EstimatorStatusFlags` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/failsafe_flags` | PX4 -> ROS 2 | `px4_msgs/msg/FailsafeFlags` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/gimbal_device_attitude_status` | PX4 -> ROS 2 | `px4_msgs/msg/GimbalDeviceAttitudeStatus` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/home_position_v1` | PX4 -> ROS 2 | `px4_msgs/msg/HomePosition` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/manual_control_setpoint` | PX4 -> ROS 2 | `px4_msgs/msg/ManualControlSetpoint` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/message_format_response` | PX4 -> ROS 2 | `px4_msgs/msg/MessageFormatResponse` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/mode_completed` | PX4 -> ROS 2 | `px4_msgs/msg/ModeCompleted` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/position_setpoint_triplet` | PX4 -> ROS 2 | `px4_msgs/msg/PositionSetpointTriplet` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/register_ext_component_reply` | PX4 -> ROS 2 | `px4_msgs/msg/RegisterExtComponentReply` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/sensor_combined` | PX4 -> ROS 2 | `px4_msgs/msg/SensorCombined` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/timesync_status` | PX4 -> ROS 2 | `px4_msgs/msg/TimesyncStatus` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/transponder_report` | PX4 -> ROS 2 | `px4_msgs/msg/TransponderReport` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_attitude` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleAttitude` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_command_ack` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleCommandAck` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_control_mode` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleControlMode` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_global_position` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleGlobalPosition` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_gps_position` | PX4 -> ROS 2 | `px4_msgs/msg/SensorGps` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_land_detected` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleLandDetected` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_local_position_v1` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleLocalPosition` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_odometry` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleOdometry` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vehicle_status_v1` | PX4 -> ROS 2 | `px4_msgs/msg/VehicleStatus` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/vtol_vehicle_status` | PX4 -> ROS 2 | `px4_msgs/msg/VtolVehicleStatus` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |
| `fmu/out/wind` | PX4 -> ROS 2 | `px4_msgs/msg/Wind` | BEST_EFFORT, TRANSIENT_LOCAL, KEEP_LAST(1) |

- 65개다(in 38, out 27). `mode_completed`는 in과 out 양쪽에 있다. 같은 타입을 여러 토픽이 쓰고(`VehicleCommand`, `VehicleOdometry` 등) 논리 이름과 타입 이름이 다른 토픽이 있다(`vehicle_gps_position`은 `SensorGps`). 그래서 타입에서 이름을 만들거나 타입으로 이름을 역조회하지 않는다.
- 측정 주기는 계약이 아니다. 수신 판정은 "T초 안에 1회 이상"이고 주기에 묶지 않는다. 주기 하한 계약은 필요한 토픽에 한해 Phase 3에서 넣는다. 이 표에는 측정 주기 열을 두지 않는다(golden에는 주기가 없고, 주기 참고값은 환경 스모크의 원시 산출물에서만 나온다).

### 공개 /fmu/in 목록과 허용 절차

idsim이 발행할 수 있는 /fmu/in은 셋뿐이다.

| 논리 이름 | 타입 | 발행 주체 | 만드는 함수 |
| --- | --- | --- | --- |
| `offboard_control_mode` | `OffboardControlMode` | 기체별 Mission Executor | `idsim_common::px4::offboard_position_mode` |
| `trajectory_setpoint` | `TrajectorySetpoint` | 기체별 Mission Executor | `idsim_common::px4::position_setpoint` |
| `vehicle_command` | `VehicleCommand` | 기체별 Mission Executor | `idsim_common::VehicleCommandBuilder` |

- 나머지 /fmu/in 35개와 /fmu/out 전부는 `Restricted`이고 공개 API로 발행자를 만들 수 없다(`create_publisher`의 `static_assert`, 음성 컴파일 테스트 `test/compile_fail/`). /fmu/out은 구독만 한다.
- Fleet Manager, Telemetry Collector, 그 밖의 운용 서비스는 /fmu/in에 쓰지 않는다.
- 공개 API 밖에서 /fmu/in에 쓰는 테스트 코드는 둘이다. `tests/support/px4_raw.py`(통합 테스트. 시나리오 T의 `offboard_control_mode`와 비상 정리 전용 `vehicle_command`), `tests/smoke/check_px4.py`(환경 스모크 px4-in 단계의 `--arm`. arm과 disarm의 `vehicle_command`만). 앞의 하나(`px4_raw.py`)는 `fmu/` 문자열이 없어 `px4-api` lint를 예외 없이 통과하고 `tests/support/test_px4_publishers_pinned.py`가 발행자 목록을 고정한다. 둘째는 `px4-api` lint의 범위 밖이다. lint의 문자열 검사는 효과가 없는데, `check_px4.py`가 토픽 이름을 `topic_regex`로 조립해 `fmu/in/` 문자열이 소스에 나오지 않기 때문이다. 대신 `tests/support/test_px4_publishers_pinned.py`가 AST로 다음을 고정한다. 발행자는 `vehicle_command` 하나다. 명령은 ARM_DISARM뿐이고 `param2`(강제)를 쓰지 않는다. source는 254/1이다. `--arm` 가드 아래에서만 발행한다. `tests/smoke`의 다른 스크립트가 발행자나 px4_msgs를 가져오면 테스트가 깨진다.
- `Restricted`를 `Allowed`로 바꾸는 PR에는 다섯 가지가 함께 있어야 한다. (1) `px4_topic_list.inc`의 해당 항목 변경, (2) PX4 인터페이스 owner의 승인, (3) PR 본문에 허용 근거, (4) `test_topics_traits`의 허용 목록 기대 집합 갱신, (5) 이 문서의 공개 /fmu/in 목록 갱신.
- 발행 차단은 실수 방지 수준이며 보안 경계가 아니다. rclcpp를 직접 부르거나 이름 문자열을 직접 쓰는 우회는 `px4-api` lint와 코드 리뷰로만 잡는다. 같은 DDS 도메인의 어떤 참가자도 /fmu/in에 쓸 수 있다.

### PX4 토픽 QoS

reliability와 durability가 계약이다. history와 depth는 계약 밖이다(golden의 `depth=1`은 rmw가 원격 endpoint에 보여 주는 값이다). PX4 쪽 endpoint는 uXRCE-DDS Agent가 PX4 client의 요청으로 만드는 endpoint다.

| 방향 | PX4 쪽 endpoint | idsim 쪽 endpoint | 함수 |
| --- | --- | --- | --- |
| /fmu/out | writer: BEST_EFFORT, TRANSIENT_LOCAL(golden `qos/fmu/out/*.txt` 27개 모두 같다. `src/modules/uxrce_dds_client/utilities.hpp` 78-82행) | reader: BEST_EFFORT, VOLATILE | `px4_out_qos()` |
| /fmu/in | reader: BEST_EFFORT, VOLATILE(`src/modules/uxrce_dds_client/utilities.hpp` 136-137행) | writer: BEST_EFFORT, VOLATILE | `px4_in_qos()` |

- 두 함수는 `ros_ws/src/idsim_common/include/idsim_common/qos.hpp`에 있고 구현 값은 KEEP_LAST 5, liveliness Automatic이다. 이 값은 `rmw_qos_profile_sensor_data`의 reliability, durability와 같다. Python 판정 코드는 `qos_profile_sensor_data`를 쓴다.
- 기본 QoS(RELIABLE) 구독은 PX4의 BEST_EFFORT writer와 맞지 않아 아무것도 받지 못한다. 그래서 `create_subscription`과 `create_publisher`는 options의 `qos_overriding_options`를 비워 `qos_overrides.*` 파라미터로 QoS를 바꾸지 못하게 한다.
- TRANSIENT_LOCAL 구독은 쓰지 않는다. Agent가 늦게 붙은 reader에게 이력을 주지 않음을 실측했다. 구독자는 연결 직후 첫 표본을 기다린다.
- BEST_EFFORT라 /fmu/in 명령은 손실될 수 있다. 명령을 보내는 쪽은 ack 또는 상태 관측으로 확인하고, 확인될 때까지 다시 보낸다. Executor는 확인을 기다리는 명령을 `command_resend_period`(기본 0.5 s, ROS 시각)마다 다시 보낸다(`ros_ws/src/idsim_mission/include/idsim_mission/core/config.hpp`). 한 번만 보내고 확인하지 않는 예외(지상 disarm 1회 등)는 "비행 중 감시" 절에 있다.

## 기체 식별과 네임스페이스

고정 상태: 고정.

기체 식별자는 `config/fleet.yaml`의 기체 번호 N(1-9)과 생성 인자 스택 번호 k(0-9)에서 `tools/gen_compose.py`가 파생해 `artifacts/runs/<실행 id>/stack.json`과 `params/ops-N.yaml`에 적는다. 노드와 테스트는 파생 공식을 다시 계산하지 않고 이 파일들만 읽는다.

| 식별자 | 값 | 어디서 정해지는가 |
| --- | --- | --- |
| PX4 인스턴스 | N | `px4 -d -i N`(`tools/gen_compose.py`) |
| `MAV_SYS_ID` | N + 1 | PX4 rcS가 인스턴스 번호에서 정한다(`ROMFS/px4fmu_common/init.d-posix/rcS` 140행). 생성기는 `stack.json`의 `derived_params`에 기대값만 적고, 스모크가 `pxh param show`로 대조한다 |
| `UXRCE_DDS_KEY` | N + 1 | 위와 같다(rcS 141행) |
| `UXRCE_DDS_DOM_ID` | 20 + k | px4 서비스의 `ROS_DOMAIN_ID` 환경변수를 rcS가 읽는다(rcS 310-315행. 비어 있으면 0이 되어 스택 도메인을 놓친다) |
| `SYS_AUTOSTART` | airframe 번호(지금은 4001) | `PX4_SYS_AUTOSTART`(생성기, `airframe`에서 파생) |
| ROS 네임스페이스 | `/px4_N` | `PX4_UXRCE_DDS_NS=px4_N` |
| `vehicle_id` | `px4_N`(네임스페이스에서 앞의 "/"를 뗀 것) | 생성기가 `stack.json`과 `vehicle.id` param에 싣는다 |
| Gazebo 모델 이름 | `x500_N`(airframe의 시뮬레이터 모델에서 `gz_`를 뗀 것) | 생성기 |
| compose 서비스 | `px4-N`, `ops-N` | 생성기. 프로젝트 이름은 `idsim-k` |
| Executor 노드 | `/px4_N/mission_executor` | 생성기 상수 `EXECUTOR_NODE_NAME`, `stack.json`의 `executor_node` |

- N은 1부터다. PX4 인스턴스 0의 "네임스페이스 없음"은 어디서도 쓰지 않고 네임스페이스를 항상 명시한다.
- `config/fleet.yaml`에는 파생값을 적을 수 없고, 기체별 `px4_params`에도 `MAV_SYS_ID`, `UXRCE_DDS_KEY`, `UXRCE_DDS_DOM_ID`, `UXRCE_DDS_AG_IP`, `SYS_AUTOSTART`를 적을 수 없다(생성기가 거부한다). rcS의 위 행은 `PX4_PARAM_*` 환경변수 적용(rcS 130-136행)보다 뒤라 환경변수로 주어도 덮인다.
- 노드 params는 `vehicle.id`, `vehicle.ns`, `vehicle.sysid` 셋과 `world.origin.lat`, `world.origin.lon`, `world.origin.alt`(double) 셋이고 기본값이 없다. 누락, 타입 불일치, 해석 실패, `vehicle.ns != "/" + vehicle.id`이면 configure가 실패한다(`vehicle_params.hpp`). `world.origin.*`는 비유한이거나 범위 밖(위도 -90-90, 경도 -180-180)이어도 configure가 실패한다(`mission_executor_node.cpp`의 `declare_world_origin`). 생성기가 `ops-N` params에 `world.origin`을 싣는다. 노드는 자기 네임스페이스가 `vehicle.ns`와 같은지도 본다.
- `idsim_common`의 타입은 빈 네임스페이스, "/"만 있는 네임스페이스, 토큰이 여럿인 `vehicle_id`, sysid 0(브로드캐스트)을 만들지 못한다(`vehicle.hpp`의 `VehicleNamespace`, `VehicleId`, `SystemId`). 소비자는 `vehicle_id`의 내용을 해석하지 않는다(N을 뽑거나 sysid를 계산하지 않는다).

sysid 대조 규칙.

- 노드는 받은 `vehicle_status`의 `system_id`가 params의 `vehicle.sysid`와 같고 `component_id`가 1(`MAV_COMP_ID_AUTOPILOT1`)인지 `idsim_common::verify`로 본다. 결과는 `Match`, `SystemIdMismatch`, `ComponentIdMismatch`이고 둘 다 틀리면 `SystemIdMismatch`다.
- `vehicle_status`를 아직 받지 못한 동안은 명령과 발행을 보류한다. 대조가 어긋나면 오류다. Executor에서는 goal의 준비 단계에서 확인하고, 발행 시작 전의 불일치는 NOT_READY, 시작 뒤의 불일치는 REASON_INTERNAL로 끝난다.
- PX4 Commander는 `target_system`이 자기 `MAV_SYS_ID`이거나 0이고 `target_component`가 자기 component id(1)이거나 0인 명령만 처리한다(`src/modules/commander/Commander.cpp` `handle_command` 746-749행). idsim은 0(브로드캐스트)을 보내지 않는다.

## VehicleCommand

고정 상태: 고정.

`idsim_common::VehicleCommandBuilder`(`vehicle_command.hpp`)가 유일한 생성 경로다. 대상(`VehicleIdentity`: 네임스페이스와 sysid)과 송신자(`CommandSource`) 없이는 만들 수 없다.

| 메서드 | command | param |
| --- | --- | --- |
| `arm` | 400 `COMPONENT_ARM_DISARM` | param1 = 1(강제 시동 21196은 두지 않는다) |
| `disarm` | 400 | param1 = 0 |
| `set_mode_offboard` | 176 `DO_SET_MODE` | param1 = 1(custom mode), param2 = 6(OFFBOARD) |
| `set_mode_hold` | 176 | param1 = 1, param2 = 4(AUTO), param3 = 3(AUTO_LOITER) |
| `land` | 21 `NAV_LAND` | param1-3 = 0, param4-7 = NaN(현재 위치와 yaw로 착륙) |
| `rtl` | 20 `NAV_RETURN_TO_LAUNCH` | 모두 0 |

- `DO_SET_MODE`의 custom mode 값(6, 4, 3)은 `px4_custom_mode.h`와 직접 대조하지 않았고, Offboard 진입(시나리오 A)과 Hold 전환(시나리오 D)의 실측이 근거다.
- 고정 필드: `target_system` = 대상 sysid, `target_component` = 1, `from_external` = true, `confirmation` = 0, `timestamp` = `Px4Timestamp`.
- `from_external`을 true로 고정한다. false이면 `COMMAND_LONG` 스트림이 명령을 MAVLink로 재송출한다(`src/modules/mavlink/streams/COMMAND_LONG.hpp` 90-93행. 조건은 `!from_external`, PX4 내부 명령(`VEHICLE_CMD_PX4_INTERNAL_START` 이상)이 아님, 송신자가 대상 autopilot 자신이 아님의 셋이다). idsim의 송신자는 대상 autopilot과 달라 세 번째 조건을 만족하므로 false이면 재송출된다. 또 Commander는 arm에서 `from_external`로 사유를 가른다(`Commander.cpp` 965행 `command_external`과 `command_internal`, 969행 preflight 검사 실행 여부). true가 외부 명령의 정상 경로다.
- 송신자는 `source_system` 1-255, `source_component` 1-999다(1000 이상은 PX4가 mode executor로 분류한다. `Commander.cpp` 1561-1562행, `VehicleCommand.msg`의 `COMPONENT_MODE_EXECUTOR_START`). `source_system`이 대상 sysid와 같으면 빌더를 만들 수 없다(송신자가 대상 autopilot 자신으로 보이는 조합을 막는다).
- 검증 없는 raw 명령은 두지 않는다. 새 명령은 PX4 인터페이스 owner의 승인 뒤 메서드로 더한다.
- ack 매칭: `is_ack_for(ack, cmd)`는 `command`가 같고 ack의 `target_system`, `target_component`가 cmd의 `source_system`, `source_component`인지 본다(PX4는 ack를 송신자에게 돌려준다).
- ack ACCEPTED는 성공이 아니다. ack는 명령을 받아들였다는 뜻이고 전환 결과의 확인이 아니다. ACCEPTED 뒤에 모드 전환이 일어나지 않는 경로는 지상 DISARMED 밖에서는 확인하지 않았다(미확인. 지상 DISARMED에서는 `nav_state`가 사용자 의도를 따른다. "준비 단계" 절). 보수적 동작: 모드 전환 성공은 `vehicle_status.nav_state`로, arm과 disarm은 `arming_state`로 확인하고, ack는 거부를 빨리 아는 데만 쓴다. 예외 하나: 지상 arm 진입의 Offboard 전환은 그 명령의 유효 ack를 `nav_state` 확인에 더해 arm의 조건으로 쓰고, 유효 ack 뒤에는 확인 전이어도 재전송하지 않는다("준비 단계" 절). ACCEPTED 뒤에 전환이 일어나지 않으면 `mode_confirm_timeout`으로 arm 없이 MODE_SWITCH_FAILED로 끝난다.

source 값(노드 params와 테스트 상수. 서로 겹치지 않게 둔다).

| 송신자 | `source_system` | `source_component` |
| --- | --- | --- |
| `idsim_mission` Executor(`command_source.system`, `command_source.component` 기본값) | 254 | 191 |
| SITL 통합 테스트 비상 정리(`tests/support/px4_raw.py`) | 254 | 25 |
| 스모크 `tests/smoke/check_px4.py` | 254 | 1 |

- 254는 어떤 기체 sysid(2-10)와도 같지 않다. 255와 component 190은 흔한 GCS 프로그램(QGroundControl 등)의 기본값이라 쓰지 않는다.

## Offboard setpoint

고정 상태: 고정.

- `offboard_control_mode`는 항상 `position = true`이고 나머지 여섯 flag(velocity, acceleration, attitude, body_rate, thrust_and_torque, direct_actuator)는 false다. 제어는 position setpoint이고, TRACK_ENTITY만 속도를 feedforward로 더한다(아래).
- `trajectory_setpoint`의 `position`(로컬 NED, m)과 `yaw`(NED, rad)는 유한값이고 float 범위 안이어야 한다. `acceleration`, `jerk`, `yawspeed`는 NaN("제어하지 않음")이고 `velocity`는 예외 하나를 빼고 NaN이다. 예외: TRACK_ENTITY 항목 실행 중에 그 tick의 표적 표본이 신선하고 `velocity_valid`가 true이면 `velocity`에 표적 속도(로컬 NED, m/s)를 싣는다("GoToItem과 TrackEntityItem" 절). 이때 속도도 유한하고 float 범위 안이어야 하며, 세 성분 모두 유한이거나 모두 NaN이다(vx, vy 중 한쪽만 유한이면 PX4가 입력을 무효로 본다. [소스] `PositionControl.cpp` 235행). position만 true인 `offboard_control_mode`에서 FlightTaskOffboard가 `trajectory_setpoint.velocity`를 feedforward로 넘기는지는 [소스 미확인]이다. [실측] 시나리오 F2, F4의 ULog에서 `vehicle_local_position_setpoint`의 vx, vy가 1189/1189 유한했고 `trajectory_setpoint.velocity`의 최대는 2.0 m/s였다. `offboard_control_mode`와 `trajectory_setpoint`는 `px4_setpoint.hpp`의 함수로만 만든다. GOTO, TAKEOFF, LOITER, 정리와 종료 단계의 setpoint는 속도를 싣지 않는다.
- yaw는 항상 유한값으로 보낸다. NaN yaw의 Offboard 동작은 미확인이다. 보수적 동작: 보내지 않는다(현재 heading을 유지하려면 현재 yaw를 넣는다).
- 언제 발행하는가(Offboard 진입 준비와 Offboard 동안만)는 "발행 규칙" 절이 정한다.

## SITL 파라미터

고정 상태: 고정.

공통 SITL 파라미터는 `config/px4/sitl_params.env`(`config/fleet.yaml`의 `px4.params_file`) 한 파일이다. 형식은 `PX4_PARAM_<이름>=<값>`이고 compose가 px4 서비스에 `env_file`로 넘긴다. PX4 rcS가 airframe 스크립트보다 먼저 `param set`하고(rcS 130-136행), px4 이미지의 airframe 훅(`<airframe>.post`, `docker/Dockerfile.px4`)이 airframe 뒤에 한 번 더 적용해 이 파일의 값이 최종값이 된다(펌웨어 기본값과 같은 값은 airframe의 `set-default`가 덮어쓰기 때문이다). 실제 적용 값은 환경 스모크가 `pxh param show`로 `stack.json`의 `expected_params`, `derived_params`와 대조한다.

계약으로 고정하는 값(근거는 `config/px4/sitl_params.env`의 항목 주석). 표의 모든 행이 계약이다. 마지막 열은 계약의 범위를 가르지 않고, 실기체로 옮길 때 그 값이 어떤 성격인지만 알린다.

| 파라미터 | 값 | 의미 | 고정하는 이유 | 실기체로 옮길 때 |
| --- | --- | --- | --- | --- |
| `COM_OBL_RC_ACT` | 4 | Offboard 손실 시 Land | 그 자리에서 내려와 착지 뒤 자동 disarm으로 끝난다. Return은 다대에서 경로가 겹칠 수 있고, Hold는 손실이 길어지면 제자리에 남아 미션이 끝나지 않는다. 상태기의 실패 fallback은 이 값과 일치시킨다 | 미션 계약 |
| `COM_OF_LOSS_T` | 1.0 s | Offboard 손실 판정 시간 | 기본값과 같지만 명시한다. 20 Hz 발행에서 연속 20개 손실이다 | 미션 계약 |
| `NAV_DLL_ACT` | 0 | GCS 연결 손실 동작 끔 | airframe 기본은 Return이다. GCS를 붙였다 떼는 것만으로 RTL이 걸리지 않게 한다 | 현장별 |
| `COM_RC_IN_MODE` | 4 | 수동 조종 입력 끔 | 수동 조종 손실 failsafe(`NAV_RCL_ACT`)를 검사하지 않게 해 외부 입력이 붙었다 끊겨도 Offboard 중 failsafe가 걸리지 않는다 | SITL 전용 |
| `COM_DISARM_PRFLT` | -1 | 이륙 전 자동 disarm 끔 | 시동과 이륙 사이 간격이 부하로 길어져도 PX4가 스스로 disarm하지 않는다. 착지 뒤 자동 disarm(`COM_DISARM_LAND`, 기본 2 s)은 그대로다 | SITL 전용 |
| `SDLOG_MODE` | 2 | ULog를 부팅부터 종료까지 | 컨테이너 한 번 실행에 ULog 한 파일. 첫 disarm 뒤 기록도 남는다 | 현장별 |
| `UXRCE_DDS_SYNCT` | 0 | uXRCE-DDS 시간 동기화 끔 | "시간 기준" 절. 1로 바꿀 때의 조건도 그 절에 있다 | SITL 전용 |
| `RTL_TYPE` | 0 | home이나 rally point 가운데 가까운 곳으로 직선 복귀 | 기본값과 같다. idsim은 rally point와 MAVLink 미션을 올리지 않으므로 목적지는 home이다. 2와 4는 MAVLink 미션 경로를 따른다 | 미션 계약 |
| `RTL_CONE_ANG` | 0 | 귀환 고도 원뿔 없음 | 귀환 고도가 `max(현재 고도, home 고도 + RTL_RETURN_ALT)` 하나로 정해진다 | 현장별 |
| `RTL_RETURN_ALT` | 10 m | 귀환 고도(home 위) | SITL 시험 미션의 순항 고도 5 m보다 높은 한 값이다. x500 기본 30 m(펌웨어 기본값은 60 m)는 시험 시간을 늘린다 | 현장별 |
| `RTL_LAND_DELAY` | 0 | 귀환한 뒤 바로 착륙 | 기본값과 같다. 멀티콥터는 home 위에서 바로 착륙한다. -1이면 착륙하지 않아 RTL 항목의 완료 조건이 오지 않는다. 이 경로에서 `RTL_DESCEND_ALT`는 쓰이지 않는다 | 미션 계약 |
| `COM_DISARM_LAND` | 2 s | 착지 뒤 자동 disarm | 기본값과 같지만 LAND와 RTL 항목의 완료와 공중 종료 단계의 지상 판정이 이 값에 기대므로 명시한다 | 미션 계약 |
| `COM_LOW_BAT_ACT` | 2 | 저전압 시 Land | 실패의 fallback이 Land라는 원칙과 맞춘다. SITL 배터리는 50%에서 멈춰 닿지 않는다 | 미션 계약 |
| `EKF2_HGT_REF` | 1 | 높이 기준 GNSS | 기본값과 같다. 높이 기준이 GNSS여야 EKF 원점의 초기 고도 잡음이 도착점에서 상쇄된다. 0(기압계)이면 초기 GNSS 고도 오차가 bias로 남는다 | 미션 계약(좌표 사슬) |
| `IMU_GYRO_CAL_EN` | 0 | 정지 상태 gyro bias 온라인 보정 모듈을 시작하지 않음 | SITL에서 이 모듈이 있으면 arm과 disarm을 반복할 때 `battery_status` 등의 발행이 멈춰 이후 arm이 거부된 일이 있다(실측. 원인은 추정). SITL 센서는 Gazebo에서 오므로 보정이 없어도 EKF가 bias를 추정한다. 시뮬레이션 환경 때문에 둔 값이고 실기체의 값은 정하지 않았다(PX4 기본값은 1) | SITL 전용 |
| `EKF2_GPS_DELAY` | 0 ms | GNSS 지연 보상 없음 | gz 경로의 GPS 표본 시각이 수신 시각이라 실제 지연이 약 0이다. 기본값 110 ms를 두면 EKF 위치가 진행 방향으로 앞서 GOTO 도달 판정 반경의 여유를 깎는다. SITL 전용이고 실기체에서는 수신기의 실제 지연이다 | SITL 전용 |

- "실기체로 옮길 때" 열. "SITL 전용"은 시뮬레이션 환경 때문에 둔 값이고 실기체의 값은 정하지 않았다. "미션 계약"은 Executor의 상태기와 판정이 기대는 값이라 실기체에서도 같은 동작이 필요하다. "현장별"은 실기체에서는 운용 환경마다 정할 값이고 표의 값은 SITL 시험용이다. `EKF2_HGT_REF`는 좌표 사슬("좌표계" 절)이 높이 기준 GNSS에 기대므로 미션 계약이지만, 실기체의 높이 기준 설정과 충돌할 수 있다. 이 열은 실기체 파라미터의 결정이 아니고, "SITL 전용"과 "현장별"인 행에 Executor의 동작이 기대지 않는다는 뜻도 아니다(예: "끝난 뒤 기체 상태"의 DISARM_FAILED 행은 `COM_DISARM_PRFLT=-1`에, "포트" 절의 GCS 입력 서술은 `COM_RC_IN_MODE=4`에 기댄다). 행마다 Executor가 그 값에 기대는지는 대조하지 않았으므로(미확인) 실기체 파라미터를 정할 때 행마다 다시 본다. 보수적 동작: 시뮬레이션에서는 표 전체를 계약으로 둔다.
- `NAV_DLL_ACT` 값 0은 `Disabled`다. [소스] PX4 v1.17.0 `src/modules/commander/commander_params.c` 581-598행의 파라미터 정의가 값 0을 `Disabled`로 적는다. `src/modules/commander/failsafe/failsafe.h` 113-120행의 enum `gcs_connection_loss_failsafe_mode`는 `Disabled = 0`이다. `failsafe.cpp` 515행은 파라미터 값이 이 `Disabled`와 다르고 `COM_DLL_EXCEPT` 예외가 없을 때(`!dll_loss_ignored`)만 GCS 연결 손실 failsafe를 건다. 그래서 0이면 515행 failsafe는 걸리지 않는다. 같은 파일 532-538행에는 다른 경로가 있다. `COM_RC_IN_MODE`가 4이거나 AUTO_MISSION에서 RC 손실을 무시하는 예외(`rc_loss_ignored_mission`)가 있고, `NAV_DLL_ACT`가 `Disabled`이면서 사용자 의도 모드가 AUTO_MISSION이고 `mission_finished`이면 GCS 연결 손실에 RTL을 건다. idsim은 `COM_RC_IN_MODE` 4와 `NAV_DLL_ACT` 0을 두어 앞의 두 조건을 채우지만 이 경로는 AUTO_MISSION 전용이고 idsim은 AUTO_MISSION을 요청하지 않으므로 걸리지 않는다. 외부 GCS가 AUTO_MISSION으로 바꾼 경우는 확인하지 않았다(미확인). 보수적 동작: 판정과 CI에 외부 GCS를 쓰지 않는다. AUTO_MISSION을 쓰는 경로를 더하면 이 항목을 다시 본다.
- `COM_FAIL_ACT_T`는 계약 표에 넣지 않고 PX4 기본값(v1.17.0에서 5 s)을 둔다. Offboard 손실은 이 지연을 거치지 않고 바로 Land다. 지연이 끼는 것은 Auto 조치(저전압 Land 등)이고 그 동안 기체는 failsafe Hold(`failsafe` true, AUTO_LOITER)다. Executor는 그 표본을 비행 중 감시 순위 6으로 끝낸다.
- 기체별 `px4_params`는 공통 파일 값을 덮을 수 있고 생성기는 경고만 낸다. 위 표의 파라미터를 기체별로 덮으면 그 기체는 이 계약 밖이다.
- `PX4_SIM_SPEED_FACTOR`는 주지 않는다(주면 rcS 197-210행이 `COM_OF_LOSS_T` 등 손실 timeout을 덮어쓴다). 배속은 Phase 3에서 정한다.
- `COM_RC_IN_MODE=4`의 영향: GCS의 수동 모드 비행과 가상 조이스틱을 쓸 수 없다. 수동 계열 모드(Position, Altitude, Manual) 진입이 가능한지와 부팅 직후의 기본 모드는 확인하지 않았다(미확인). 보수적 동작: idsim은 수동 계열 모드를 요청하지 않고, Executor는 부팅 모드에 기대지 않고 arm 전에 Offboard를 요청한다.
- 생성기가 px4 서비스 환경에 넣는 값(파라미터 파일 밖): `PX4_SYS_AUTOSTART`, `PX4_SIM_MODEL`, `PX4_GZ_WORLD`, `PX4_GZ_MODELS`, `PX4_GZ_MODEL_POSE`, `PX4_UXRCE_DDS_NS`, `PX4_UXRCE_DDS_PORT`, `ROS_DOMAIN_ID`, `IDSIM_MAVLINK_OFFSET`, `GZ_PARTITION`, `GZ_IP`, `HOME=/tmp`, 기체별 `px4_params`의 `PX4_PARAM_<이름>`, 그리고 변형에 따라 하나: standalone 변형(Gazebo가 `gazebo` 서비스에 있다)은 `PX4_GZ_STANDALONE=1`, embedded 변형(PX4가 Gazebo를 직접 띄운다. 진단용)은 `HEADLESS=1`(`tools/gen_compose.py`).
- px4 서비스에는 `PX4_HOME_*`를 주지 않는다. 월드 원점은 생성 스크립트가 `world.origin`으로 만든 월드 SDF의 `<spherical_coordinates>`로만 들어간다. gz 경로에서 `PX4_HOME_*`의 소비자는 `px4-rc.gzsim`의 원점 호출뿐이지만 SIH 경로 `px4-rc.sihsim`도 이 변수를 읽는다. SIH 변형을 더할 때는 원점의 출처가 둘이 되지 않도록 `PX4_HOME_*`와 `world.origin`의 관계를 다시 정한다. 지금 SIH 변형은 없다(생성기 단위 테스트 `tests/tools/test_gen_compose.py`가 `PX4_HOME_*`의 부재를 단정한다).

## 포트

고정 상태: 고정.

스택 번호 k(0-9)와 기체 번호 N(1-9)에서 파생한다. 식의 정본은 `tools/gen_compose.py`의 상수이고, 실행 시점의 값은 `stack.json`에 있다. 모든 컨테이너가 `network_mode: host`라 스택은 아래 값으로만 갈린다.

| 용도 | 프로토콜 | 식 | k = 0, N = 1 | 정해지는 곳 |
| --- | --- | --- | --- | --- |
| ROS 2 도메인 | DDS | `ROS_DOMAIN_ID` = 20 + k | 20 | `tools/gen_compose.py` |
| DDS 포트 구간 | RTPS UDP | 7400 + 250 x (20 + k) 부터 250개. 실사용 끝은 참가자 인덱스 상한 50에서 + 11 + 2 x 50 | 12400-12649(실사용 12511까지) | `tools/gen_compose.py`, `config/cyclonedds.xml` |
| uXRCE-DDS Agent | UDP | 8888 + k(`PX4_UXRCE_DDS_PORT`와 같다) | 8888 | `tools/gen_compose.py` |
| gz-transport | - | `GZ_PARTITION` = `idsim-k`, `GZ_IP` = 127.0.0.1 | `idsim-0` | `tools/gen_compose.py` |
| MAVLink GCS(원격, 외부 GCS가 듣는다) | UDP | 14550 + 1000k(스택 안 모든 기체 공통) | 14550 | `docker/px4/px4-rc.mavlink` |
| MAVLink GCS(PX4 로컬) | UDP | 18570 + 1000k + N | 18571 | `docker/px4/px4-rc.mavlink` |
| MAVLink 온보드 API(원격) | UDP | 14540 + 1000k + N | 14541 | `docker/px4/px4-rc.mavlink` |
| MAVLink 온보드 API(PX4 로컬) | UDP | 14580 + 1000k + N | 14581 | `docker/px4/px4-rc.mavlink` |
| foxglove(`viz` 프로필) | WebSocket | 127.0.0.1:8765 + k | 8765 | `tools/gen_compose.py` |
| lichtblick(`viz` 프로필) | HTTP | 127.0.0.1:18080 + k | 18080 | `tools/gen_compose.py` |

- MAVLink 오프셋 1000k는 생성기가 `IDSIM_MAVLINK_OFFSET`으로 넘기고 idsim용 `px4-rc.mavlink`(px4 이미지가 PATH 맨 앞에 둔다)가 더한다. 오프셋을 뺀 값은 상류 파일의 포트와 같다. 오프셋은 0 또는 9000 이하의 앞자리 0 없는 정수만 받고, N > 9이면 PX4 기동이 실패한다. 상류 파일과 달리 payload와 gimbal 링크는 열지 않는다.
- 생성기는 k 0-9, N 1-9를 모두 동시에 올린다고 보고 위 구간이 서로 겹치지 않으며 임시 포트 범위(32768 이상)에 들어가지 않음을 단정한다(`check_port_plan`). CycloneDDS의 `MaxAutoParticipantIndex`가 64를 넘으면 DDS 포트가 이웃 스택의 MAVLink 포트와 겹치므로 생성을 거부한다(`config/cyclonedds.xml` 주석).
- 온보드 API 포트(14540 + 1000k + N)는 지금 쓰는 주체가 없다. idsim의 명령 경로는 uXRCE-DDS다.
- SIH 표시용 MAVLink 링크(`PX4_SIMULATOR=sihsim`일 때 19450 + N, 19410 + N)에는 오프셋이 없다. 지금 SIH 변형이 없어 열리지 않는다.
- 환경 스모크는 px4 로그에 MAVLink `bind failed`가 없음을 판정한다. bind에 실패한 PX4의 동작은 미확인이다. 보수적 동작: 스모크 실패로 본다.

외부 GCS.

- 한 스택의 모든 기체가 같은 GCS 포트로 보내므로 GCS 하나가 그 스택의 N대를 `MAV_SYS_ID`로 구분해 본다.
- `MAV_SYS_ID`는 스택 간에 같다(스택 k와 무관하게 N + 1). 그래서 GCS 하나는 한 번에 한 스택만 본다.
- GCS 포트는 양방향이라 PX4가 GCS의 arm, 모드 전환, 파라미터 쓰기를 받는다. 수동 조종 입력(가상 조이스틱 등)은 `COM_RC_IN_MODE=4`로 받지 않는다. 수동 계열 모드 진입은 위 `COM_RC_IN_MODE` 항목을 본다.
- GCS는 판정과 CI에 쓰지 않는다. GCS에서 보낸 모드 전환이나 disarm은 Executor에게 외부 명령으로 보인다.

## 미션 정의: Mission, MissionItem, YawSetpoint, TakeoffItem, LoiterItem

고정 상태: 고정.

미션은 항목의 목록이고, 항목은 `type`과 그 type의 서브메시지 하나로 이뤄진다.

- `Mission.mission_id`: `mission_id` 규칙의 문자열. 발급 주체는 지금은 YAML 로더, Phase 3에서는 Fleet이다. `Mission.items`: 1개 이상이고 순서대로 실행한다.
- `MissionItem.type`: `TYPE_*`. 0은 무효다. `MissionItem.timeout`: 이 항목의 제한 시간(ROS 시각). 0보다 크다. 넘기면 ITEM_TIMEOUT이다. 기준 시각은 항목이 시작된 시각이다(첫 항목의 시작 시각은 "준비 단계" 절의 표가 정하고, 그 뒤의 항목은 앞 항목이 완료된 tick에 시작한다).
- 서브메시지는 type에 맞는 하나만 채우고 나머지는 기본값이어야 한다. RTL과 LAND는 서브메시지가 없다.
- 항목은 두 부류다. setpoint 항목(TAKEOFF, GOTO, TRACK_ENTITY, LOITER)은 Offboard setpoint로 처리하고, 모드 명령 항목(RTL, LAND)은 PX4 고유 모드로 전환한다. 이 구분은 필드로 두지 않고 type에서 파생한다. 모든 `TYPE_*`가 정확히 한 부류에 속한다는 것을 `idsim_mission` 단위 테스트가 단정한다.
- 모든 값은 명시적이다. "0이면 기본값" 규칙은 없다. 기본값은 미션을 만드는 쪽(YAML 로더)이 채운다. 표적 신선도 임계, setpoint 주기 같은 안전 값은 메시지가 아니라 노드 파라미터다.
- 항목 순서 규칙: TAKEOFF는 첫 항목에만 온다. LAND와 RTL은 마지막 항목에만 온다. 그래서 모드 명령 항목으로 시작하는 미션은 `[LAND]`와 `[RTL]` 한 항목뿐이고, 모드 명령 항목 뒤에 setpoint 항목이 오지 않는다(미션 중간의 Offboard 재진입은 없다). 반복 비행은 미션 둘로 보낸다(`[TAKEOFF, ..., LAND]` 다음 `[TAKEOFF, ..., LAND]`). goal 경계가 소비자에게 지상 DISARMED 확인 지점을 준다.
- 좌표는 world ENU 하나다. 미션은 기체에 묶이지 않으므로 재배분 때 다시 쓰지 않는다.

| 정의 | 필드 | 의미 |
| --- | --- | --- |
| `YawSetpoint` | `mode` | `MODE_KEEP`(1): 항목의 기준 yaw를 유지한다(기준 yaw는 직전 setpoint의 yaw이고, 직전 setpoint가 없으면 발행을 시작할 때 읽은 heading이다. 첫 항목인 TAKEOFF와 공중 Offboard 진입의 첫 항목이 그 경우다). `MODE_FIXED`(2): `yaw_rad`로. 0은 무효 |
| `YawSetpoint` | `yaw_rad` | world ENU yaw, `[-pi, pi)`. `MODE_FIXED`일 때만 쓰고 아니면 0이어야 한다 |
| `TakeoffItem` | `height_m` | 기준 위치에서 올라갈 상대 높이(m). 0보다 크다. 첫 항목인 TAKEOFF의 기준 위치는 준비 단계에서 setpoint 발행을 시작할 때(arm 전, 지상) 읽은 위치다. TAKEOFF는 첫 항목에만 온다 |
| `TakeoffItem` | `acceptance_m` | 수직 허용 오차(m). 0보다 크다 |
| `TakeoffItem` | `yaw` | 상승 중의 yaw |
| `LoiterItem` | `duration` | 항목 시작 때의 setpoint를 유지할 시간(ROS 시각). 0보다 크고 그 항목의 `timeout`보다 짧다 |

항목의 의미.

| 항목 | 시작 조건 | 동작 | 완료 | feedback phase |
| --- | --- | --- | --- | --- |
| TAKEOFF(첫 항목) | 지상(`landed` true)이고 DISARMED. 아니면 PRECONDITION_FAILED | 준비 단계에서 setpoint 발행을 시작할 때(arm 전, 지상) 읽은 위치가 기준 위치다. 목표점은 그 위치 위 `height_m`이고 처음부터 목표점을 보낸다. `MODE_KEEP`의 yaw는 그때의 heading이다. 비행제어의 자동 이륙 모드가 아니라 Offboard position setpoint로 상승한다. 상승 속도는 비행제어 파라미터가 제한한다 | 고도 추정이 유효하고 목표 고도와의 차가 `acceptance_m`보다 작다 | EXECUTING |
| LOITER | 앞 항목 완료. 첫 항목이면 공중 Offboard 진입이 끝난 때 | 직전 setpoint를 Offboard로 유지한다(첫 항목이면 진입 setpoint). 비행제어의 Hold 모드가 아니다 | 항목 시작부터 ROS 시각으로 `duration` 경과 | EXECUTING |
| GOTO | 앞 항목 완료. 첫 항목이면 공중 Offboard 진입이 끝난 때 | `position`(world ENU)을 로컬 NED로 바꿔 Offboard position setpoint로 보낸다("GoToItem과 TrackEntityItem" 절) | 서로 다른 `vehicle_local_position` 표본 3개 연속에서 위치가 유효하고 3차원 거리가 `acceptance_radius_m`보다 작다 | EXECUTING |
| TRACK_ENTITY | 앞 항목 완료. 첫 항목이면 공중 Offboard 진입이 끝난 때 | 표적 위치에 `offset`을 더한 점을 매 tick 로컬 NED로 바꿔 보내고, 표적 표본이 신선하고 속도가 유효하면 표적 속도를 feedforward로 싣는다 | GOTO와 같은 거리 조건. 그 tick의 표적 표본이 신선할 때만 센다 | EXECUTING |
| LAND | 앞 항목 완료, 또는 `[LAND]` 한 항목 미션이면 준비 단계 끝 | Land 명령(NAV_LAND)을 보내 비행제어의 Land 모드로 전환한다("모드 명령 항목" 절) | 지상 판정 뒤 DISARMED 확인까지(자동 disarm을 기다린다) | WAITING_MODE |
| RTL | 앞 항목 완료, 또는 `[RTL]` 한 항목 미션이면 준비 단계 끝 | RTL 명령(NAV_RETURN_TO_LAUNCH)을 보내 비행제어의 RTL 모드로 전환한다. 귀환과 착륙은 비행제어가 하고 목적지는 home이다("모드 명령 항목" 절) | 지상 판정 뒤 DISARMED 확인까지(자동 disarm을 기다린다) | WAITING_MODE |

- `MissionItem.TYPE_LOITER`(Offboard에서 setpoint 유지)와 `VehicleState.MODE_HOLD`(비행제어의 Hold 모드)는 다른 것이다. 취소가 만드는 상태는 뒤의 것이다.
- GOTO와 TRACK_ENTITY의 상세는 "GoToItem과 TrackEntityItem" 절에, LAND와 RTL의 상세는 "모드 명령 항목" 절에 있다.

미션 검증(INVALID_MISSION).

- 계약: 항목 1개 이상, `type`이 `TYPE_*` 가운데 하나, `timeout` > 0, 쓰지 않는 서브메시지는 기본값, 서브메시지 값의 범위(`height_m` > 0, `acceptance_m` > 0, GOTO와 TRACK_ENTITY의 `acceptance_radius_m` > 0, TRACK_ENTITY의 `target_id` 형식(`^[a-z][a-z0-9_]{0,31}$`. "이름과 식별자" 표)과 0 벡터가 아닌 `offset`, `duration` > 0이고 `timeout`보다 짧다, `YawSetpoint.mode`가 유효, `MODE_KEEP`이면 `yaw_rad` 0, `MODE_FIXED`이면 `yaw_rad`가 `[-pi, pi)`, 모든 실수가 유한), 좌표 상한(GOTO `position`과 TRACK_ENTITY `offset`의 각 성분 절댓값이 `kMaxContractCoordinateM` 1e5 m 이하. 경계 포함), 항목 순서 규칙, `mission_id` 규칙. `builtin_interfaces/Duration`의 `nanosec`은 1e9보다 작아야 한다.
- 고도는 검증하지 않는다. Executor는 지형을 모르므로 world z를 지면 높이로 검사하지 않고, 항목의 높이에 상한과 하한이 없다(TAKEOFF `height_m`은 양수, GOTO `position`과 `offset`의 z는 좌표 상한만). TAKEOFF `height_m`이 유한하지만 float32 범위 밖이면 지상 DISARMED에서 setpoint가 나가지 않아 준비 단계의 MODE_SWITCH_FAILED(arm 전)로 끝난다.

## ExecuteMission

고정 상태: 고정.

action `/<vehicle_id>/execute_mission`. 기체마다 Mission Executor 하나가 서버다. 성공, 중단, 취소의 정본은 action의 GoalStatus와 result이고, `MissionEvent`는 그 사본이다.

| 부분 | 필드 | 의미 |
| --- | --- | --- |
| goal | `vehicle_id` | 이 goal을 실행할 기체. 받는 쪽은 자기 `vehicle_id`와 문자열로 대조한다 |
| goal | `mission` | 실행할 미션 |
| result | `reason` | `REASON_*`("GoalStatus와 reason" 절) |
| result | `items_completed` | 완료한 항목 수 |
| result | `last_item_index` | 끝날 때 실행 중이던 항목(0부터). 항목을 시작하기 전에 끝났으면 0. 공중 종료 단계에서 끝났으면 마지막 항목 |
| result | `detail` | 사람이 읽는 설명. 판정에 쓰지 않는다 |
| feedback | `stamp` | 그 feedback을 만든 tick의 입력 시각(ROS 시각. "feedback" 절) |
| feedback | `item_index`, `item_count`, `item_type` | 실행 중인 항목의 번호(0부터), 미션의 항목 수, 그 항목의 `MissionItem.TYPE_*` |
| feedback | `phase` | `PHASE_*`("feedback" 절) |
| feedback | `distance_valid`, `distance_remaining_m` | TAKEOFF는 목표 고도까지 남은 높이(m). GOTO와 TRACK_ENTITY는 setpoint 점까지의 거리. 그 밖에는(공중 종료 단계 포함) `distance_valid` false |

`last_item_index`와 `items_completed`가 둘 다 0이면 "첫 항목 실행 중에 끝남"과 "항목을 시작하기 전에 끝남"을 가르지 않는다. 가르는 필드는 두지 않는다. 소비자의 다음 동작은 `reason`으로 갈리고, 항목 시작 전의 종료는 `reason`(NOT_READY, PRECONDITION_FAILED, ARM_REJECTED 등)과 마지막 feedback의 `PHASE_PREPARING`으로 읽힌다.

### 용어

- 공중과 지상: 이 절의 "공중"은 PX4의 착륙 판정 `vehicle_land_detected.landed`가 false, "지상"은 true인 것이다. 기체의 높이가 아니다. Offboard position setpoint나 Hold 중에는 이륙 ramp가 시작된 뒤 기체가 땅에 닿아 있어도 `landed`가 false로 남는다. 분기는 이 뜻으로 동작한다(땅에 닿은 채 `landed` false인 기체에도 공중 분기의 Hold는 받아들여진다).
- 발행: Executor가 20 Hz로 `offboard_control_mode`(position만 true)와 `trajectory_setpoint`를 내는 것.
- 명령: Executor가 `vehicle_command`로 보내는 Offboard 전환, arm, disarm, Hold 전환, Land(NAV_LAND), RTL(NAV_RETURN_TO_LAUNCH). disarm은 모두 강제가 아닌 disarm이고 강제 disarm은 어디에서도 쓰지 않는다. 강제가 아닌 disarm은 PX4가 착륙 판정(`landed` 또는 `maybe_landed`)일 때만 받아들이므로 떠 있는 기체를 끄지 않는다. 확인을 기다리는 명령은 `command_resend_period`마다 재전송하고, 한 번에 하나만 기다린다. 성공의 판정은 ack가 아니라 `vehicle_status`(`nav_state`, `arming_state`)이고 ack는 거부를 빨리 아는 데 쓴다. ack를 진행 조건에 쓰는 곳은 지상 arm 진입의 Offboard 전환 하나다("준비 단계" 절). `/fmu/in`의 명령과 `/fmu/out`의 ack는 best-effort라 하나가 유실될 수 있으므로 명령 하나나 ack 하나의 유실만으로 goal이 실패하지 않는다. 결과가 정해지기 전의 명령은 효과를 관측할 때까지 또는 기한까지 재전송하고, 결과가 이미 정해진 종료 tick의 1회 명령(식별 불일치와 감시 행의 지상 disarm, 정리의 상한에서 보내는 NAV_LAND와 disarm)은 재전송하지 않고 `detail`에 확인하지 못했음을 적는다. 주기 표본(`vehicle_status`)의 유실은 timeout 여유로 견딘다.
- N회 연속 확인: 서로 다른 `vehicle_status` 표본 3개가 연달아 조건을 만족하는 것. 직전 표본보다 timestamp가 크지 않은 표본은 건너뛴다. 확인은 OFFBOARD, ARMED, Hold, Land 모드(AUTO_LAND), RTL 모드(AUTO_RTL), DISARMED에 쓴다.
- 만료: 기준 시각부터의 ROS 시각 경과가 그 값 이상(`>=`)인 것.
- 정리: 취소, setpoint 항목의 ITEM_TIMEOUT과 TARGET_LOST, 준비 단계의 실패, RTL 항목의 실패 뒤에 기체를 정해진 상태로 두려는 절차("취소" 절, "정리" 절). 공중 종료 단계는 같은 장치를 쓰지만 결과 표가 따로다("공중에서 끝나는 미션" 절).
- 시간 값(timeout, 확인 기한, 상한)은 모두 ROS 시각이다. 이름 붙은 값(`ready_timeout`, `mode_confirm_timeout` 등)은 노드 파라미터이고 기본값은 "참고: 노드 파라미터" 절에 있다. 값은 계약이 아니고, 어느 값으로 어느 분기가 끝나는지가 계약이다.

### 수락 정책

- Executor는 판단할 수 있는 goal을 모두 받아들이고, 받을 수 없으면 즉시 ABORTED로 끝내며 `reason`에 이유를 싣는다. 거절(reject)은 쓰지 않는다. ROS 2 action의 거절은 이유를 실을 수 없고, 소비자의 다음 동작이 이유로 갈리기 때문이다(BUSY는 다른 기체에 재시도, INVALID_MISSION은 미션 실패, VEHICLE_ID_MISMATCH는 설정 오류).
- goal과 Executor 자신의 상태만으로 판정되는 것은 접수 즉시 이 순서로 본다: VEHICLE_ID_MISMATCH -> INVALID_MISSION -> BUSY. 틀린 기체로 온 goal에 BUSY를 주면 소비자가 다른 기체에 재시도해 설정 오류를 덮으므로 대조가 먼저다.
- 실행 중인 goal은 선점하지 않는다. 두 번째 goal은 BUSY로 끝나고 첫 goal에 영향이 없다.
- 즉시 끝나는 셋(VEHICLE_ID_MISMATCH, INVALID_MISSION, BUSY)은 feedback이 0건이다. PX4 상태에 달린 판정(수신, 식별 대조, EKF 준비)은 즉시 하지 않고 준비 단계에서 기다리므로, NOT_READY 앞에는 `PHASE_PREPARING` feedback이 나갈 수 있다. 소비자는 feedback 수신을 수락 확인으로 쓰지 않는다. 수락의 확인은 goal 응답(accepted)이다.
- Executor가 종료(lifecycle shutdown) 뒤에 받은 goal은 즉시 ABORTED, REASON_INTERNAL로 끝난다(feedback 0건).
- 이 즉시 판정은 기체에 setpoint도 명령도 보내지 않는다.
- goal 응답이 없거나 action server가 없으면(Executor 미기동, 그 기체의 운용 컨테이너 종료, 응답 지연) 그 goal이 기체에 무엇을 보냈는지 소비자는 알 수 없다. goal을 보낸 직후 응답만 끊긴 경우 Executor가 이미 받았을 수 있다. 소비자는 이 기체의 상태를 `vehicle_status`와 `landed`(Phase 2부터는 `VehicleState`)로 확인한 뒤에만 다음 goal을 보낸다. 수락 뒤 result가 끝내 오지 않는 goal(실행 중 Executor 종료 등)도 같다. 응답 대기 시간은 소비자가 정한다.

### 준비 단계

준비 단계는 미션마다 한 번 돈다. 진입 방식은 첫 항목의 type에서 정해진다. 이 구간의 feedback phase는 `PHASE_PREPARING`이다. `ready_timeout`은 goal 접수 시각부터 수신, 식별, EKF 준비 대기를 덮는다.

| 진입 방식 | 첫 항목 | 시작 조건 | 준비 | 첫 항목의 시작 시각 |
| --- | --- | --- | --- | --- |
| 지상 arm 진입 | TAKEOFF | 지상이고 DISARMED | 아래 순서 표 전체 | arm 확인 |
| 공중 Offboard 진입 | GOTO, TRACK_ENTITY, LOITER | ARMED이고 공중이며 `nav_state`와 `nav_state_user_intention`이 AUTO_LOITER이고 `failsafe`가 false | 수신과 식별, 시작 조건, EKF 준비(위치와 heading이 유한), 발행 시작(진입 setpoint), 신호 확인, Offboard 전환. arm 명령을 보내지 않는다 | OFFBOARD 3회 연속 확인 |
| 모드 명령 진입 | LAND, RTL | ARMED이고 공중 | 수신과 식별, 시작 조건, EKF 준비. Offboard 전환, arm, 발행을 하지 않는다 | 준비 끝 |

지상 arm 진입의 순서.

| 순서 | 내용 | 실패 |
| --- | --- | --- |
| 수신과 식별 | `vehicle_status`, `vehicle_land_detected`, `vehicle_local_position`, `failsafe_flags`를 받고, `vehicle_status`가 신선하며(마지막 수신이 `link_timeout` 안), 식별 대조(네임스페이스와 sysid)가 맞는다 | 식별 불일치가 확정되면 그 자리에서, 아니면 `ready_timeout`에 NOT_READY |
| 시작 조건 | 지상이고 DISARMED. EKF 준비를 기다리는 동안에도 다시 본다 | PRECONDITION_FAILED |
| EKF 준비 | `failsafe_flags`의 local position, local altitude, global position, home position 무효 flag가 모두 false이고 위치 값이 유한하다(`MODE_KEEP`이면 heading도 유한하다) | `ready_timeout`에 NOT_READY |
| 발행 시작 | 기준 위치와 heading을 읽고 TAKEOFF 목표점으로 발행을 시작한다 | - |
| 신호 확인 | 발행 10회 이상이고 PX4가 offboard 신호를 잃지 않았다 | `offboard_signal_timeout`에 MODE_SWITCH_FAILED |
| Offboard 전환 | Offboard 전환 명령(유효 ack가 없는 동안 재전송). OFFBOARD 3회 연속 확인과, 마지막 전송 뒤에 온 ack(거부가 아님) | 거부 ack, `mode_confirm_timeout`(이 단계에 들어간 때부터), 확인한 OFFBOARD에서의 이탈에 MODE_SWITCH_FAILED |
| arm | arm 명령. ARMED를 처음 관측하면 재전송을 멈춘다. ARMED이고 OFFBOARD인 표본 3회 연속 확인 | ARMED를 처음 관측하기 전: `arm_timeout`(arm을 처음 보낸 시각부터) 또는 TEMPORARILY_REJECTED가 아닌 거부 ack에 ARM_REJECTED. 처음 관측한 뒤: 그 시각부터 `mode_confirm_timeout` 안에 확인되지 않으면 ARM_REJECTED. 그 사이의 이상은 "비행 중 감시"가 끝낸다 |

- Offboard 전환이 먼저이고 arm이 나중이다. PX4는 arm 때 현재 모드에 신호가 없으면 거부하므로, arm이 받아들여졌다는 것이 Offboard가 돌 수 있다는 뜻이다.
- arm의 순서(불변식): arm은 마지막 Offboard 전환 명령을 보낸 tick보다 뒤의 tick에 받은 그 명령의 ack(거부가 아닌 것. 이하 유효 ack)가 있고 OFFBOARD 3회 연속 확인이 된 tick에만 보낸다. PX4 command queue에서 arm 앞에 이 goal이 보낸 명령이 남지 않게 하려는 것이고, tick 주기가 처리 시간보다 길다는 시간 여유가 아니라 순서로 지킨다("시간 기준" 절). 전환 명령은 유효 ack가 없는 동안 `command_resend_period`마다 재전송하고 유효 ack가 있으면 확인 전이어도 재전송하지 않는다. 재전송하면 마지막 전송 tick이 바뀌므로 그 뒤의 ack를 다시 기다린다. OFFBOARD 3회 확인은 확인한 tick에 고정되어 이후 계수가 0으로 돌아가도 다시 세지 않는다. 확인 뒤 유효 ack를 기다리는 구간(대기 구간)에서 `arm_sent`는 false이고 phase는 `PHASE_PREPARING`이다. [실측] 보통의 실행에서는 ack가 확인보다 먼저 와 있어 대기 구간이 0 tick이다.
- 대기 구간의 사건은 모두 arm을 보내지 않은 준비 단계의 사건이다. 같은 tick에 겹치면 거부 ack, `mode_confirm_timeout`, 이탈이 arm보다 먼저다.

| 사건 | 결과 |
| --- | --- |
| 유효 ack | arm을 보내고 arm 단계로 간다 |
| 거부 ack | arm 없이 MODE_SWITCH_FAILED(준비 단계). DISARMED이고 arm을 보내지 않았으므로 정리할 것이 없다 |
| 이탈: 식별이 맞고 timestamp가 확인에 쓴 마지막 OFFBOARD 표본보다 큰 OFFBOARD 아닌 표본 하나 | arm 없이 MODE_SWITCH_FAILED(준비 단계). 재전송도 멈춘다 |
| `mode_confirm_timeout` | arm 없이 MODE_SWITCH_FAILED(준비 단계) |
| 취소 | disarm 없이 CANCELED(arm을 보내지 않은 지상 disarm 분기) |
| 식별 불일치 등 준비 단계의 공통 출구 | ABORTED, REASON_INTERNAL. arm을 보내지 않았으므로 disarm을 보내지 않는다 |

- `detail`의 앞부분이 경로를 가른다: `mode_confirm_timeout: OFFBOARD not confirmed`(확인되지 않은 전환), `mode_confirm_timeout: OFFBOARD confirmed but no DO_SET_MODE(OFFBOARD) ack`(확인 뒤 ack 없음), `DO_SET_MODE(OFFBOARD) rejected: `(확인 전 거부 ack), `DO_SET_MODE(OFFBOARD) rejected after OFFBOARD confirmed: `(확인 뒤 거부 ack), `OFFBOARD left before DO_SET_MODE(OFFBOARD) ack`(대기 중 이탈).
- 이탈을 arm 없이 실패로 끝내는 이유: [소스] DISARMED에서는 failsafe 동작을 고르지 않으므로(`framework.cpp` 452-455행) 지상 DISARMED의 OFFBOARD는 offboard 신호 손실로 빠지지 않는다. 대기 구간에 OFFBOARD에서 빠지는 길은 다른 출처의 모드 변경뿐이다(DISARMED에서는 모드 변경이 늘 받아들여진다. `UserModeIntention.cpp` 71-74행). 이탈을 본 뒤 재전송을 이어 가면 그 출처와 다투고, 이탈을 보지 않고 확인을 고정하면 OFFBOARD가 아닌 모드에서 arm할 수 있다. 확인 뒤 유효 ack가 끝내 오지 않는 실패는 OFFBOARD로 바뀌었지만 ack를 얻지 못한 거짓 실패일 수 있고, arm 전이고 DISARMED이므로 fail-closed다. 재시도는 소비자가 goal을 다시 보내는 것이다.
- 유효 ack에서 재전송을 멈추는 이유: [실측] 재전송 하나가 PX4에 닿지 않는 일이 있어(CI `sitl` ULog의 지상 전환 묶음 211개 가운데 1개) 확인 뒤에 재전송하지 않으면 그 ack를 기다리다 `mode_confirm_timeout`으로 끝난다. 확인까지 주기마다 재전송하면 arm이 늘 확인 직전의 재전송과 그 ack에 달린다. 유효 ack에서 멈추면 보통의 실행에서 전환은 하나이고 arm은 첫 전송의 ack에 달린다. 전제: ack ACCEPTED는 모드 전환이 일어난다는 뜻이다([소스] `Commander.cpp` 913-928행, [실측] 17회). ACCEPTED는 사용자 의도가 받아들여졌다는 뜻이고 지상 DISARMED에서는 `nav_state`가 이를 따른다([소스] `framework.cpp` 452-455행, `UserModeIntention.cpp` 55행).
- 시작 조건에서 지상 arm 기체를 받지 않는다. Executor가 arm하지 않은 기체(외부에서 arm한 기체)를 넘겨받지 않기 위해서다. 그래서 REASON_DISARM_FAILED로 지상에 arm 상태로 남은 기체는 누군가 disarm해야 다음 TAKEOFF 미션을 받는다.
- 첫 명령(`vehicle_command`)은 준비 단계의 식별 대조가 맞은 뒤에만 보낸다. 발행(setpoint stream)은 이 대조로 막지 않는다.
- NOT_READY와 PRECONDITION_FAILED로 끝난 goal은 발행을 시작하기 전에 끝났으므로 기체에 setpoint도 명령도 보내지 않았다. 발행을 시작한 뒤의 식별 불일치는 NOT_READY가 아니라 ABORTED, REASON_INTERNAL이고 `detail`에 기대값과 받은 값을 적는다. 이때 arm을 보냈으면 확인 없이 disarm을 한 번 보내고 끝낸다(입력을 믿을 수 없으므로 정리 분기를 고르지 않는다).
- 지상 arm 진입에서 이 goal의 arm 뒤 ARMED를 처음 관측한 다음부터는 첫 항목을 시작하기 전이라도 "비행 중 감시"가 적용된다. 그래서 REASON_FAILSAFE, REASON_EXTERNAL_MODE_CHANGE, REASON_EXTERNAL_DISARM, REASON_LINK_LOST가 `PHASE_PREPARING`(`last_item_index` 0)에서 나올 수 있다. ARMED 확인 구간과 TAKEOFF는 같은 물리 상태(arm과 함께 이륙 ramp가 시작된다)이므로 같은 관측에 같은 동작을 낸다.
- 준비 단계의 실패 가운데 ARM_REJECTED와 MODE_SWITCH_FAILED는 정리("정리" 절)를 거친다(arm을 보내지 않은 지상 DISARMED이면 정리할 것이 없다). 비행 중 감시로 끝나면 정리를 거치지 않는다.

공중 Offboard 진입(첫 항목이 GOTO, TRACK_ENTITY, LOITER)은 arm을 보내지 않고 Hold 중인 기체를 Offboard로 옮긴다.

- 순서는 수신과 식별 -> 시작 조건 -> EKF 준비 -> 발행 시작 -> 신호 확인 -> Offboard 전환이다. 시작 조건이 맞지 않으면 PRECONDITION_FAILED다(아무것도 보내지 않았다). 이미 OFFBOARD인 기체, AUTO_RTL이나 AUTO_LAND 중인 기체, failsafe 중인 기체는 받지 않는다. failsafe 중의 모드 변경은 사용자 넘겨받기라([소스] `framework.cpp` 501-518행) 이런 기체에 Offboard 전환을 보내면 Executor가 다른 주체의 결정을 덮는다. 보내는 쪽이 먼저 기체를 Hold로 둔 뒤(예: 실행 중 goal의 취소) 다시 보낸다.
- 진입 setpoint는 발행을 시작하는 tick에 읽은 위치와 heading이고 OFFBOARD 확인까지 바꾸지 않는다. Hold 중의 `trajectory_setpoint`는 비행제어 자신의 setpoint와 섞이므로 현재 위치를 보내 끌림을 줄인다. OFFBOARD 3회 확인 tick에 첫 항목을 시작하고 그 항목의 setpoint로 바꾼다. 첫 항목이 LOITER이면 진입 setpoint가 직전 setpoint다. 먼 첫 GOTO도 처음부터 목표점을 보낸다(점진 이동이 없다).
- Offboard 전환 명령은 신호 확인 뒤에 보내고 첫 OFFBOARD 표본을 볼 때까지 `command_resend_period`마다 재전송한다. 첫 OFFBOARD 표본의 tick에 재전송을 멈추고 대기 중인 명령을 지운다(그 뒤에 온 이 명령의 ack는 거부여도 보지 않는다). 수락 ack는 조건으로 쓰지 않는다. 감시의 행으로 끝난 goal은 발행을 멈추므로, 그 뒤에 이 goal의 전환이 처리되면 기체가 발행 없는 OFFBOARD가 되어 `COM_OF_LOSS_T` 뒤 Offboard 손실 failsafe(이 프로젝트에서 Land)가 걸리기 때문이다. 전제는 전환 전송에서 첫 OFFBOARD 표본 도착까지의 지연이 `command_resend_period`보다 작다는 것이다([추정]. 처리 16 ms 이하, Commander loop 약 10 ms, `vehicle_status` 5 Hz 제한에 따른 최대 200 ms, tick 50 ms로 약 0.28 s 이하로 계산했고 재지 않았다).
- 첫 OFFBOARD 표본은 발행을 시작한 뒤에 온 표본 가운데 `nav_state`가 OFFBOARD이고 감시 표의 행(순위 1-6)에 걸리지 않은 첫 표본이다. `failsafe` 값과 무관하다. 면제와 재전송은 이 표본을 본 tick에 끝난다("비행 중 감시" 절).
- 전환을 보내기 전에 첫 OFFBOARD 표본이 오면 다른 주체의 전환이다. 전환을 보내지 않고 MODE_SWITCH_FAILED(준비 단계)로 끝내며 `detail`을 `OFFBOARD before DO_SET_MODE`로 시작해 가른다. 정리를 거친다(기체가 OFFBOARD이고 공중이므로 공중 분기. 발행을 유지한 채 Hold를 보내고 Hold 관측에 발행을 멈춘다. 그 전환은 이 goal의 Offboard 신호 덕에 받아들여졌을 수 있으므로 발행을 멈추면 Offboard 손실 failsafe가 걸릴 수 있다). EXTERNAL_MODE_CHANGE로 끝내지 않는 이유: 그 reason의 끝난 뒤 기체 상태는 "다른 주체가 고른 모드의 ARMED이고 Executor는 발행을 멈추고 아무것도 보내지 않았다"이다.
- 신호 확인과 Offboard 전환의 실패(MODE_SWITCH_FAILED)와 이 진입 중의 취소는 취소와 같은 분기 고르기를 쓰고 이 진입만의 갈래를 두지 않는다("정리" 절). 같은 tick의 순서: 신호 확인 단계는 감시 표, 먼저 본 OFFBOARD, `offboard_signal_timeout`, 신호 확인이고, Offboard 전환 단계는 감시 표, 거부 ack, 첫 OFFBOARD 표본의 관측, `mode_confirm_timeout`, OFFBOARD 3회 확인, 취소다. 확인과 만료가 같은 tick이면 어느 쪽이든 만료가 이긴다. 발행을 시작하는 tick은 감시 표를 돌리지 않는다(그 tick에 Px4Timestamp를 만들지 못하면 준비 단계의 ABORTED, REASON_INTERNAL이고, 다음 tick부터는 감시 순위 1이다). 식별 불일치는 준비 단계의 별도 분기가 아니라 감시 순위 2로 처리한다.
- 알려진 창 둘. (1) 실패나 취소의 tick에 본 AUTO_LOITER 표본이 늦은 표본이고 이 goal의 전환이 이미 처리되어 기체가 OFFBOARD일 수 있다. 그 tick에 발행을 멈추므로 같은 tick에 보낸 Hold가 처리될 때까지 기체는 발행 없는 OFFBOARD이다. Hold 하나가 유실되어도 재전송이 Offboard 손실 판정(`COM_OF_LOSS_T` 1.0 s) 안에 닿고([추정]), Hold가 두 번 연속 유실되거나 거부되면 Offboard 손실 Land가 걸릴 수 있다(거부는 정리의 Land 경로가 받는다). (2) 첫 OFFBOARD 표본 전에 감시의 행으로 끝나면 정리를 거치지 않아 Hold를 보내지 않으므로, 이 goal의 전환이 처리 전이거나 처리됐지만 OFFBOARD 표본이 아직 오지 않았으면 종료 뒤에 기체가 발행 없는 OFFBOARD가 되어 Offboard 손실 failsafe로 간다. 다른 주체가 고른 모드나 failsafe 동작에 Hold를 덧씌우지 않는다는 규칙을 우선한다.
- 첫 OFFBOARD 표본을 본 뒤 운용자가 Hold로 되돌리면 그 표본에서 순위 7의 EXTERNAL_MODE_CHANGE로 끝난다. 정리를 거치지 않고, arm을 보내지 않은 goal이라 명령을 보내지 않는다.

`[LAND]`와 `[RTL]` 한 항목 미션의 준비: 수신과 식별 -> 시작 조건(ARMED이고 공중. 아니면 PRECONDITION_FAILED) -> EKF 준비 -> 항목. Offboard 전환과 arm을 하지 않고 발행도 하지 않는다. `ready_timeout`으로 NOT_READY가 되면 기체는 있던 모드(보통 Hold)에 그대로 있다. 취소나 정리나 공중 종료 단계가 Hold로 남긴 기체(ARMED, `landed` false)는 이 시작 조건과 공중 Offboard 진입의 시작 조건을 통과한다.

### 발행 규칙

- Executor는 Offboard로 들어가는 중(준비 단계의 발행 시작부터 지상 arm 진입은 arm 확인까지, 공중 Offboard 진입은 첫 OFFBOARD 표본까지. 공중 Offboard 진입은 Hold 중에도 진입 setpoint를 발행한다)과 `nav_state`가 OFFBOARD인 동안에만 발행한다. 들어가는 중이 아닌데 OFFBOARD가 아닌 모드(Hold, Land, failsafe 동작)를 관측하면 그 tick에 발행을 멈추고 다시 켜지 않는다. 모드 명령(Hold, NAV_LAND)을 보낸 뒤에는 그 모드를 처음 관측한 tick에 멈춘다.
- 이유: PX4 안에서 `trajectory_setpoint`는 비행제어 자신의 setpoint와 같은 토픽이라, Offboard가 아닌 모드에서 발행하면 섞인다. Hold 중 발행하면 기체가 끌리고, 착륙 중 발행하면 착륙 판정이 늦어지며, failsafe 뒤 발행을 재개하면 기체가 Offboard로 돌아간다.
- 정리의 지상 분기는 발행 중이면 setpoint를 "지상 setpoint"(그 tick의 위치에서 0.5 m 아래, 그 tick의 heading. 위치가 유한하지 않으면 준비 단계에서 읽은 기준 위치)로 바꿔 발행한다. 이륙 의도가 꺼져 추력이 오르지 않게 하려는 것이다. 이미 멈춘 발행은 이 분기에서도 다시 켜지 않는다.

### 비행 중 감시

감시 구간의 시작은 진입 방식으로 갈린다. 지상 arm 진입은 준비 단계에서 ARMED를 처음 관측한 tick부터이고, 공중 Offboard 진입은 발행을 시작한 tick부터다(그 tick 자신은 표를 보지 않고 표의 판정은 다음 tick부터다). 구간은 setpoint 항목(TAKEOFF, GOTO, TRACK_ENTITY, LOITER)이 끝날 때까지이고 매 tick 아래 표를 본다. 공중 종료 단계는 이 표 대신 그 절의 표를 쓴다. 표의 행으로 끝나는 goal은 정리를 거치지 않고 그 tick에 발행을 멈추고 ABORTED로 끝난다. 한 tick에 여러 행이 맞으면 순위가 앞선 행이 이긴다. 순위는 같은 tick의 동률만 가르고, 먼저 맞은 행이 그 tick에 goal을 끝낸다. 순위 3만 누적 판정(마지막 수신부터 `link_timeout`)이고 나머지는 표본 하나로 판정한다.

| 순위 | 관측 | reason | 동작 |
| --- | --- | --- | --- |
| 1 | 명령에 실을 PX4 시각을 만들 수 없다 | INTERNAL | 발행 중단. 명령을 보낼 수 없어 disarm도 보내지 않는다 |
| 2 | 식별 대조 불일치 | INTERNAL | 발행 중단. arm을 보냈으면 disarm 1회(`landed`를 보지 않는다) |
| 3 | `vehicle_status`가 `link_timeout` 동안 없다 | LINK_LOST | 발행 중단. 지상 disarm 1회 조건이면 disarm 1회 |
| 4 | DISARMED이고 공중 | FAILSAFE | 발행 중단 |
| 5 | DISARMED이고 지상 | 이 표본이 failsafe이거나 이력 구간 안에서 failsafe를 본 적이 있으면 FAILSAFE, 아니면 EXTERNAL_DISARM | 발행 중단. `detail`에 지상 disarm임을 적는다 |
| 6 | OFFBOARD가 아니고 failsafe | FAILSAFE | 발행 즉시 중단. 지상 disarm 1회 조건이면 disarm 1회 |
| 7 | OFFBOARD가 아니고 failsafe가 아니며 사용자 의도도 OFFBOARD가 아니다 | EXTERNAL_MODE_CHANGE | 위와 같다 |
| 8 | OFFBOARD가 아니고 failsafe가 아니며 사용자 의도는 OFFBOARD다 | FAILSAFE(방어용. PX4 v1.17.0의 정상 상태에서는 나오지 않는다) | 위와 같다 |

- 순위의 이유. 1-3은 나머지 행의 입력을 믿을 수 없게 하는 조건이다(시각이 없으면 발행이 안 되고, 식별이 어긋난 표본은 남의 기체의 것일 수 있으며, 끊기면 읽을 값이 없다). arming 행(4, 5)이 모드 행(6-8)보다 앞인 것은 disarm된 뒤의 `nav_state`가 확인된 사실이 아니기 때문이다. arming 상태를 먼저 보면 그 `nav_state`가 무엇이든 같은 reason이 나온다.
- 순위 5의 failsafe 이력 구간: 첫 항목은 감시 구간의 시작부터(지상 arm 진입은 첫 ARMED 표본, 공중 Offboard 진입은 발행을 시작한 tick) 그 항목이 끝날 때까지이고(첫 항목의 시작 tick에 이력을 지우지 않는다), 그 뒤의 항목은 항목이 시작된 뒤에 받은 표본부터다. 지금의 DISARMED 표본의 `nav_state`는 보지 않는다. PX4의 자동 disarm 주기의 첫 DISARMED 표본은 `failsafe`가 false이므로, failsafe Land로 OFFBOARD를 벗어난 표본을 Executor가 놓친 채 자동 disarm된 경우는 EXTERNAL_DISARM이 된다(원인을 판정하지 않는다는 의미에 맞다).
- 공중 Offboard 진입의 면제: 첫 OFFBOARD 표본 전에는 순위 7과 8을 `nav_state`가 AUTO_LOITER인 표본에 적용하지 않는다(진입 전의 모드가 AUTO_LOITER이기 때문이다). 순위 1-6은 그대로이고, 순위 6은 AUTO_LOITER여도 적용한다(failsafe 동작이 Hold인 표본은 `failsafe` true, AUTO_LOITER이고 [소스] `Commander.cpp` 2388행, `framework.h` 150행, `framework.cpp` 680행. 면제하면 진입 중 failsafe 동작을 Executor가 덮는다). 면제는 첫 OFFBOARD 표본을 본 tick에 끝나고 그 tick부터 순위 7, 8은 그대로다. 이 구간에서 판정에 쓰는 `vehicle_status`의 하한 timestamp는 발행을 시작한 tick에 쓴 표본의 timestamp이고, 첫 OFFBOARD 표본의 tick에 그 표본의 timestamp로 올린다. 하한보다 작은 표본(순서가 뒤바뀌어 늦게 닿은 AUTO_LOITER 표본)은 판정에 쓰지 않고 직전에 쓴 표본을 다시 본다(식별이 어긋난 표본은 그대로 순위 2다). 운용자가 OFFBOARD 표본 뒤에 되돌린 Hold는 timestamp가 더 크므로 순위 7로 끝난다. [소스] `failsafe`가 false인 채 OFFBOARD에서 AUTO_LOITER로 돌아가는 길은 다른 주체의 모드 변경뿐이다(모드 의도 변경은 원자적이고, 수락 뒤 `nav_state`가 의도와 달라지는 길은 failsafe 동작 선택뿐이다). 이 완전성은 [추정]이다. 틀려서 PX4가 스스로 되돌아가는 길이 있으면 goal이 순위 7이나 8로 거짓 종료하지만, 명령 없이 Hold인 기체를 두고 끝나므로 fail-closed다.
- 지상 disarm 1회(순위 3, 6, 7, 8): 세 조건이 모두 참이면 발행을 멈춘 그 tick에 disarm을 한 번 보내고 확인 없이 끝내며, `detail`에 "disarm sent once, not confirmed; vehicle may remain armed on ground"를 적는다. (1) 이 goal이 arm을 보냈다. (2) 첫 ARMED 표본 뒤에 받은 `landed`가 한 번도 false가 아니었다(이륙 이력이 없다). (3) 그 tick의 최신 `landed`가 true다. 이유: PX4의 착지 자동 disarm(`COM_DISARM_LAND`)은 이륙 이력이 있어야 동작하고, 이 프로젝트는 `COM_DISARM_PRFLT=-1`이라 한 번도 뜨지 않은 지상 arm 기체는 스스로 disarm되지 않는다. 이륙 이력이 생긴 뒤는 PX4가 맡는다. 공중 Offboard 진입의 goal은 arm을 보내지 않으므로 조건 (1)이 늘 거짓이고 disarm을 보내지 않는다. disarm은 모드 변경 요청이 아니라 failsafe 중에 보내도 사용자 넘겨받기를 일으키지 않는다.
- 순위 2의 disarm 1회는 `landed`를 보지 않는다. 같은 네임스페이스에 다른 발행자가 있을 수 있는 경우라 `vehicle_land_detected`(식별 필드가 없다)를 믿을 수 없기 때문이다. 이 disarm은 기대 sysid로 주소를 정하므로 우리 기체가 아니면 PX4가 무시하고, 떠 있는 기체에서는 거부된다.
- OFFBOARD이고 ARMED인 채 failsafe인 표본은 어느 행에도 걸리지 않고 goal을 계속한다. 모드를 바꾸지 않는 failsafe이고, 발행을 멈추면 offboard 신호 손실 failsafe를 스스로 일으키기 때문이다. 다음 표본의 모드 이탈은 순위 6-8이 잡는다.

disarm 분류의 고정 규칙: 관측한 disarm이 지상인지 공중인지는 처음 관측한 DISARMED 표본의 tick에, 그때까지 받은 최신 `landed` 값으로 정하고 고정한다. 뒤에 오는 `landed` 표본으로 바꾸지 않는다. PX4는 공중에서 disarm돼도 약 0.33 s 뒤 `landed`를 true로 바꿔 발행하므로, 고정하지 않으면 공중 disarm이 지상 disarm(완료나 CANCELED)으로 잘못 분류된다. 이 규칙은 감시 표의 순위 4와 5, 모드 명령 항목의 완료 판정, 정리 중과 공중 종료 단계에서 본 DISARMED에 모두 쓴다.

### 모드 명령 항목(LAND, RTL)

모드 명령 항목은 명령을 재전송하며 확인할 모드를 기다리고, 그 모드가 확인되면 지상 DISARMED를 기다린다. 발행 중이었으면 확인할 모드를 처음 관측한 tick에 멈춘다. 둘의 차이는 아래 표가 전부이고 나머지 규칙은 같다.

| 항목 | 명령 | 확인할 모드 | 확인 전의 거부 ack | `mode_confirm_timeout` 안에 미확인 | 완료 |
| --- | --- | --- | --- | --- | --- |
| LAND | NAV_LAND(21) | AUTO_LAND | 끝내지 않고 재전송을 이어 간다 | 정리 없이 ABORTED, REASON_MODE_SWITCH_FAILED | 지상 DISARMED 3회 연속 |
| RTL | NAV_RETURN_TO_LAUNCH(20) | AUTO_RTL | 실패 fallback | 실패 fallback | 지상 DISARMED 3회 연속. `nav_state`는 보지 않는다 |

- 확인 전(명령을 보낸 뒤 확인할 모드 3회 연속까지): 모드 이탈 판정을 하지 않는다. 항목 시작 때의 모드가 확인할 모드가 아니기 때문이다(보통 OFFBOARD, 한 항목 미션이면 보통 Hold). 이 구간에서는 `mode_confirm_timeout`(명령을 처음 보낸 시각부터), 상태 끊김(LINK_LOST), 항목 `timeout`(ITEM_TIMEOUT)만 보고, RTL은 거부 ack도 본다. 같은 tick이면 MODE_SWITCH_FAILED(RTL은 실패 fallback)가 ITEM_TIMEOUT보다 먼저다. 확인할 모드를 한 번 본 뒤 다른 모드 표본이 오면 계수를 0으로 되돌릴 뿐 이탈로 보지 않는다. 확인은 `failsafe` 값과 무관하게 센다(offboard 손실 Land 중인 기체에 보낸 `[LAND]`도 정상 경로다).
- 확인 뒤: ARMED인 동안 확인한 모드를 벗어나면 EXTERNAL_MODE_CHANGE(failsafe이면 FAILSAFE)다.
- 어느 구간에서든 DISARMED이고 지상이면 `nav_state`가 무엇이든 이탈로 보지 않고 완료 계수(DISARMED 3회 연속)가 우선한다. PX4는 자동 disarm과 함께 `nav_state`를 사용자 의도의 모드로 되돌리기 때문이다. DISARMED이고 공중이면 FAILSAFE다. 지상과 공중은 disarm 분류의 고정 규칙으로 읽는다.
- 대비책: 지상이고 ARMED인 채 `land_disarm_fallback_delay`가 지나면(확인할 모드를 확인한 뒤에만) disarm을 재전송하며 완료를 기다린다.
- 식별 불일치 표본은 ABORTED, REASON_INTERNAL로 끝낸다. LAND 항목에는 정리 분기가 없다. RTL 항목에는 실패 fallback의 정리가 있다.
- 항목의 ITEM_TIMEOUT(LAND와 RTL 모두): 명령 재전송을 멈추고, 아직 발행 중이면 발행을 멈춘다. Hold도 Land도 보내지 않고 RTL의 실패 fallback을 거치지 않는다(항목 `timeout`이 `mode_confirm_timeout`보다 짧아 확인 전에 먼저 오는 경우도 같다). 그 뒤는 PX4가 맡는다(확인할 모드를 확인했으면 그 착륙이나 귀환과 착륙, OFFBOARD였으면 offboard 손실 동작 `COM_OBL_RC_ACT=4`의 Land, 한 항목 미션이면 있던 모드에 남을 수 있다. NAV_LAND나 RTL 명령이 PX4에 닿지 않았다면 기체는 있던 모드(보통 Hold)에 남는다). 어느 쪽인지 `detail`에 적는다.
- 같은 tick에 겹치는 순서: 식별 불일치, 상태 끊김, 공중 DISARMED -> 거부 ack(RTL만 끝낸다) -> `mode_confirm_timeout` -> 확인할 모드 3회 확인 -> ITEM_TIMEOUT -> 완료(지상 DISARMED 3회). 만료가 이긴다는 "종료의 충돌 규칙"을 예외 없이 따른다. 그래서 확인할 모드의 3회째 표본이 `mode_confirm_timeout`의 tick에 정확히 닿으면 확인으로 치지 않고 LAND는 정리 없이 ABORTED, MODE_SWITCH_FAILED이며 RTL은 실패 fallback이다. 이 경계 tick의 LAND는 내려오는 중인 기체를 MODE_SWITCH_FAILED로 보고하는 거짓 실패다(fail-closed).

RTL 항목의 실패 fallback.

- 확인 전에 RTL 명령의 거부 ack(ACCEPTED와 IN_PROGRESS가 아닌 결과 모두)를 받거나 항목 시작부터 `mode_confirm_timeout` 안에 AUTO_RTL이 확인되지 않으면 정리(RTL 실패의 정리)로 들어가고 결과는 ABORTED, REASON_MODE_SWITCH_FAILED다. 새 reason은 없다. 모든 실패 fallback은 Land로 모이고 RTL은 명령 항목으로만 쓴다. RTL이 거부되면 갈 곳(Land)이 있으므로 LAND와 달리 거부 ack로 일찍 끝낸다. [소스] RTL 명령의 거부는 ARMED에서 AUTO_RTL의 모드 요구(위치, 고도, home)가 맞지 않을 때다(`UserModeIntention.cpp` 55-59행, `mode_requirements.cpp` 126-141행). TEMPORARILY_REJECTED도 EKF 준비를 지난 뒤 시작한 항목의 것이라 위치, 고도, home 추정이 무효가 된 기체로 보고 풀리기를 기다리지 않는다([추정]. 거부가 `mode_confirm_timeout` 안에 풀리는지는 재지 않았다).
- RTL 실패의 정리는 "정리"와 "정리의 상한" 절의 규칙을 그대로 쓰고 하나만 다르다. 공중 분기에서 Hold를 보내지 않고 바로 취소의 Hold 실패 뒤와 같은 Land 경로로 간다(NAV_LAND를 재전송하고, AUTO_LAND를 처음 관측하거나 `mode_confirm_timeout`이 지나면 발행을 멈추고 끝낸다). 미션이 요청한 것은 귀환과 착륙이므로 Hold로 끝내면 내려오지 않은 기체가 공중에 남는다. 지상 분기에서 공중으로 돌아갈 때도 Land 경로다. 발행 중이었으면(RTL이 거부되어 OFFBOARD로 남은 기체) AUTO_LAND를 처음 관측할 때까지 발행을 유지한다(발행을 멈추면 Offboard 손실 failsafe가 걸린다).

| 정리 첫 tick의 기체 | 동작 | 끝난 뒤 기체 상태 |
| --- | --- | --- |
| 공중 ARMED | NAV_LAND 재전송 | 보통 AUTO_LAND로 내려오는 중이고 PX4가 착지 뒤 자동 disarm한다. AUTO_LAND를 확인하지 못했으면 `detail`에 적는다 |
| 지상 ARMED, 또는 이 goal이 arm을 보낸 지상 DISARMED | 지상 disarm 분기 | 보통 지상 DISARMED. disarm이 확인되지 않았으면 `detail`에 적고 지상에 arm으로 남았을 수 있다 |
| 이 goal이 arm을 보내지 않은(`[RTL]`) 지상 DISARMED | 아무것도 보내지 않는다 | 지상 DISARMED |
| 공중 DISARMED | 아무것도 보내지 않는다 | 공중 disarm(추락했을 수 있다) |

- 어떻게 끝나든(Land 경로의 관측과 미확인, 지상 disarm의 확인과 미확인, 정리할 것 없음, 상한, 정리 중의 상태 끊김과 공중 DISARMED) reason은 REASON_MODE_SWITCH_FAILED이고 정리 결과는 `detail`에만 적는다. feedback의 `phase`는 `PHASE_WAITING_MODE`, `item_type`은 RTL이다. `detail`은 `item <i> (RTL): `로 시작하고 실패 원인(`NAV_RETURN_TO_LAUNCH rejected: <ack 결과>` 또는 `mode_confirm_timeout: AUTO_RTL not confirmed`) 뒤에 `; cleanup: `과 정리 결과를 잇는다.
- RTL 항목 중의 취소는 LAND 항목 중의 취소와 같다. 공중이면 Hold를 보내 귀환을 멈추고 기체는 그 자리(귀환 경로 위일 수 있다)에 Hold로 남는다. 내리거나 다시 귀환시키는 것은 취소를 요청한 쪽이 `[LAND]`나 `[RTL]` 미션으로 한다. AUTO_RTL 중의 Hold가 받아들여진다는 것은 [추정]이다. 거부돼도 Hold 실패의 Land 경로가 덮으므로 안전 쪽이다. 실패 fallback의 정리가 시작된 뒤에 온 취소는 결과를 바꾸지 않는다.
- RTL의 목적지는 PX4 home이다. 계약 문장: RTL은 그 기체가 마지막으로 arm하거나 이륙한 지점으로 돌아가 착륙한다. 공중 시작 미션의 RTL 목적지는 그 미션이 아니라 앞선 비행의 지점이다. 귀환 고도는 `max(현재 고도, home 고도 + RTL_RETURN_ALT)`이다("SITL 파라미터" 절). 목적지 필드는 없다.

### 취소

Executor는 cancel 요청을 항상 받아들인다. 취소는 상황(준비 단계, 공중 Offboard 진입 중, failsafe 동작 중, LAND와 RTL 항목 중 포함)을 가리지 않고 같은 분기로 처리하고 결과로 가른다. 분기는 매 tick 그 tick의 상태로 다시 고른다. 이 절의 분기 고르기와 상태 끊김, 공중 DISARMED 규칙은 정리에도 같다.

| 분기 | 조건 | 동작 | 결과 |
| --- | --- | --- | --- |
| 공중 | 공중 | 발행 중이면 유지한 채 Hold 명령을 재전송한다. Hold를 처음 관측하면 발행을 멈춘다. Hold 3회 연속 확인 | CANCELED |
| 공중(Hold 실패) | Hold 명령의 ack가 거부이거나 `hold_confirm_timeout`(Hold를 처음 보낸 시각부터) 안에 확인되지 않음 | Land 경로: NAV_LAND를 재전송하고, AUTO_LAND를 처음 관측하면 발행을 멈추고 끝낸다. `mode_confirm_timeout` 안에 AUTO_LAND가 보이지 않아도 발행을 멈추고 끝낸다 | ABORTED, REASON_MODE_SWITCH_FAILED |
| 지상 arm | 지상이고 ARMED, 또는 지상이고 이 goal에서 arm을 보낸 적이 있음 | 발행 중이면 지상 setpoint로 바꿔 유지한 채 disarm을 재전송한다. DISARMED 3회 연속이면 발행을 멈춘다. TEMPORARILY_REJECTED를 포함한 거부 ack는 그 자체로 실패가 아니고, 지상인 동안 재전송을 이어 간다 | CANCELED. `mode_confirm_timeout`까지 확인되지 않으면 발행을 멈추고 disarm을 한 번 더 보낸 뒤 ABORTED, REASON_DISARM_FAILED |
| 지상 disarm | 지상이고 DISARMED이며 이 goal에서 arm을 보낸 적이 없음 | 아무것도 보내지 않는다 | CANCELED |

- 분기 사이의 이동: Hold를 기다리는 중에 지상이 되면 지상 분기로, disarm을 기다리는 중에 공중이 되면 공중 분기로 넘어간다(지상 setpoint를 유지한 채 Hold를 보낸다. TAKEOFF 목표점으로 되돌리지 않는다). 분기에 들어갈 때마다 그 분기의 기준 시각, 재전송, 확인 계수를 새로 잡는다. 이 정리에서 Hold가 한 번 실패했으면 다시 공중 분기에 들어갈 때 Hold를 다시 보내지 않고 Land 경로로 간다.
- 이 goal에서 arm을 한 번이라도 보냈으면 지상에서 DISARMED로 보여도 disarm 분기를 거친다. 보낸 arm이 아직 처리되지 않았거나 ARMED 표본이 한 번도 보이지 않을 수 있기 때문이다. 이 분기의 DISARMED 확인은 그 분기에서 처음 보낸 disarm보다 뒤의 tick에 받았고 PX4 timestamp가 그 disarm에 실은 timestamp보다 엄격히 뒤인 표본만 센다. 다만 처리 전 DISARMED 표본 하나는 통과할 수 있고, 서로 다른 timestamp 3개의 연속 확인과 command queue FIFO가 막는다("시간 기준" 절의 예외). arm 재전송은 취소를 정한 tick에 즉시 멈춘다.
- 상태 끊김: `vehicle_status`가 `link_timeout` 동안 없으면 발행을 멈추고 ABORTED, REASON_LINK_LOST로 끝낸다. 그 tick의 분기가 지상이면 disarm을 한 번 더 보낸다.
- 정리 중의 공중 DISARMED(disarm 분류의 고정 규칙으로 공중)는 ABORTED, REASON_FAILSAFE다.
- 정리 중에 식별이 어긋난 `vehicle_status` 표본은 발행 규칙, 분기 고르기, 확인 계수에 쓰지 않는다. 이미 정해진 분기는 유지하고 그 분기의 timeout이나 정리의 상한이 끝낸다. 분기를 정하기 전(정리의 첫 tick)이면 ABORTED, REASON_INTERNAL로 끝내고, arm을 보냈으면 disarm을 한 번 보낸다.
- 아무것도 보내지 않은 goal의 취소도 같은 분기를 쓴다. 취소 뒤의 기체 상태 보장(아래)이 goal이 무엇을 보냈는지에 기대지 않게 하려는 것이다. 그래서 `[LAND]` 미션의 준비 중 취소는 공중이면 Hold를 보내고, TAKEOFF 미션이 수신을 기다리는 중에 외부에서 arm된 지상 기체를 만나면 그 기체를 disarm한다(강제가 아닌 disarm이다). 다만 `vehicle_status`나 `vehicle_land_detected` 표본이 없거나 상태가 끊긴 채이면 바로 CANCELED이고, 그때는 아래의 기체 상태를 보장하지 않는다. 미확인: 이 경로는 SITL에서 돌리지 않았다. 보수적 동작은 위와 같다.
- arm을 보내지 않은 goal(`[LAND]` 미션, arm 전의 준비 단계)의 "지상 disarm이면 바로 CANCELED"는 표본 하나로 정한다. 공중 분기 중에 지상 DISARMED 표본이 오면 그 tick에 끝낸다(예: `[LAND]` 미션을 취소해 공중 분기에 있는 동안 PX4가 스스로 착륙해 disarm한 경우). 지상 분기 중이면 그 분기의 disarm 확인을 이어 간다.
- 전체 취소: cancel은 goal id를 지정하지 않은 전체 취소(rclcpp_action의 `async_cancel_all_goals`)로도 올 수 있다. rclcpp_action은 전체 취소를 끝나지 않은 goal마다의 cancel 요청으로 Executor에 넘기고 Executor는 goal을 가리지 않고 받아들이므로, 처리는 위 분기와 같다. 즉시 ABORTED로 끝나는 goal(BUSY 등)은 접수와 종료가 같은 `handle_accepted` 호출 안에서 끝나고, 이 호출과 cancel 처리는 같은 MutuallyExclusive callback group에서 돌므로(`ros_ws/src/idsim_mission/src/node/mission_executor_node.cpp`) `goals_canceling`에 들어가지 않는다([소스]. 테스트로 확인하지 않았다). 소비자가 진행 중 goal의 handle을 잃으면(소비자 재시작) 전체 취소로 기체를 정리한 뒤, 기체 상태를 확인하고 다시 보낸다. 근거는 두 가지로 나뉜다. rclcpp_action 경로(전체 취소가 goal별 취소로 넘어와 취소 분기에 들어가는 것)는 [단위 테스트]이고, 분기에 들어간 뒤의 기체 동작은 goal별 취소 분기의 기존 [실측]("끝난 뒤 기체 상태" 절의 CANCELED 행)이다. 전체 취소 자체는 SITL에서 돌리지 않았다. [단위 테스트] `CancelAllTest.RunningGoalIsCanceledThroughCancelBranch`: 실행 중 goal이 있으면 응답의 `goals_canceling`에 그 goal이 들어 있고, `PHASE_CANCELING`을 거쳐 분기 규칙대로 끝난다(공중이면 Hold 뒤 CANCELED). `CancelAllTest.WithoutRunningGoalDoesNothingAndNextGoalRuns`: 실행 중 goal이 없으면 응답은 `ERROR_NONE`과 빈 `goals_canceling`이고 아무것도 보내지 않으며, 다음 goal은 정상으로 실행된다. 소비자 규칙 두 가지. 첫째, 응답은 goal의 종료가 아니므로 기체 상태로 정리를 확인한 뒤에만 다음 goal을 보낸다. 둘째, 대상 goal이 없어도 return_code는 `ERROR_NONE`이므로 소비자는 return_code가 아니라 `goals_canceling`으로 취소 대상이 있었는지 판단한다. 테스트 범위의 한계: 이 경로로 돌린 것은 공중 분기뿐이다. 분기 선택은 core 취소 테스트가 덮는다. handle을 잃은 다른 client가 보내는 경우는 재현하지 않았고, 서버 쪽 처리는 같다.

CANCELED로 끝난 기체는 공중에 Hold(AUTO_LOITER, ARMED, `landed` false)로 있거나 지상에 disarm 상태다. Hold로 끝난 기체는 지면 근처이거나 땅에 닿아 있어도 스스로 내려앉거나 disarm되지 않고 그대로 머문다(이륙 ramp 중과 0.5 m 호버에서 60 s까지 관찰했다. 넘는 범위는 "미확인"). 그 기체를 내리는 것은 취소를 요청한 쪽의 책임이고, `[LAND]` 한 항목 미션을 보내면 된다. goal에 취소 뒤 동작(`on_cancel`)을 고르는 필드는 두지 않는다. Land나 RTL은 운용 정책이고 취소 뒤 미션 하나로 표현된다.

Hold를 고른 이유: setpoint를 그냥 끊으면 `COM_OF_LOSS_T` 뒤 `COM_OBL_RC_ACT`가 정한 대체 동작으로 넘어가 취소 뒤 동작이 파라미터에 따라 달라진다. Offboard로 위치를 계속 유지하면 기체 상태가 Executor 프로세스의 생존에 묶인다. Hold는 비행제어가 스스로 유지하는 가장 놀랍지 않은 상태다. PX4는 failsafe 동작 중이나 착륙 중에 온 Hold도 사용자 넘겨받기로 받아들인다. Executor가 죽은 경우는 취소가 아니라 offboard 손실 동작이 맡는다.

### 정리

setpoint 항목의 ITEM_TIMEOUT과 TARGET_LOST, 준비 단계의 실패(ARM_REJECTED, MODE_SWITCH_FAILED), RTL 항목의 실패(거부 ack, AUTO_RTL 미확인)는 취소와 같은 분기로 기체를 정리한다. 다른 점은 결과다. 이 절의 "정리"는 "GoalStatus와 reason" 표의 "정리"와 같은 절차다.

- 결과는 항상 ABORTED이고 reason은 원래 실패 사유를 유지한다. Hold나 disarm이 확인되지 않았으면 `detail`에 적고, REASON_MODE_SWITCH_FAILED나 REASON_DISARM_FAILED로 바꾸지 않는다. 그래서 REASON_DISARM_FAILED는 취소에서만 나온다.
- 지상이고 DISARMED이며 arm을 보낸 적이 없으면 발행을 멈추는 것으로 끝낸다(정리할 것이 없다). 준비 단계의 실패, `[RTL]` 미션의 RTL 실패, 그리고 arm을 보내지 않는 공중 Offboard 진입 미션의 준비 단계 실패와 setpoint 항목의 ITEM_TIMEOUT과 TARGET_LOST가 이 끝을 낼 수 있다.
- 공중 Offboard 진입의 준비 단계 실패(MODE_SWITCH_FAILED)는 분기가 취소와 같다. 공중(ARMED, `landed` false. 보통)이면 공중 분기로 발행 중이면 유지한 채 Hold를 보내고 Hold 관측에 발행을 멈춘다(늦게 처리된 Offboard 전환 뒤에 발행을 멈추면 1 s 뒤 offboard 손실 Land가 걸린다). 지상 ARMED(`landed` true)이면 지상 분기이고 Hold를 강제하지 않는다(지상의 Hold는 IDLE setpoint만 내고 이륙 이력이 있는 기체는 `COM_DISARM_LAND` 뒤 스스로 disarm한다). disarm이 확인되지 않아도 reason은 MODE_SWITCH_FAILED를 유지하고 `detail`에 적는다. 그래서 MODE_SWITCH_FAILED로 끝난 기체가 지상 ARMED로 남을 수 있다.
- TARGET_LOST를 판정한 tick부터 Hold 확인(또는 Hold 실패 뒤 Land 경로)까지 setpoint 발행을 유지한다(공중 분기 규칙 그대로). 발행만 멈추면 `COM_OF_LOSS_T` 뒤 offboard 손실 Land가 걸리는데 기체는 정상이므로 취소와 같은 Hold가 맞다.
- 정리 중 feedback의 `phase`는 실패한 단계의 phase(PREPARING, EXECUTING, RTL 실패의 WAITING_MODE)를 유지한다. `PHASE_CANCELING`은 취소일 때만이다.
- 정리 중에 온 cancel은 결과를 바꾸지 않는다(ABORTED와 원래 reason으로 끝난다. 정리 절차가 취소와 같아 기체 동작도 같다).

### 정리의 상한

정리(취소, setpoint 항목의 ITEM_TIMEOUT과 TARGET_LOST, 준비 단계의 실패, RTL 항목의 실패)와 공중 종료 단계는 분기를 오가도 시작한 tick부터 `max(hold_confirm_timeout + 3 x mode_confirm_timeout, hold_confirm_timeout + land_disarm_fallback_delay + mode_confirm_timeout)`(기본 12 s) 안에 끝난다. 이 값은 노드 파라미터가 아닌 파생값이다. 정당한 경로 둘 가운데 긴 쪽이라 정당한 경로를 자르지 않는다. 앞 항은 정리의 가장 긴 경로(지상 -> Hold 실패 -> Land 경로 -> 다시 지상)이고, 뒤 항은 공중 종료 단계의 지상 경로(지상에서 `hold_confirm_timeout` -> 지상 대기 -> 대비책 지연 -> disarm 확인)다. 기본값에서는 앞이 길어(12 s 대 11 s) 12 s이고, `land_disarm_fallback_delay`를 `2 x mode_confirm_timeout`보다 크게 준 설정에서만 상한이 는다. 대비책 지연과 다른 기한 사이의 관계 검사는 두지 않는다(검사는 파라미터 조합을 거부할 뿐 그 경로를 살리지 못한다).

- 상한에 닿으면 발행을 멈추고 대기 중인 명령을 지운 뒤, 그 tick의 분기에 따라 명령 하나를 보내고 끝낸다. 지상이면 disarm 1회, 공중이면 NAV_LAND 1회(Hold를 이미 관측해 발행을 멈춘 기체는 이 NAV_LAND가 유실되면 Hold로 남는다. 그 경우를 `detail`에 적는다). 그 tick의 표본이 식별 불일치이면 직전 분기로 정한다(공중 종료 단계는 disarm 분류가 지상이면 지상, 아니면 지상 대기는 지상, 그 밖은 공중). 이미 DISARMED인 기체에 보낸 disarm은 ACCEPTED로 끝나고 해가 없다([소스] `Commander.cpp` 640-642행, 976-981행).
- 취소이면 지상은 ABORTED, REASON_DISARM_FAILED, 공중은 ABORTED, REASON_MODE_SWITCH_FAILED다. ITEM_TIMEOUT, TARGET_LOST, 준비 단계 실패, RTL 실패의 정리이면 같은 동작에 원래 reason을 유지한다. 공중 종료 단계는 지상과 공중 모두 ABORTED, REASON_MODE_SWITCH_FAILED다. 어느 경우든 `detail`에 상한으로 끝났다는 것과 마지막 분기를 적는다.
- 정리 중 한 tick의 순서: (1) 상태 끊김 (2) 공중 DISARMED (3) 정리할 것 없음(지상 DISARMED이고 arm을 보낸 적이 없고 지상 분기 중이 아님) (4) 상한 (5) 그 분기의 실행. 표본 하나로 정해지는 관측((1)-(3))은 상한보다 앞이고, 상한은 그 tick에 온 확인 표본보다 앞이다.
- 공중 종료 단계 중 한 tick의 순서: (1) 상태 끊김 (2) 공중 DISARMED (3) 상한 (4) 지상 DISARMED 3회째 (5) 분기의 거부 ack, 분기의 기한, Hold 3회째. 지상 DISARMED로 분류된 동안에는 (5)를 보지 않는다("공중에서 끝나는 미션" 절).
- 소비자는 취소의 결과를 기다리는 시간을 이 값에 하드코딩하지 않는다. 노드 파라미터가 바뀌면 상한도 바뀌므로, 여유를 두거나 result를 비동기로 받는다.

### 종료의 충돌 규칙

- 먼저 정해진 종료가 이긴다. 종료가 정해진 tick 뒤의 표본과 cancel은 결과를 바꾸지 않는다. 종료는 goal마다 정확히 한 번이다. "정해진다"는 정리가 끝난 때가 아니라 사유가 생긴 tick이다.
- 같은 tick에 둘 이상이 정해지면 ABORTED 사유, 완료(SUCCEEDED), 취소 순이다. ABORTED 사유가 둘이면 비행 중 감시 표의 순위를 따르고, 한 setpoint 항목 안에서 같은 tick의 순서는 감시 표의 행, TARGET_LOST, ITEM_TIMEOUT, 항목 완료다. 예: LAND 항목에서 DISARMED 세 번째 표본과 cancel이 같은 tick이면 SUCCEEDED다. CANCELING 중에 항목 `timeout`이 지나도 취소 경로로 끝난다.
- 같은 tick에 만료와 기다리던 확인(3회 연속)이 함께 정해지면 만료가 이긴다. 거부 ack로 끝내는 명령(준비 단계의 Offboard 전환, RTL 항목, 공중 종료 단계의 Hold)이면 같은 tick의 거부 ack가 만료와 확인보다 앞이다. 표본 하나로 정해지는 관측(공중 DISARMED, 정리할 것 없음, 첫 ARMED 표본, 공중 Offboard 진입에서 Offboard 전환을 보내기 전에 먼저 본 OFFBOARD)은 만료보다 앞이다. 공중 Offboard 진입의 첫 OFFBOARD 표본은 여기에 넣지 않는다(종료를 정하지 않으므로 같은 tick의 `mode_confirm_timeout`이 그대로 끝낸다). 공중 종료 단계에서 지상 DISARMED로 분류된 동안 보지 않는 분기의 판정은 그 tick에 정해진 것이 아니므로 위 순서(ABORTED 사유, 완료, 취소)의 대상이 아니다.
- 종료가 정해져 끝나는 시점에는 발행이 멈춰 있고 명령 재전송이 지워져 있다. 그래서 종료 뒤의 cancel을 무시해도 남는 동작이 없다.

### GoalStatus와 reason

- SUCCEEDED이면 `reason`은 REASON_NONE, CANCELED이면 REASON_NONE, ABORTED이면 REASON_NONE이 아니다. 이 대응을 Executor 단위 테스트가 묶는다.
- `reason` 값은 추가만 하고 의미를 바꾸지 않는다. 255는 INTERNAL로 고정이다.
- 표의 "정리"는 "정리" 절의 절차이고(취소의 정리 포함) 원인은 취소, ITEM_TIMEOUT, TARGET_LOST, 준비 단계 실패, RTL 실패다.

| reason | 의미 | 나오는 곳 |
| --- | --- | --- |
| NONE (0) | 사유 없음 | SUCCEEDED, CANCELED |
| INVALID_MISSION (1) | 미션이 검증을 통과하지 못했다(항목 순서 규칙과 좌표 상한 포함) | 접수 즉시 |
| VEHICLE_ID_MISMATCH (2) | goal의 `vehicle_id`가 Executor의 값과 다르다 | 접수 즉시 |
| BUSY (3) | 다른 goal을 실행 중이다 | 접수 즉시 |
| NOT_READY (4) | 항목을 시작하기 전에 기체가 준비되지 않았다(수신, 식별, EKF 준비). 이 goal은 setpoint와 명령을 보내지 않았다 | 준비 단계(발행 시작 전) |
| ARM_REJECTED (5) | arm이 거부되었거나 `arm_timeout` 안에 ARMED가 관측되지 않았거나, ARMED를 관측했으나 확인되지 않았다 | 준비 단계(arm) |
| MODE_SWITCH_FAILED (6) | 요청한 모드 전환이 확인되지 않았다(Offboard 신호 확인과 전환, 모드 명령 항목의 Land 전환과 RTL 전환, 취소와 종료 단계의 Hold, RTL 실패의 Land 경로). 지상 arm 진입에서는 arm 전까지 그 명령의 ack가 오지 않았거나 확인한 모드가 유지되지 않은 것도 포함한다 | 준비 단계, 모드 명령 항목, 정리, 공중 종료 단계 |
| ITEM_TIMEOUT (7) | 항목이 `timeout` 안에 완료되지 않았다 | 항목(setpoint 항목은 정리를 거친다) |
| FAILSAFE (8) | 비행제어의 failsafe가 관측되었거나 공중 disarm이 관측되었다 | 비행 중 감시(준비 단계의 ARMED 관측 뒤와 공중 Offboard 진입의 발행 시작 뒤 포함), 모드 명령 항목, 정리, 공중 종료 단계 |
| EXTERNAL_MODE_CHANGE (9) | Executor가 요청하지 않은 모드 변화가 failsafe 없이 관측되었다 | 비행 중 감시, 모드 명령 항목(확인한 모드를 확인한 뒤) |
| TARGET_LOST (10) | TRACK_ENTITY 항목에서 표적 표본이 `target_timeout`을 넘겨 오지 않았다(유효 표본을 받은 적이 없거나 마지막 유효 표본이 묵었다). 표적 쪽의 문제이고 기체는 정상이다 | TRACK_ENTITY 항목(정리를 거친다) |
| LINK_LOST (11) | `vehicle_status`가 `link_timeout` 동안 오지 않았다 | 비행 중 감시, 모드 명령 항목, 정리, 공중 종료 단계 |
| PRECONDITION_FAILED (12) | 항목을 시작할 때 그 항목의 시작 조건이 맞지 않았다(TAKEOFF는 지상 DISARMED, `[LAND]`와 `[RTL]`은 공중 ARMED, 공중 Offboard 진입은 공중 ARMED이고 AUTO_LOITER이며 failsafe 없음이 조건). 이 goal은 setpoint와 명령을 보내지 않았다 | 준비 단계(발행 시작 전) |
| DISARM_FAILED (13) | 취소 처리 중 지상에서 보낸 disarm이 제한 시간 안에 확인되지 않았고 기체가 arm 상태로 남았을 수 있다 | 취소의 정리 |
| EXTERNAL_DISARM (14) | setpoint 항목 실행 중이거나 그 앞의 준비 중(지상 arm 진입은 ARMED를 처음 관측한 뒤, 공중 Offboard 진입은 발행을 시작한 뒤)에 Executor가 보내지 않은 disarm이 지상에서 failsafe 없이 관측되었다. 원인은 판정하지 않는다 | 비행 중 감시 |
| INTERNAL (255) | Executor 쪽 문제로 끝났다: 발행을 시작한 뒤의 식별 불일치, 명령에 실을 PX4 시각을 만들 수 없음(공중 종료 단계 포함), Executor의 종료(lifecycle shutdown, error)와 종료 뒤의 goal. 끝난 뒤 기체 상태를 보장하지 않는다 | 어디서나 |

- EXTERNAL_MODE_CHANGE와 EXTERNAL_DISARM의 "external"은 "Executor가 보내지 않은"이라는 뜻이고 외부 주체가 있었다는 판정이 아니다. Executor가 아는 것은 "`failsafe`가 false인데 Executor가 요청하지 않은 변화"뿐이다. EXTERNAL_DISARM에는 외부 명령(GCS, 다른 노드)뿐 아니라 PX4 자체의 disarm과 kill이 들어간다. 예: 기체가 떠오른 뒤 어떤 이유로 지면에 내려앉아 PX4가 착지 자동 disarm(`COM_DISARM_LAND`)을 하면 외부 주체 없이 EXTERNAL_DISARM이 나온다(미확인: Offboard position setpoint를 유지하는 중에 착륙 판정이 서는 경로는 실측하지 않았다). 소비자는 이 reason을 "Executor 밖의 원인으로 지상 disarm됨"으로 읽고, 다음 동작은 아래 "끝난 뒤 기체 상태"로 정한다.
- FAILSAFE와 EXTERNAL_DISARM은 같은 사건이 관측 시점에 따라 어느 쪽으로도 나올 수 있다(순위 5의 이력 구간). 그래서 소비자는 둘의 다음 동작을 다르게 두지 않고, reason 이름을 운용자 개입의 근거로 표시하지 않는다.
- MODE_SWITCH_FAILED와 DISARM_FAILED를 나눈 이유: 끝난 뒤 기체 상태가 다르다. Hold 실패는 Executor가 Land를 보내 기체가 내려오는 중이고, 지상 disarm 실패는 기체가 지상에 arm으로 남는다. RTL 실패의 지상 분기에서 disarm이 확인되지 않으면 MODE_SWITCH_FAILED로 끝난 기체가 지상 ARMED로 남는다(`detail`에 적는다. 공중 Offboard 진입의 준비 단계 실패의 지상 분기도 같다). EXTERNAL_MODE_CHANGE와 EXTERNAL_DISARM도 같은 이유로 나눈다(앞은 보통 공중 ARMED, 뒤는 지상 disarm).

### 끝난 뒤 기체 상태

goal이 끝난 시점의 기체 상태다. 소비자(Fleet, 운용자, 통합 테스트)가 다음 동작을 정하는 근거다. 표의 상태는 Executor가 끝낼 때 기대하는 상태이고, 소비자는 다음 미션 전에 `vehicle_status`와 `landed`(Phase 2부터는 `VehicleState`)로 실제 상태를 확인한다. "근거"의 [실측]은 SITL에서 관찰한 것, [소스]는 PX4 v1.17.0 원문으로 확인한 것, [단위 테스트]는 기체 없이 노드나 core의 단위 테스트로 확인한 것, 미확인은 그 경로를 실측하지 않아 지금 동작을 적은 것이다.

| 끝난 방식 | 기체 상태 | 근거 |
| --- | --- | --- |
| SUCCEEDED(마지막 항목 LAND) | 지상 DISARMED(완료 조건) | [실측] 시나리오 A, D |
| SUCCEEDED(마지막 항목 RTL) | 지상 DISARMED(완료 조건. 귀환한 home 위에서 착륙한 뒤) | 구현 규칙(완료 조건). 시나리오 F3, F4가 본다 |
| SUCCEEDED(마지막 항목이 setpoint 항목) | 공중 Hold(ARMED, AUTO_LOITER, `landed` false) 또는 지상 DISARMED(마지막 목표가 지면에 닿아 PX4가 disarm했거나 종료 단계가 지상 DISARMED를 확인한 경우. `detail` "ended on ground"). 지상 ARMED는 SUCCEEDED의 끝 상태가 아니다. 공중 Hold로 끝난 기체는 스스로 내려앉지 않는다. 내리려면 `[LAND]`나 `[RTL]` 미션을 보낸다 | [소스] 아래 "공중에서 끝나는 미션". [실측] 시나리오 D가 Hold 상태를 본다. 시나리오 F2가 이 종료를 돈다 |
| CANCELED(공중 분기) | Hold(AUTO_LOITER, ARMED, `landed` false). 스스로 내려앉거나 disarm되지 않는다. 내리려면 `[LAND]` 미션을 보낸다 | [실측] 시나리오 D(5 m), 이륙 ramp 중과 0.5 m 호버(60 s까지 관찰) |
| CANCELED(지상 분기) | 지상 DISARMED | [실측] PX4에 직접 보낸 이륙 직후의 지상 setpoint와 disarm(spoolup, rampup 대역 모두 지상 DISARMED). Executor 경유는 단위 테스트 |
| CANCELED(상태 표본 없이 끝남) | 보장하지 않는다(이 goal은 아무것도 보내지 않았다) | 미확인 |
| 지면 바로 위에서 Hold로 끝난 CANCELED 또는 ITEM_TIMEOUT | ARMED, `landed` false인 채 지상이나 지면 근처에 머문다. 높이가 약 0 m여도 Hold 중이라 모터가 돈다. 스스로 disarm되지 않는다. `landed`와 `nav_state`로는 낮은 높이의 Hold와 같고, 지상에 arm으로 남은 상태(`landed` true. DISARM_FAILED 뒤)와는 `landed`로 갈린다. 이어 보낸 `[LAND]` 미션은 시작 조건을 통과한다 | [실측] 이륙 ramp 중, 0.5 m 호버, 이륙 직후 취소의 경계 1회(60 s 관찰). 같은 상태에서 직접 보낸 NAV_LAND는 disarm까지 갔다. Executor가 보낸 `[LAND]`는 미확인 |
| INVALID_MISSION, VEHICLE_ID_MISMATCH, BUSY | 이 goal은 기체에 아무것도 보내지 않았다. 기체 상태는 이 goal과 무관하다(BUSY이면 실행 중인 goal이 그대로 돈다) | INVALID_MISSION, VEHICLE_ID_MISMATCH는 [실측] 시나리오 B, C(goal 뒤 5 s 동안 ARMED 없음). BUSY는 [단위 테스트] `idsim_mission`의 `ExecutorNodeTest.SecondGoalIsBusy`(두 번째 goal이 feedback 0건으로 ABORTED, REASON_BUSY이고 첫 goal은 계속된다)와 `ScreenGoal.OrderIsIdThenInvalidThenBusy` |
| NOT_READY, PRECONDITION_FAILED | 이 goal은 기체에 아무것도 보내지 않았다. 기체는 있던 상태 그대로다 | 구현 규칙(발행 시작 전에만 쓴다) |
| ARM_REJECTED | 정리를 거친다. arm을 보냈으므로 지상 disarm 분기: 보통 지상 DISARMED. disarm이 확인되지 않았으면 `detail`에 적고 지상에 arm으로 남았을 수 있다. 공중이 되었으면 Hold 또는 Land 진행 중 | 정리 분기의 PX4 쪽 사실은 [실측](이륙 직후 취소의 재실측). 이 reason으로 끝나는 경로는 SITL에서 돌리지 않았다(단위 테스트) |
| MODE_SWITCH_FAILED(준비 단계, 지상 arm 진입) | arm 전이므로 지상 DISARMED. 발행은 멈춰 있다. `nav_state`는 OFFBOARD로 남을 수 있으나 DISARMED라 해가 없고 다음 TAKEOFF를 막지 않는다. 대기 구간의 실패도 같다 | 미확인. 보수적 동작: 발행 중단만 한다 |
| MODE_SWITCH_FAILED(준비 단계, 공중 Offboard 진입) | 정리를 거친다. 보통 공중 Hold(Hold 실패 뒤에는 Land 진행 중일 수 있다). 지상 ARMED이면 disarm 분기를 거쳐 지상 DISARMED이고, disarm이 확인되지 않았으면 `detail`에 적고 지상에 arm으로 남을 수 있다. 지상 DISARMED이면 정리할 것이 없어 그대로다 | 정리 분기는 취소와 같다. 이 진입의 실패 경로는 SITL에서 돌리지 않았다(단위 테스트) |
| MODE_SWITCH_FAILED(LAND 항목) | 공중. NAV_LAND 재전송과 발행이 멈춰 있다. OFFBOARD였으면 PX4의 offboard 손실 동작(Land)이 내리고, `[LAND]` 미션이면 있던 모드(보통 Hold)에 남을 수 있다 | 미확인. 보수적 동작: 발행 중단, Hold를 보내지 않는다 |
| MODE_SWITCH_FAILED(RTL 항목) | Land fallback 뒤 끝난다. 공중이면 NAV_LAND를 보냈고 보통 AUTO_LAND로 내려오는 중이며 PX4가 착지 뒤 자동 disarm한다. 지상이면 disarm 분기를 거쳐 보통 지상 DISARMED이고, 확인되지 않은 것(AUTO_LAND, disarm)과 정리의 상한, 상태 끊김은 `detail`에 적는다. 지상 분기에서 disarm이 확인되지 않으면 지상에 arm으로 남을 수 있다 | 정리 분기의 PX4 쪽 사실은 취소와 같다. RTL 거부와 미확인 경로는 SITL에서 돌리지 않았다(단위 테스트) |
| MODE_SWITCH_FAILED(취소. Hold 실패나 공중의 상한) | 공중. Executor가 NAV_LAND를 보냈고 보통 AUTO_LAND로 내려오는 중이며 PX4가 착지 뒤 자동 disarm한다. AUTO_LAND를 확인하지 못했으면 `detail`에 적고, Hold를 관측한 뒤였으면 NAV_LAND 유실 시 Hold로 남는다 | [소스] NAV_LAND는 force로 요청되어 모드 가용성 검사를 우회한다. 거부(TEMPORARILY_REJECTED) 경로는 소스에 남아 있고(`Commander.cpp` 1106-1109행), force 요청에서 거부되는 조건은 확인하지 않았다(미확인). 그래서 `mode_confirm_timeout` 안에 AUTO_LAND가 보이지 않아도 끝내는 방어를 둔다. 경로는 미확인(위치 무효에서 Hold가 거부되는 경우를 실측하지 않았다) |
| ITEM_TIMEOUT(setpoint 항목), TARGET_LOST | 취소와 같은 정리를 거친다: Hold(공중), 지상 DISARMED, 또는 Hold 실패 뒤 Land 진행 중. 확인되지 않은 것은 `detail`에 적는다. TARGET_LOST는 표적이 사라졌을 뿐 기체는 정상이므로 Hold로 남는다. arm을 보내지 않은 공중 Offboard 진입 미션이 지상 DISARMED이면 정리할 것이 없어 그대로다 | 정리 분기는 취소와 같다. 이 reason으로 끝나는 경로는 SITL에서 돌리지 않았다(단위 테스트) |
| ITEM_TIMEOUT(모드 명령 항목) | 공중이거나 착륙 중. 발행과 명령 재전송이 멈춰 있고 PX4가 착륙이나 귀환과 착륙을 이어 가거나(확인한 모드를 확인한 뒤, 또는 OFFBOARD였으면 offboard 손실 Land) 한 항목 미션이면 있던 모드에 남을 수 있다. 지상에 ARMED로 남았으면 `detail`에 적는다 | 미확인. 보수적 동작: Hold를 보내지 않는다 |
| FAILSAFE | PX4의 failsafe 동작 중(이 프로젝트의 SITL 파라미터에서 offboard 손실은 Land)이거나 disarm 상태(공중 disarm이면 추락했을 수 있다). Executor는 발행을 멈췄고, 이륙 이력이 없는 지상 arm이면 disarm을 한 번 보냈다 | [소스] failsafe 중의 발행 재개는 기체를 Offboard로 되돌린다([실측] 1회). 이 reason으로 끝나는 경로는 SITL에서 돌리지 않았다 |
| EXTERNAL_MODE_CHANGE | 다른 주체가 고른 모드의 ARMED. Executor는 발행을 멈췄고, 이륙 이력이 없는 지상 arm이면 disarm을 한 번 보냈다(넘겨받은 쪽이 비행을 원하면 다시 arm한다) | 미확인 |
| EXTERNAL_DISARM | 지상 DISARMED | 미확인(지상 disarm 뒤의 `nav_state`는 확인된 사실이 아니다. 판정은 `nav_state`를 보지 않는다) |
| LINK_LOST | 알 수 없다. Executor는 발행을 멈췄고 이륙 이력이 없는 지상 arm이면 disarm을 한 번 보냈다. 공중 종료 단계의 지상 대기에서 대비책 disarm을 이미 보낸 뒤였으면 disarm을 한 번 더 보냈다. OFFBOARD였으면 PX4가 offboard 손실 동작으로 들어간다 | 미확인 |
| DISARM_FAILED | 지상(`landed` true)에 ARMED로 남았을 수 있다. 이륙 이력이 없으면 PX4가 스스로 disarm하지 않는다. 그 기체는 누군가 disarm할 때까지 TAKEOFF와 `[LAND]` 미션 모두 PRECONDITION_FAILED다 | [소스] `COM_DISARM_PRFLT=-1`. 실측 없음 |
| INTERNAL | 보장하지 않는다. 식별 불일치와 Executor의 종료에서는 arm을 보낸 goal이면 확인 없이 disarm을 한 번 보낸다. PX4 시각을 만들 수 없으면(공중 종료 단계 포함) 명령을 보내지 못한다. 어느 쪽인지 `detail`에 적는다("disarm sent once, not confirmed; vehicle may remain armed on ground" 등). 시각을 만들지 못한 종료의 `detail` 꼬리는 그 tick의 최신 `landed`로 가른다: true이면 `vehicle state unknown, may remain armed on ground`, false이면 `vehicle state unknown, may remain armed in air`, 표본이 없으면 `vehicle state unknown`. 정리 중 Hold인 기체는 Offboard 손실이 걸리지 않아 Hold로 남는다 | 미확인 |
| 공중 종료 단계의 MODE_SWITCH_FAILED(Land 경로, 정리의 상한) | 취소의 Hold 실패 행과 같은 상태(공중. Executor가 NAV_LAND를 보냈고 보통 AUTO_LAND로 내려오는 중이다)이거나 지상(상한에서 disarm 1회를 보냈고 확인되지 않았다) | 취소의 Hold 실패 행과 같다. 이 경로는 SITL에서 돌리지 않았다(단위 테스트) |
| goal 응답 없음, action server 없음 | 알 수 없다("수락 정책" 절). 기체 상태로 확인한 뒤에만 다음 goal을 보낸다 | - |

### feedback

- Executor는 실행 중인 goal에 phase나 항목이 바뀐 tick과 항목이 완료된 tick에 바로, 그 밖에는 약 2 Hz로 feedback을 낸다. 주기는 계약이 아니다. 즉시 끝나는 goal(VEHICLE_ID_MISMATCH, INVALID_MISSION, BUSY, 종료 뒤의 INTERNAL)은 feedback이 없다.
- `stamp`는 그 feedback을 만든 tick의 입력 시각이다. Executor가 그 tick에서 경과 시간(timeout, `duration`)을 잰 ROS 시각과 같은 값이다. 명령에 싣는 PX4 timestamp와는 따로 읽은 값이라 다를 수 있다.
- 준비 단계의 feedback은 `item_index` 0, `item_type`은 첫 항목의 type, `phase`는 `PHASE_PREPARING`이다.

| phase | 언제 |
| --- | --- |
| `PHASE_PREPARING` (1) | 준비 단계(수신과 식별, Offboard 진입, 지상 arm 진입의 arm). 준비 단계 실패의 정리 중 |
| `PHASE_EXECUTING` (2) | setpoint 항목 실행 중. 그 항목의 ITEM_TIMEOUT과 TARGET_LOST 정리 중. 공중 종료 단계 중 |
| `PHASE_WAITING_MODE` (3) | 모드 명령 항목(LAND, RTL)에서 모드 전이와 완료를 기다리는 중. RTL 실패의 정리 중 |
| `PHASE_CANCELING` (4) | 취소 요청 뒤 정리 중 |

### 공중에서 끝나는 미션

고정 상태: 고정.

마지막 항목이 setpoint 항목(TAKEOFF, GOTO, TRACK_ENTITY, LOITER)인 미션은 그 항목이 완료된 tick에 `items_completed`를 항목 수 N으로 올리고 종료 단계에 들어간다. 종료 단계는 발행을 유지한 채 Hold를 재전송하고, Hold를 처음 관측한 tick에 발행을 멈춘다. 종료 단계 중 feedback의 `phase`는 `PHASE_EXECUTING`이고 `item_index`는 마지막 항목이며 result의 `last_item_index`는 N-1이다. 종료 단계 중의 cancel은 결과를 바꾸지 않는다.

- SUCCEEDED(Hold)는 ARMED이고 AUTO_LOITER이고 그 tick의 최신 `landed`가 false인 표본 3회 연속일 때만이다. 지상에서 Hold가 받아들여져도 세지 않는다. 지상의 Hold는 IDLE setpoint만 내고([소스] `loiter.cpp` 77-95행) 이륙 이력이 있는 기체는 모드와 무관하게 `COM_DISARM_LAND` 뒤 스스로 disarm하므로([소스] `Commander.cpp` 2279-2306행), 지상 Hold 3회를 SUCCEEDED로 세면 Hold라고 보고한 기체가 곧 지상 DISARMED가 되어 소비자의 다음 공중 시작 미션이 PRECONDITION_FAILED가 된다.
- 종료 단계는 공중 분기, 공중에서의 Hold 실패 뒤 Land 경로, 지상 대기를 쓴다. 취소의 지상 분기는 쓰지 않는다. 지상 대기는 Hold 거부나 `hold_confirm_timeout`이 지상에서 왔을 때 들어간다. NAV_LAND를 보내지 않고, 모드 명령 항목의 착지 뒤 규칙(`land_disarm_fallback_delay`가 지나면 강제가 아닌 disarm을 재전송한다)으로 지상 DISARMED를 기다린다. 지상으로 들어온 기체가 곧 스스로 disarm할 수 있으므로 지상에서 Hold 거부를 실패로 보고하지 않고, 이륙 이력이 없어 자동 disarm되지 않는 기체는 대비책 disarm이 정해진 상태로 보낸다. 이 disarm의 실패는 상한의 MODE_SWITCH_FAILED로 끝나고 DISARM_FAILED를 내지 않는다(그 reason의 고정 의미는 "취소 처리 중"이다).

| 종료 단계의 관측 | 결과 |
| --- | --- |
| ARMED, AUTO_LOITER, `landed` false 3회 연속 | SUCCEEDED(Hold) |
| 지상 DISARMED 3회 연속(disarm 분류의 고정 규칙으로 지상). 분기(Hold, Land 경로, 지상 대기)를 가리지 않는다 | SUCCEEDED, `detail` "ended on ground". 명령을 보내지 않는다 |
| 공중 DISARMED | ABORTED, FAILSAFE |
| 상태 끊김 | ABORTED, LINK_LOST. 그 tick의 분기가 지상 대기이고 대비책 disarm을 이미 보냈으면 강제가 아닌 disarm을 한 번 더 보낸다. 대비책 전이면 명령을 보내지 않는다(PX4 자동 disarm을 기다리는 중이다) |
| Hold 거부 ack 또는 `hold_confirm_timeout`, 그 tick에 공중 | Land 경로: NAV_LAND를 재전송하고 AUTO_LAND를 처음 관측하거나 `mode_confirm_timeout`이 지나면 ABORTED, MODE_SWITCH_FAILED. `items_completed`는 N |
| Hold 거부 ack 또는 `hold_confirm_timeout`, 그 tick에 지상 | 지상 대기(결과 없음) |
| 지상 대기 중 `landed` true, ARMED가 `land_disarm_fallback_delay` 이어짐 | 강제가 아닌 disarm을 재전송한다(결과 없음) |
| 지상 대기 중 `landed`가 false로 바뀜 | Land 경로(이 정리에서 Hold가 한 번 실패했으므로) |
| 정리의 상한, 공중 | NAV_LAND 1회 뒤 ABORTED, MODE_SWITCH_FAILED |
| 정리의 상한, 지상(ARMED이고 `landed` true, 또는 분류가 지상인 DISARMED) | disarm 1회 뒤 ABORTED, MODE_SWITCH_FAILED |

- 지상 DISARMED 3회의 계수는 종료 단계 전체에 하나이고 분기가 바뀌어도 이어진다. Land 경로에서 AUTO_LAND를 보기 전에 지상 DISARMED 3회가 되어도 SUCCEEDED다. 결과는 Hold가 실패한 tick이 아니라 단계가 끝나는 tick의 관측으로 정한다(취소의 Land 경로가 지상 분기를 거쳐 CANCELED로 끝날 수 있는 것과 같은 방향이다). 대비책 disarm을 보내기 전에는 일반 계수로, 보낸 뒤에는 "시간 기준" 절의 확인 함수로 세고, 그 뒤 Land 경로로 옮겨도 확인 함수를 유지한다.
- 지상 DISARMED를 보는 동안의 규칙: disarm 분류가 지상인 동안(첫 지상 DISARMED 표본부터 다음 ARMED 표본 전까지. 식별 불일치 tick은 분류를 바꾸지 않는다)에는 분기의 거부 ack, 분기의 기한(`hold_confirm_timeout`, Land 경로의 `mode_confirm_timeout`), 분기 이동, AUTO_LAND 관측을 보지 않는다. 그 동안 보는 것은 상태 끊김, 정리의 상한, 지상 DISARMED 3회뿐이다. 이유: [소스] DISARMED에서는 TERMINATION 말고는 모드 변경이 받아들여져 Hold 거부 ack가 나오지 않고(`UserModeIntention.cpp` 55, 71-74행, `Commander.cpp` 913-928행) NAV_LAND는 force로 요청되어 DISARMED에서도 받아들여지므로(`Commander.cpp` 1093-1104행), disarm 직후 처리된 재전송이 `nav_state`가 AUTO_LAND인 DISARMED 표본을 만들 수 있다([추정]). 이 표본을 AUTO_LAND 관측으로 세면 결과가 재전송 위상에 따라 갈린다. 첫 지상 DISARMED 표본의 tick에 발행을 멈추고 대기 중인 명령(Hold, NAV_LAND, 대비책 disarm)을 지운다. ARMED 표본이 다시 오면 지상 DISARMED 계수는 0으로 돌아가고 분기의 판정을 원래 기준 시각으로 이어 간다. 지운 명령의 재전송은 되살리지 않는다.
- 같은 tick의 만료와 확인은 종료 단계에서 두 쌍에 적용한다: `hold_confirm_timeout`과 Hold 3회째(만료가 이겨 Land 경로로 간다), 정리의 상한과 모든 확인(Hold 3회째, 지상 DISARMED 3회째. 상한이 이겨 ABORTED다). 분기의 기한은 그 분기가 기다리던 것(Hold 확인, AUTO_LAND 관측)의 기한이고 지상 DISARMED 3회의 기한이 아니므로 둘은 겹치지 않는다. 그래서 지상에서 `hold_confirm_timeout`이 지나는 tick에 지상 DISARMED 3회째가 오면 지상 대기를 거치지 않고 그 tick에 SUCCEEDED이고, Land 경로의 `mode_confirm_timeout` tick에 3회째가 와도 SUCCEEDED다. Hold 3회째와 같은 tick의 Hold 거부 ack는 거부가 먼저다. Hold를 관측한 뒤 3회 확인 전에 온 거부 ack는 Hold인 기체를 Land 경로로 보낸다(취소와 같다).
- 정리의 상한은 "정리의 상한" 절의 식 하나이고 종료 단계도 같이 쓴다. 지상과 공중은 그 tick의 신뢰 표본으로 정한다.
- 종료 단계에서 Px4Timestamp를 만들지 못하면 그 tick의 출력을 버리고 ABORTED, REASON_INTERNAL로 끝난다. `items_completed`는 N이고 기체 상태는 보장하지 않는다(지상이나 공중에 ARMED로 남을 수 있다. `detail` 꼬리는 "끝난 뒤 기체 상태"의 INTERNAL 행).
- 발행: 지상 대기에서 아직 OFFBOARD이고 발행 중이면 setpoint를 지상 setpoint로 바꾼다. 첫 DISARMED 표본에서 발행을 멈춘다. 종료 단계에 지상 ARMED로 들어가도 같은 규칙이다: Hold를 보내고, 지상의 Hold 관측은 세지 않으며, 기다리는 근거는 PX4 자동 disarm(`COM_DISARM_LAND`)이다. 그래서 공중에서 끝나는 미션의 SUCCEEDED 뒤 기체 상태는 "공중 Hold" 또는 "지상 DISARMED"이고 "지상 ARMED"는 없다.
- Hold 지점은 마지막 setpoint가 아니라 Hold로 바뀐 순간의 위치에 제동 거리를 더한 점이다([소스] `loiter.cpp` 111-112행). 마지막 항목이 표적 추종이면 표적 쪽으로 앞선다.
- 마지막 setpoint 항목의 목표가 지면 높이이면 항목 실행 중 착지하고 `COM_DISARM_LAND` 뒤 PX4가 disarm할 수 있다. 항목 완료와 이 disarm 가운데 무엇이 먼저 오는지는 경합이고, disarm이 먼저면 실행 중의 지상 disarm 분류(비행 중 감시 순위 5)로 끝난다. 계약은 지면 높이 목표의 결과를 보장하지 않는다. world ENU z는 지면 높이가 아니고 Executor는 지형을 모르므로 마지막 항목의 높이 하한을 검증하지 않는다.
- 끝없는 Hold: SITL에서는 배터리와 failsafe가 닿지 않아 Hold로 영원히 머문다. 끝점이 겹치지 않게 하는 것은 소비자(Phase 3 Fleet 계획)의 책임이다.

### 미확인 목록

아래는 실측하지 않은 경계 상황이다. 계약은 지금 동작을 기본으로 두며, 소비자는 이 경우의 기체 상태를 계약 문장으로 가정하지 않고 `vehicle_status`와 `landed`로 확인한다.

| 경계 상황 | 지금의 동작(보수적 기본) |
| --- | --- |
| Land 모드 하강 중 지면 가까이(약 0.3 m 아래)에서의 취소 | 분기 규칙 그대로(공중이면 Hold). PX4의 지면 접촉 판정이 이미 서 있으면 Hold로 CANCELED된 뒤 스스로 내려앉아 disarm되고, 이어 보낸 `[LAND]`가 PRECONDITION_FAILED일 수 있다 |
| Hold로 끝난 뒤 60 s 이후의 기체 동작 | 아무것도 보내지 않는다. 내리는 것은 취소를 요청한 쪽의 책임이다 |
| 높이 0.06 m와 0.37 m 사이에서의 Hold | 분기 규칙 그대로 |
| 지면 근처 Hold에서 Executor가 보낸 `[LAND]` 미션 | `[LAND]` 미션의 정상 경로 그대로 |
| 이륙 직후 취소에서 첫 disarm이 유실되어 재전송이 `landed` false 뒤에 처리되는 경우 | 지상 분기에서 공중 분기로 넘어가 지상 setpoint를 유지한 채 Hold. 그 뒤 정리의 상한 |
| 정리 중 failsafe 동작 중인 기체에 Hold를 보내는 것 | 분기 규칙 그대로(Hold가 failsafe 동작을 사용자 넘겨받기로 덮는다. offboard 손실 failsafe와 Land 중의 Hold는 받아들여지는 것을 확인했고, 그 밖의 failsafe는 확인하지 않았다) |
| 위치 추정이 무효라 Hold가 거부되는 경우 | Hold 거부 ack이거나 `hold_confirm_timeout`이면 Land 경로 |
| 아무것도 보내지 않은 goal의 취소가 Hold나 disarm을 보내는 것 | 분기 규칙 그대로("취소" 절) |
| 감시 표 순위 5에서 지상 disarm 뒤의 `nav_state` | 판정에 쓰지 않는다(arming 행이 모드 행보다 앞) |
| Offboard position setpoint 중에 착륙 판정이 서서 PX4가 착지 자동 disarm하는 경우 | 감시 표 순위 5, EXTERNAL_DISARM |
| arm 상태에서 신호 없는 Offboard 요청 | 준비 단계는 arm 전에 Offboard를 요청하므로 이 경로를 쓰지 않는다 |
| 지면 근처 Hold에서 스스로 disarm되지 않는다는 관찰의 범위(이륙 ramp 중과 0.5 m 호버 밖) | 위 CANCELED 문장 그대로 |
| 공중 Offboard 진입에서 첫 OFFBOARD 표본 뒤에 PX4가 스스로 AUTO_LOITER로 되돌아가는 길이 있는지(소스로는 없고 완전성은 추정이다) | 다른 주체의 결정으로 보고 순위 7이나 8로 끝낸다. 거짓 종료여도 명령 없이 Hold인 기체를 두고 끝난다 |
| 공중 Offboard 진입에서 첫 OFFBOARD 표본 전에 다른 주체가 지정한 Hold | 전환 전의 Hold와 가를 수 없어 면제와 재전송이 이어진다 |
| RTL 항목 중의 취소가 보낸 Hold가 AUTO_RTL에서 받아들여지는지 | Hold를 보낸다. 거부되면 Hold 실패의 Land 경로가 덮는다 |
| RTL 명령의 TEMPORARILY_REJECTED가 `mode_confirm_timeout` 안에 풀리는지 | 풀리기를 기다리지 않고 거부 ack에 실패 fallback으로 간다 |
| TAKEOFF `height_m`이 float32 범위 안이지만 매우 큰 값(예 1e30)일 때 PX4의 수직 제어 | 상한을 두지 않는다. float32 범위 밖이면 지상에서 setpoint가 나가지 않아 준비 단계의 MODE_SWITCH_FAILED로 끝난다 |
| 좌표 상한(world 성분 1e5 m) 근처의 실제 비행 | 상한 안의 값은 float32 술어와 PX4의 수평 속도 정규화에 닿지 않는 것으로 계산했다. 비행은 재지 않았다 |
| Executor 컨테이너를 goal 실행 중에 멈췄을 때 종료 사건이 구독자에게 오는지 | Executor는 종료 처리에서 goal을 ABORTED, REASON_INTERNAL로 끝내고 종료 사건을 낸다. 오지 않으면 읽는 쪽은 결과 미상으로 다룬다 |
| 비행 중 GPS 상실(전역 기준이 유효하지 않게 되는 경우) | 정하지 않았다. GPS가 항상 수신된다고 가정한다. Executor와 PX4가 이때 어떻게 끝나는지는 확인하지 않았다 |

### 참고: 노드 파라미터

필수 params(기본값 없음)는 `vehicle.id`, `vehicle.ns`, `vehicle.sysid`와 `world.origin.lat`, `world.origin.lon`, `world.origin.alt`다(누락, 타입 불일치, 비유한, 범위 밖이면 configure 실패. "기체 식별과 네임스페이스" 절). 시간 값의 기본값(ROS 시각, 노드 파라미터. 계약이 아니다). 바꾸면 그 값으로 끝나는 분기의 시각만 달라지고 분기와 결과는 그대로다. 명령의 source 값은 "VehicleCommand" 절의 source 표에 있다.

| 이름 | 기본값 | 덮는 것 |
| --- | --- | --- |
| `ready_timeout` | 30 s | 준비 단계의 수신, 식별, EKF 준비(goal 접수 시각부터) |
| `offboard_signal_timeout` | 2 s | 발행 10회와 신호 확인(발행 시작부터) |
| `mode_confirm_timeout` | 3 s | Offboard 확인(지상 arm 진입은 확인 뒤 ack까지), 모드 명령 항목의 Land 확인과 RTL 확인, Hold 실패 뒤 Land 경로, 지상 disarm 확인, 첫 ARMED 관측 뒤의 arm 확인 |
| `arm_timeout` | 5 s | arm을 처음 보낸 시각부터 ARMED를 처음 관측할 때까지 |
| `hold_confirm_timeout` | 3 s | 취소와 공중 종료 단계의 Hold 확인(Hold를 처음 보낸 시각부터) |
| `link_timeout` | 2 s | `vehicle_status` 끊김 판정. `mode_confirm_timeout`보다 짧아야 한다(지상 disarm 분기에서 표본이 아예 없으면 LINK_LOST가 먼저다) |
| `land_disarm_fallback_delay` | 5 s | 모드 명령 항목의 대비책 disarm과 공중 종료 단계의 지상 대기에서 대비책 disarm까지의 지연 |
| `command_resend_period` | 0.5 s | 확인을 기다리는 명령의 재전송 주기 |
| `target_timeout` | 1.0 s | TRACK_ENTITY의 표적 소실 판정(유효 표본이 없으면 항목 시작부터, 있으면 마지막 유효 표본의 `header.stamp`부터). `COM_OF_LOSS_T`와 무관하다 |
| `target_fresh_age` | 0.1 s | 표적 표본이 신선하다고 보는 나이 상한(표적 발행 간격 0.05 s의 두 배). `target_timeout`보다 작아야 하고 둘 다 양수여야 하며 configure가 어긴 값을 거부한다 |
| 정리의 상한 | 12 s | 파라미터가 아니다. `max(hold_confirm_timeout + 3 x mode_confirm_timeout, hold_confirm_timeout + land_disarm_fallback_delay + mode_confirm_timeout)` |

## MissionEvent

고정 상태: 고정 전(Phase 2 완료에 고정).

토픽 `/<vehicle_id>/mission_event`. 미션 실행의 접수와 종료 기록이다. rosbag2(Jazzy)는 action의 goal과 result를 기록하지 않으므로, 기록물에서 미션 id와 결과를 읽을 일반 토픽을 따로 둔다. 정본은 action(GoalStatus와 result)이고 이 메시지는 기록과 관찰을 위한 사본이다. 소비자는 기록물 인덱스(Phase 2), 통합 테스트, 지상의 구독자다. 지상의 어느 컴포넌트가 구독하는지와 기록기의 위치는 정하지 않았다. Fleet은 배분 판단에 쓰지 않는다.

| 필드 | 의미 |
| --- | --- |
| `stamp` | 사건 시각. Executor 노드 시계의 ROS 시각이고 벽시계가 아니다(아래 발행 규칙) |
| `vehicle_id` | 발행한 Executor의 `vehicle_id`. 토픽 네임스페이스와 같다. VEHICLE_ID_MISMATCH로 끝난 goal에서도 Executor 자신의 값이고, goal에 적힌 값은 `detail`에 있다 |
| `mission_id` | goal에 적힌 값 그대로. 검증에 실패한 값일 수 있다 |
| `goal_id` | action goal의 UUID(16바이트, UUID의 `uuid` 필드와 같은 순서). `_action/status`, `_action/feedback`의 goal id와 같다 |
| `status` | `STATUS_ACCEPTED`(1) 접수, `STATUS_SUCCEEDED`(4), `STATUS_CANCELED`(5), `STATUS_ABORTED`(6) 종료. 값은 `action_msgs/GoalStatus`의 같은 이름 상수와 같다(타입은 uint8) |
| `reason` | 종료 때 result의 `reason`. 접수 때는 REASON_NONE |
| `item_count` | goal의 항목 수 |
| `items_completed`, `last_item_index`, `detail` | 접수 때는 0, 0, 빈 문자열. 종료 때는 result와 같다 |

발행 규칙.

- Executor는 goal마다 접수 때(`handle_accepted` 진입) STATUS_ACCEPTED를 한 번, 종료 상태를 정했을 때 종료 사건을 한 번 낸다. 거절을 쓰지 않으므로 즉시 ABORTED로 끝나는 goal(BUSY 등)도 접수와 종료를 하나씩 갖는다. 종료 사건의 `status`, `reason`, `items_completed`, `last_item_index`, `detail`은 GoalStatus와 result와 같다(Executor 단위 테스트가 묶는다).
- `stamp`: 접수 사건과 즉시 종료의 종료 사건은 접수 callback에서 한 번 읽은 시각이라 서로 같다. 실행 중에 tick에서 정한 종료의 사건은 그 tick의 입력 시각이다(그 tick의 feedback `stamp`, Executor가 경과를 잰 시각과 같다). Executor의 종료(lifecycle shutdown, error)로 끝낸 goal의 사건은 종료할 때 읽은 시각이다.
- Executor가 실행 중에 죽거나 스택이 내려가면 접수 사건만 남는다. 읽는 쪽은 짝을 전제하지 않고, 종료 사건이 없는 접수를 결과 미상으로 다룬다.
- QoS는 "계약 토픽 QoS" 절의 사건 행이다.
- VOLATILE이므로 구독이 발행자와 맺어지기 전에 나간 사건은 오지 않는다. goal을 보내는 쪽이 사건도 받으려면 `mission_event` 구독을 action client보다 먼저, 같은 노드(같은 participant)에서 만든다. 이 순서를 어기면 접수 사건이 빠지는 것을 관찰했다. 구독 쪽의 `get_publisher_count() >= 1`은 goal 전의 확인으로 두되 사건 수신의 보장으로 쓰지 않는다. graph 조회는 QoS 대조에만 쓴다.
- 기록기(rosbag2 recorder)는 토픽을 주기적으로 찾아 늦게 구독하므로, goal을 보내는 쪽의 확인만으로는 기록기의 구독이 맺어졌다는 보장이 없다. 기록기가 맺어졌다는 신호와 그 뒤에 goal을 보내는 순서는 Phase 2에서 정한다. 기록기의 구독은 RELIABLE, VOLATILE을 명시 QoS override로 고정한다.

기록물 인덱스가 지킬 것(Phase 2).

- 실행 단위의 key는 (`vehicle_id`, `goal_id`)다. `mission_id`는 재사용될 수 있어 key로 쓰지 않는다. `item_count`, `items_completed`, `last_item_index`, `detail`은 표시용이다.
- 종료 사건이 없는 접수는 실패가 아니라 결과 미상이고, 그 실행의 기간의 끝은 기록물의 마지막 메시지 시각이다. 같은 기체에서 앞 접수의 종료 사건 없이 뒤의 접수가 나오면 앞 접수도 결과 미상이다(Executor가 재시작한 경우. BUSY로 끝난 둘째 goal은 자기 종료 사건을 가져 `goal_id`로 구분된다). 결과와 종료 시각 column은 미상 값을 허용한다.
- 필드를 바꾸면 type hash가 바뀌어 이전 fixture 기록물과 맞지 않으므로, 필드 변경이 필요하면 Phase 2 초반에 한다.

## GoToItem과 TrackEntityItem

고정 상태: 고정.

| 정의 | 필드 | 의미 |
| --- | --- | --- |
| `GoToItem` | `position` | world ENU 목표점(m). 각 성분의 절댓값은 1e5 m 이하다 |
| `GoToItem` | `acceptance_radius_m` | 3차원 거리 허용 오차(m). 0보다 크다 |
| `GoToItem` | `yaw` | 이동 중의 yaw |
| `TrackEntityItem` | `target_id` | 추종할 표적(`TargetState.target_id`) |
| `TrackEntityItem` | `offset` | world ENU(m). 표적 위치에 더한 점이 setpoint다. 0 벡터는 검증에서 거부한다(시뮬레이션 표적은 충돌이 없어 테스트에서 드러나지 않는다). 각 성분의 절댓값은 1e5 m 이하다 |
| `TrackEntityItem` | `acceptance_radius_m` | setpoint 점까지 이 거리 안에 들면 항목 완료. 0보다 크다 |
| `TrackEntityItem` | `yaw` | 추종 중의 yaw |

항목별 동작.

| 항목 | GOTO | TRACK_ENTITY |
| --- | --- | --- |
| setpoint 위치 | `position`을 매 tick 로컬 NED로 바꾼다 | 최신 유효 표적 위치에 `offset`을 더한 점을 매 tick 로컬 NED로 바꾼다. 유효 표본이 없는 동안 직전 setpoint 위치를 유지한다 |
| setpoint 속도 | 없음(NaN) | 그 tick의 표적 표본이 신선하고 `velocity_valid`가 true이면 표적 속도를 로컬 NED로 바꿔 feedforward로 싣는다. 아니면 없음 |
| 시작 대기 | 변환이 값 없음인 동안 직전 setpoint 유지 | 같다. 표적의 첫 유효 표본까지도 기다린다 |
| 완료 | 서로 다른 `vehicle_local_position` 표본(PX4 `timestamp`로 구분) 3개 연속, `xy_valid`와 `z_valid`, 3차원 거리 < `acceptance_radius_m` | 같은 조건. 그 tick의 표적 표본이 신선할 때만 센다. 신선하지 않은 tick은 완료 계수를 0으로 되돌린다 |
| 실패 | ITEM_TIMEOUT(정리를 거친다) | ITEM_TIMEOUT과 TARGET_LOST(둘 다 정리를 거치고 reason을 유지한다) |

- TRACK_ENTITY 계약 문장: setpoint는 표적 위치에 `offset`을 더한 점이다. 표적 표본이 신선하고 속도가 유효하면 표적 속도를 같은 setpoint에 feedforward로 싣는다. 그래서 일정 속도 표적에 대한 정상 추종 지연은 표본과 tick 지연 정도다(`target_fresh_age`에 tick 하나를 더한 것). 위치만 보내면 PX4 위치 제어는 순수 P 제어라([소스] `PositionControl.cpp` 124-138행, `MPC_XY_P` 0.95) 일정 속도 v의 목표를 약 1.05 s 뒤처져 따른다([추정] 선형 근사). `offboard_control_mode`는 position만 true인 채 그대로다. 표적 속도의 크기를 Executor가 자르지 않는다(수평과 수직 한계는 PX4 위치 제어가 적용한다).
- 속도는 그 tick의 끝 상태가 TRACK_ENTITY 항목인 tick에만 나간다. 정리로 들어가는 tick, 종료 단계, 다음 항목으로 넘어가는 tick의 setpoint에는 속도가 없다(고정점을 유지하는 단계에 feedforward가 남지 않게). 속도 변환이 값 없음인 tick은 속도만 싣지 않고 위치는 보낸다.
- 변환 값 없음: 기준이 무효이거나 결과가 `trajectory_setpoint`에 실을 수 없는 값(비유한 또는 float32 범위 밖)이면 점 변환은 값 없음이다("좌표계" 절). 값 없음인 tick은 직전 setpoint를 유지하고 완료의 연속을 끊는다(완료 계수가 0으로 돌아가고, 값을 다시 얻은 뒤 서로 다른 위치 표본 3개 연속을 처음부터 요구한다). 그래서 점 변환이 계속 값 없음인 항목은 발행을 끊지 않고 ITEM_TIMEOUT과 그 정리로 끝나며, 항목 시작부터 한 번도 값을 얻지 못했으면 `detail`에 그 사실을 적는다. 연속을 끊는 것은 도달을 늦출 뿐 거짓 완료를 만들지 않는다.
- GOTO와 TRACK_ENTITY는 PX4 위치 추정의 전역 기준(`xy_global`, `z_global`)이 유효해지기 전에는 시작하지 않는다(변환이 값 없음이다). 기다리는 동안에도 항목 `timeout`이 흐르고, 넘기면 ITEM_TIMEOUT이며 `detail`에 사유를 적는다. 이 규칙은 GPS가 항상 수신된다는 가정 위에 있고, GPS 없는 비행은 범위 밖이다("미확인 목록" 절).
- 같은 tick의 순서는 감시 표, TARGET_LOST, ITEM_TIMEOUT, 완료다("종료의 충돌 규칙"). 그 tick의 점 변환과 완료 계수 갱신은 이 순서보다 앞에서 한 번 하므로 감시 표나 ITEM_TIMEOUT이나 취소로 끝나는 tick에도 변환은 불리고, 값을 얻었으면 그 tick의 setpoint는 변환한 점이다.
- 유효 표본(Executor가 거른다): `target_id`가 토픽 토큰과 같고, `frame_id`가 `world`이고, 위치(그리고 `velocity_valid`가 true이면 속도)가 유한하고, 위치 성분의 절댓값이 1e5 m 이하이고, `stamp`가 0보다 크고 직전 유효 표본보다 크다. 유효로 표시된 속도가 비유한이면 표본 전체가 무효다(속도만 떼어 위치를 쓰지 않는다). 거른 표본은 소실 판정을 앞당기지 않고, 유효 표본 없이 `target_timeout`이 지나면 TARGET_LOST다. 표본의 나이 `now - header.stamp`는 음수이면 0으로 본다.
- 신선한 표본: 최신 유효 표본의 나이가 `target_fresh_age`(기본 0.1 s) 이하다. 표적 발행 간격 0.05 s의 두 배라 표본 하나 손실까지 신선하다고 본다. 이보다 작으면 정상 지터에도 feedforward가 깜박인다.
- TARGET_LOST: 유효 표본이 없으면 `now - 항목 시작 시각 > target_timeout`, 있으면 `now - header.stamp > target_timeout`(둘 다 초과다)이다. 유효 표본은 이 goal에서 받은 것이고 앞 항목 동안 받은 것도 센다. 그래서 앞 항목 동안 표본이 끊겨 이미 `target_timeout`을 넘긴 표적의 TRACK_ENTITY는 시작 다음 tick에 TARGET_LOST다. `detail`은 `item <i> (TRACK_ENTITY) target '<target_id>' lost: `로 시작하고 원인(유효 표본을 받은 적 없음, 마지막 유효 표본이 `target_timeout`보다 묵음)을 구분해 적는다. TARGET_LOST를 판정한 tick부터 Hold 확인(또는 Hold 실패 뒤 Land 경로)까지 발행을 유지한다("정리" 절). 이 유지가 `target_timeout`과 PX4의 Offboard 손실 판정을 떼어 놓는다.
- 좌표 상한: GOTO `position`과 TRACK_ENTITY `offset`의 성분은 절댓값 1e5 m 이하(`kMaxContractCoordinateM`. 경계 포함)이고 어기면 INVALID_MISSION이다. 표적 위치에도 같은 상한을 둔다(위 유효 표본 규칙). 그래서 setpoint 점(표적 위치 + `offset`)의 world 성분은 절댓값 2e5 m 이하다. 이유: [소스, 실행하지 않음] PX4 위치 제어에는 위치 크기 제한이 없고, 수평 성분이 약 1.8e19 m(float 최댓값의 제곱근)를 넘으면 수평 속도 setpoint가 0이 되어(`ControlMath.cpp` 116-125행) 기체가 오류 없이 멈추고 goal이 ITEM_TIMEOUT으로 끝난다. 1e5 m는 그 한계보다 14자리 작다. [계산] 사슬을 거친 로컬 NED 성분은 상한 상자에서 최대 약 1.12e5 m(setpoint 점은 약 2.17e5 m)라 float32 값 간격이 0.0078125 m(0.015625 m) 이하이고 반올림 오차는 성분마다 약 0.004 m(0.008 m) 이하다. 올리는 쪽이 호환된다. 상한은 소비자의 규칙이고 SITL 표적 생성기의 좌표 상한과 무관하다(생산자는 바뀔 수 있다).
- `acceptance_radius_m`에는 하한이 없다. 위치 분해능(발행 로컬 위치의 float32 값 간격과 위치 잡음)보다 작은 반경은 완료하지 못하고 ITEM_TIMEOUT과 그 정리로 끝날 수 있다. 거짓 완료는 없다(발행 위치는 float32 격자 위에만 있고 반올림 전 EKF 위치는 setpoint에서 `acceptance_radius_m`에 격자 간격을 더한 거리 안이다). 반경을 분해능보다 크게 잡는 것은 미션을 쓰는 쪽의 책임이다.
- 미션에 적힌 `target_id`가 실제로 있는지는 검사하지 않는다. 표적 구독은 goal 접수 때 미션에 나오는 모든 `target_id`에 대해 만들고 goal이 끝나면 지운다(QoS는 상태 행). 항목 시작 뒤 `target_timeout` 안에 유효 표본이 없으면 REASON_TARGET_LOST로 드러난다.
- `MODE_KEEP`의 기준 yaw는 직전 setpoint의 yaw이고, 직전 setpoint가 없으면 발행을 시작할 때 읽은 heading이다.
- feedback의 `distance_remaining_m`은 로컬 NED 위치와 setpoint 점의 3차원 거리이고 `distance_valid`는 위치(`xy_valid`, `z_valid`)와 변환이 모두 유효할 때만 true다.
- TRACK_ENTITY의 지속 시간 종료 조건은 없다. `TrackEntityItem`과 `GoToItem`의 필드는 이 정의가 전부이고, 필요해지면 끝에 필드를 더하는 계약 변경으로 다룬다.
- RTL은 모드 명령 항목이고 LAND처럼 지상 판정 뒤 DISARMED 확인까지가 한 항목이다("모드 명령 항목" 절).

## TargetState

고정 상태: 고정.

토픽 `/targets/<target_id>/state`. 표적 하나의 상태이고 시뮬레이터에 의존하지 않는다. 소비자에게 정본은 `TargetState`다.

| 필드 | 의미 |
| --- | --- |
| `header.stamp` | 그 상태가 유효한 ROS 시각. 발행 시각이 아니다. 0이 아니고 같은 표적에서 단조 증가한다 |
| `header.frame_id` | `FRAME_ID`(`world`) |
| `target_id` | 표적 id. 토픽의 `<target_id>`와 같다 |
| `position` | world ENU(m) |
| `velocity_valid`, `velocity` | world ENU(m/s). `velocity_valid`는 언제든 false일 수 있고(첫 표본에 한정하지 않는다) false면 `velocity`는 0이다 |

- 소비자는 증가하지 않는 stamp의 표본, `target_id`가 토픽 토큰과 다른 표본, `frame_id`가 `world`가 아닌 표본, 위치나(`velocity_valid`가 true이면) 속도가 비유한인 표본을 버린다. Executor는 위치 성분의 절댓값이 1e5 m를 넘는 표본과 `stamp`가 0보다 크지 않은 표본도 버린다("GoToItem과 TrackEntityItem" 절의 유효 표본 규칙).
- 소실 플래그와 종료 메시지는 없다. 소실은 발행 중단으로 표현하고, 소비자가 `now - header.stamp > T`(T는 노드 파라미터, `now`는 ROS 시각. Executor의 T는 `target_timeout`)로 판정한다. 한 번도 오지 않은 경우도 같다.
- 주기와 위상은 계약이 아니다(참고값 20 Hz).
- QoS는 "계약 토픽 QoS" 절의 상태 행이다.
- 넣지 않은 것: 자세(점 표적이다), 공분산과 신뢰도(읽는 소비자가 없다), 위경도와 원점(생산자가 world 원점으로 변환한다).

## VehicleState

고정 상태: 고정 전(Phase 2 완료에 고정).

토픽 `/<vehicle_id>/vehicle_state`. 기체 요약 상태이고 Telemetry Collector가 기체마다 발행한다. 공통 토픽은 두지 않는다(ROS 2 메시지에는 key가 없어 한 토픽의 발행자들이 구독자의 history depth를 나눠 쓴다). 소비자는 Fleet Manager, WebSocket, 테스트다.

| 필드 | 의미 |
| --- | --- |
| `header.stamp`, `header.frame_id` | 이 메시지를 만든 ROS 시각, `FRAME_ID`(`world`) |
| `vehicle_id` | 토픽 네임스페이스와 같은 값 |
| `system_id` | `vehicle_status`와의 대조를 통과한 MAVLink system id. 표시와 진단용 |
| `arming_state` | `ARMING_UNKNOWN`, `ARMING_DISARMED`, `ARMING_ARMED` |
| `flight_mode` | `MODE_*`. 비행제어의 실제 모드(`nav_state`)에서 온다. Offboard setpoint로 상승하는 동안은 TAKEOFF가 아니라 OFFBOARD다 |
| `failsafe` | 비행제어가 failsafe 동작 중 |
| `warnings` | `WARN_*` 비트의 OR. 비트 목록과 원천 대응은 Phase 2에서 정할 때까지 잠정이다 |
| `landed_valid`, `landed` | 지상 판정 |
| `position_valid`, `position` | world ENU(m). 위치 추정이 유효하고 world 변환이 가능할 때만 valid |
| `yaw_valid`, `yaw_rad` | world ENU yaw, `[-pi, pi)` |
| `velocity_valid`, `velocity` | world ENU(m/s) |
| `geodetic_valid`, `latitude_deg`, `longitude_deg`, `altitude_amsl_m` | 위도와 경도는 WGS84, `altitude_amsl_m`은 PX4가 내는 AMSL 고도이고 geoid 보정을 하지 않는다. SITL에서는 타원체 고와 같은 수다("좌표계" 절의 고도 기준). 지도 표시용 |
| `battery_valid`, `battery_remaining` | 0.0-1.0 |

- `MODE_*`의 잠정 대응: MANUAL은 조종사 입력 계열 전부, HOLD는 Hold(AUTO_LOITER), OFFBOARD는 OFFBOARD, TAKEOFF는 자동 이륙 계열, LAND는 AUTO_LAND, AUTO_PRECLAND, DESCEND, RTL은 AUTO_RTL, AUTO_OTHER는 그 밖의 자동 모드, TERMINATION은 비행 종료, OTHER는 변환표에 없는 값. 전체 표는 Phase 2에서 Collector 단위 테스트와 함께 확정한다. `MODE_HOLD`는 `MissionItem.TYPE_LOITER`와 다르다.
- 발행자 불변식: 발행자는 `vehicle_status`와의 식별 대조가 맞고 `vehicle_status`가 신선한 동안에만 발행한다. 따라서 메시지가 오면 `arming_state`, `flight_mode`, `failsafe`는 신선하다. 발행 중단은 `vehicle_status`만 본다. 위치, 자세, 측지 좌표, 배터리, 지상 판정의 원천이 신선도 임계보다 묵으면 해당 `*_valid`를 false로 하고 값을 0으로 둔다. 묵은 값을 valid로 내보내지 않는다. 발행 timer와 신선도 검사는 ROS 시각 기준이다.
- 소비자 조건.
  - (1) `vehicle_id`가 토픽 네임스페이스와 같은지 대조하고 다르면 버리고 경고한다.
  - (2) 미수신 시간은 소비자가 메시지를 받은 시점의 자기 ROS 시각으로 잰다. `header.stamp`는 표시와 진단용이다. 그래서 replay의 일시정지와 배속에서 가짜 이탈을 만들지 않는다.
  - (3) 이탈 판정은 소비자의 미수신 timeout 한 경로이고, 그래프 항목의 생성과 소멸로 등록이나 이탈을 판정하지 않는다. 임계값의 순서는 `vehicle_status` 최대 발행 간격 < Collector 신선도 임계 < 소비자 미수신 timeout이다.
  - (4) 이탈은 goal의 종료를 뜻하지 않는다. goal의 종료는 action result만 정한다.
  - (5) `*_valid`가 false인 필드의 값(0)은 값으로 쓰지 않는다. 가용 판정은 `landed_valid`가 true일 때만 `landed`를 본다.
- replay: 기록물 안의 `vehicle_state`는 재생하지 않는다. 입력 토픽(`vehicle_status` 등)을 재생해 Collector가 다시 만든다. 기록물의 `vehicle_state`를 함께 재생하면 Collector와 이중 발행이 된다.
- QoS는 "계약 토픽 QoS" 절의 상태 행이다. 주기는 계약이 아니다(참고값 5 Hz).
- Protobuf의 `VehicleState`와 중첩 타입까지 멤버 단위로 1:1 대응하며, 변환은 `idsim_fleet`의 변환 모듈 한 곳에서만 하고 양방향 왕복 단위 테스트를 둔다(Phase 3). WebSocket JSON의 key는 msg 필드 이름 그대로다. 중첩과 enum의 JSON 표현은 Phase 2의 스키마 고정에서 정한다.

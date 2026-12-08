# docker/

idsim의 실행 환경을 이루는 Docker 이미지와 compose 구성이다. 모든 구성 요소는 VM이 아니라 컨테이너로 돈다. 컨테이너는 호스트 커널을 공유하는 프로세스 격리 단위이므로, 기체 여러 대와 시뮬레이터를 PC 한 대에서 가볍게 띄울 수 있다.

지원 호스트는 x86_64 Linux와 arm64(Apple Silicon Mac)이다. 두 아키텍처 모두 같은 Dockerfile과 bake 파일로 빌드하고, CI는 x86_64와 arm64 Linux runner에서 각각 빌드하고 시험한다. GHCR의 이미지 태그는 linux/amd64와 linux/arm64를 묶은 multi-arch index이므로 어느 호스트든 받아 쓰거나 로컬에서 빌드한다(아래 "플랫폼" 절). 설계 배경은 [../docs/architecture.md](../docs/architecture.md)의 "Docker Compose 실행 환경 설계" 절, 스모크 테스트 절차는 [../docs/smoke-test.md](../docs/smoke-test.md)에 있다.

## 파일

| 파일 | 역할 |
| --- | --- |
| `versions.env` | 모든 버전의 단일 출처. Dockerfile, bake, compose, CI가 이 파일만 읽는다 |
| `docker-bake.hcl` | 이미지 다섯 종의 빌드 정의와 의존 순서 |
| `Dockerfile.ros-base` | ROS 2 공통 바닥 이미지 |
| `Dockerfile.sim-base` | Gazebo와 PX4 기체 모델 이미지 |
| `Dockerfile.px4` | PX4 SITL 이미지 (멀티스테이지) |
| `Dockerfile.ros-ws` | ROS 2 작업 공간 이미지 |
| `Dockerfile.xrce-agent` | Micro XRCE-DDS Agent 이미지 (멀티스테이지) |
| `ros-ws-entrypoint.sh` | ros-ws 컨테이너 진입 시 ROS 환경을 불러오는 스크립트 |
| `px4/px4-rc.mavlink` | px4 이미지가 PATH 맨 앞에 두는 idsim용 MAVLink 시작 스크립트(스택 오프셋, payload와 gimbal 링크 없음) |

## 이미지

ROS 계열 셋은 `ros-base` 위에 쌓이고, 에이전트는 독립이다.

```
ubuntu:24.04 -> ros-base -+-> sim-base -> px4
                          +-> ros-ws
ubuntu:24.04 -> xrce-agent
```

| 이미지 | 베이스 | 들어가는 것 | 크기 (실측) |
| --- | --- | --- | --- |
| `ros-base` | Ubuntu 24.04 (digest 고정) | ROS 2 Jazzy, CycloneDDS rmw, 공통 도구. `RMW_IMPLEMENTATION=rmw_cyclonedds_cpp` 고정 | 838MB |
| `sim-base` | `ros-base` | OSRF 저장소의 Gazebo Harmonic, PX4-gazebo-models의 모델과 월드, 센서 설정 파일(`/opt/px4-gz`), gz-gui의 가상 화면용 `tigervnc-standalone-server`, `python3-websockify`, `xauth`(apt)와 noVNC 정적 파일(novnc deb에서 꺼낸 `/usr/share/novnc`. novnc를 apt로 설치하면 nodejs 등이 따라와 쓰지 않는다) | 2.97GB에 가상 화면 레이어 9.9MB를 더한 값(`docker history` 실측. 더한 뒤 이미지 전체 크기는 따로 재지 않았다) |
| `px4` | `sim-base` | PX4 SITL 빌드 결과물(`px4` 바이너리, 시작 스크립트), idsim용 `px4-rc.mavlink`와 airframe `.post` 훅. 빌드 도구와 소스는 최종 이미지에 없다 | 3.06GB |
| `ros-ws` | `ros-base` | px4_msgs, px4_ros_com, ros_gz_bridge, colcon, clang-tidy-18, clang-format-18. 이 프로젝트의 소스는 이미지에 넣지 않고 실행 시 `/opt/idsim`에 마운트한다. Gazebo 서버는 없다 | 1.99GB |
| `xrce-agent` | Ubuntu 24.04 (digest 고정) | Micro XRCE-DDS Agent. ROS 없음 | 153MB |

이렇게 나눈 이유는 다음과 같다.

- `ros-ws`는 Gazebo가 없는 `ros-base`에서 가볍게 갈라진다. 프로젝트 소스는 이미지에 굽지 않으므로(굽으면 커밋마다 이미지 key가 바뀐다) `ros_ws/src`의 패키지는 아래 "ROS 2 패키지 빌드" 절의 `tools/ros_ws.sh`로 빌드한다.
- 모델 파일은 `sim-base` 한 곳에만 둔다. Gazebo 서버와 PX4가 같은 절대 경로로 모델을 열어야 하는데, 둘 다 `sim-base` 위에 있으면 경로가 저절로 일치한다.
- `xrce-agent`는 자체 Fast-DDS를 소스 빌드하므로, ROS가 가져오는 다른 Fast-DDS와 섞이지 않게 ROS 없는 베이스에 둔다.

각 이미지는 빌드에 쓴 버전을 `IDSIM_BUILD_*` 환경변수로 남긴다. 스모크 images가 이 값을 `versions.env`의 이 호스트 플랫폼 값(`image_keys.py --print-value`)과 대조해, 이미지를 다시 빌드하지 않은 채 버전만 올린 상태를 잡아낸다.

## 컨테이너 구성 (생성되는 compose)

compose 파일은 손으로 쓰지 않는다. `tools/gen_compose.py`가 `config/fleet.yaml`(기체 레지스트리)과 스택 번호 k에서 `artifacts/runs/<실행 id>/compose.yaml`과 `stack.json`을 만든다. 모든 값(도메인, 포트, 경로, uid:gid)이 구체값으로 들어가므로 보간 변수가 없고, 무엇으로 돌았는지가 실행 디렉터리에 남는다. `stack.json`은 실행 시점의 단일 출처이며 스크립트와 테스트는 식별자를 다시 계산하지 않고 이 파일만 읽는다.

모든 컨테이너는 `network_mode: host`로 호스트 네트워크를 공유하고, 자동 재시작하지 않는다(`restart: "no"`). 기체 한 대가 컨테이너 하나(`px4-N`)다.

```
xrce-agent --> gazebo --> px4-1..N --> bridge --> ops-1..N, targets, sim-oracle   (본 스택, up --wait 대상)
 (에이전트)    (시뮬레이터)  (기체)       (/clock)    (노드 단계)
                  +--> gz-gui, foxglove, lichtblick (viz 프로필)   runner (tools 프로필, 판정 명령용)
```

화살표는 시작 순서다. 앞 컨테이너가 healthy가 되어야 다음 컨테이너가 뜬다. `fleet.yaml`의 `px4.start: sequential`이면 `px4-(N+1)`이 `px4-N`을 기다린다. 노드 단계는 `ops-N`(기체마다), `targets`(`fleet.yaml`에 표적이 있을 때만), `sim-oracle`(`standalone`이면 항상)을 병렬로 올리고, 서로 기다리지 않는다. `sim-oracle`은 `gazebo`와 `px4-N` 전부가 healthy여야 뜬다(모델이 스폰된 뒤라야 준비 조건이 성립한다). `--infra-only`는 이 단계를 올리지 않는다.

| 서비스 | 이미지 | 하는 일 | 준비 판정 | 실행 사용자 |
| --- | --- | --- | --- | --- |
| `xrce-agent` | xrce-agent | PX4의 uORB 토픽을 ROS 2 DDS 토픽으로 중계한다. 기체 전부가 이 에이전트 하나에 접속한다 | 에이전트 UDP 포트가 열림(16진수 포트는 생성기가 계산) | root |
| `gazebo` | sim-base | `idsim_sim`의 `gz_server.sh`가 생성된 월드 SDF(`/opt/idsim/world/<월드>.sdf`, 실행 디렉터리의 `world/`를 읽기 전용으로 마운트)를 검사하고(월드 이름, `<spherical_coordinates>` 정확히 하나) Gazebo 서버를 헤드리스로 띄운다. 원점은 그 SDF에 들어 있고 런타임에 설정하지 않는다 | `scene/info` 서비스 응답과 준비 파일 `/tmp/idsim/ready`(응답 직후에 생성) | root |
| `px4-N` | px4 | 기체 N의 비행 제어기(`px4 -d -i N`). Gazebo에 `<모델>_N`을 스폰하고 에이전트에 접속한다. 작업 디렉터리 `rootfs/N`은 실행 디렉터리 `px4-N/`의 바인드 마운트(ULog, 파라미터 파일이 산출물로 남는다) | 에이전트 연결 상태가 `Running, connected` | 호스트 uid:gid |
| `bridge` | ros-ws | Gazebo의 시뮬레이션 시계를 ROS 2 `/clock` 토픽으로 넘긴다 | `/clock` 수신(30초 간격, 시작 구간은 5초) | 호스트 uid:gid |
| `ops-N` | ros-ws | 기체 N의 Mission Executor 노드(`ros2 launch idsim_mission`). 식별값은 `params/ops-N.yaml`로 받는다. 시작 순서의 노드 단계 | 노드가 lifecycle active(8초 상한의 `ros2 lifecycle get`) | 호스트 uid:gid |
| `targets` | ros-ws | 표적 어댑터(`ros2 run idsim_sim target_adapter`). `fleet.yaml`의 `targets` 궤적(`params/targets.yaml`)을 시뮬레이션 시간에 맞춰 평가해 `/targets/<id>/state`로 발행한다. 표적이 없으면 서비스와 params를 만들지 않고, `embedded` 변형에서도 뜨지 않는다 | 표시 파일 `/tmp/idsim/targets_ready`(모든 표적이 한 번 이상 발행된 뒤 노드가 만든다) | 호스트 uid:gid |
| `sim-oracle` | sim-base | SITL 전용 정답 pose 공급자. `idsim_sim/scripts/sim_oracle.py`(마운트)가 gz-transport로 `/world/<월드>/pose/info`를 직접 구독해 기체 base_link pose를 `/sim/<vehicle_id>/pose`로 발행한다(bridge를 거치지 않는다). 기체 목록은 환경 변수 `IDSIM_ORACLE_VEHICLES`(`px4_1=x500_1 ...`, `fleet.yaml`의 기체에서 생성). `standalone`이면 표적과 무관하게 항상 만들고 `embedded`에는 없다. replay와 `--infra-only`에서는 뜨지 않는다 | 표시 파일 `/tmp/idsim/oracle_ready`(모든 기체의 pose를 한 번 이상 낸 뒤 노드가 만든다) | 호스트 uid:gid |
| `runner` | ros-ws | 상주하지 않는다. 스크립트가 `compose run`으로 판정 명령을 실행할 때 쓴다. 프로필 `tools` | 없음 | 호스트 uid:gid |
| `gz-gui` | sim-base | Gazebo GUI 클라이언트. 프로필 `viz`. 호스트 X11을 쓸 수 있으면 호스트 화면에, 아니면 컨테이너 안의 가상 화면(Xvnc)에 띄우고 noVNC로 브라우저에 내보낸다(가상 화면 방식의 포트는 127.0.0.1의 6080 + k. host network라 compose `ports`는 없다). 아래 "시각 도구" 절 | 없음 | 호스트 uid:gid |
| `foxglove` | ros-ws | foxglove_bridge. 기체 토픽(`/px4_N/...`)을 읽기 전용 WebSocket으로 내보낸다. 프로필 `viz`. 아래 "시각 도구" 절 | 없음 | 호스트 uid:gid |
| `lichtblick` | 공식 Lichtblick 이미지(`LICHTBLICK_IMAGE`) | 브라우저 뷰어를 정적 파일로 내보낸다. 프로필 `viz` | 없음 | root |

변형은 둘이다(`--variant`).

- `standalone`(기본): 위 표 전부.
- `embedded`: 진단용(스모크 embedded). 기체 1대, `gazebo`, `bridge`, `gz-gui`, `foxglove`, `lichtblick` 없이 PX4가 Gazebo를 컨테이너 안에서 직접 띄운다(`HEADLESS=1`). 월드를 생성하지 않고 원점을 적용하지 않으며(PX4가 이미지의 `/opt/px4-gz/worlds/<월드>.sdf`를 연다) `stack.json`의 `world.file`과 `vehicles[].expect_gps`가 null이다.

호스트에 쓰는 서비스는 호스트 사용자의 uid:gid로 돌고 `HOME`은 컨테이너 안 `/tmp`, ROS 로그는 `artifacts/runs/<실행 id>/ros_log/<서비스>/`다. 그래서 `artifacts/runs/`에는 root 소유 파일이 생기지 않는다. 바인드 마운트는 중첩하지 않는다(중첩하면 마운트 지점이 root 소유로 생긴다).

표시 파일 디렉터리 `/tmp/idsim`은 `gazebo`, `targets`, `sim-oracle`에서 tmpfs다(compose `tmpfs: /tmp/idsim:uid=<uid>,gid=<gid>,mode=0755`). 같은 컨테이너를 stop/start하거나 `docker restart`해도 옛 `ready`, `targets_ready`, `oracle_ready`가 남지 않아 healthcheck는 새 노드가 표시 파일을 만든 뒤에만 통과한다. `targets`와 `sim-oracle`은 실행 user의 uid:gid(숫자 옵션이라 passwd에 없는 CI의 1001도 된다)가 소유하고, root로 도는 `gazebo`는 root 소유다. tmpfs는 `noexec`다(표시 파일만 둔다). `HOME=/tmp`는 컨테이너 레이어 그대로이며 `/tmp/idsim`만 덮는다.

## 격리 규칙

같은 호스트에 다른 ROS 2 스택이나 Gazebo, 또는 idsim 스택이 여럿 돌 수 있으므로, 스택 번호 k(0-9, 기본 0) 하나에서 아래 값을 파생한다. 기준값은 `tools/gen_compose.py`의 상수다.

| 항목 | 값 | k = 0 |
| --- | --- | --- |
| compose 프로젝트 이름 | idsim-k | idsim-0 |
| ROS 2 도메인 (`ROS_DOMAIN_ID`) | 20 + k | 20 |
| 에이전트 포트 (UDP) | 8888 + k | 8888 |
| Gazebo 파티션 (`GZ_PARTITION`) | idsim-k | idsim-0 |
| MAVLink 오프셋 (`IDSIM_MAVLINK_OFFSET`) | 1000k | 0 |
| GCS 포트 (UDP) | 14550 + 1000k | 14550 |
| MAVLink API 포트 (UDP, 기체 N) | 14540 + 1000k + N | 14541 |
| gz-gui noVNC 포트 (TCP, 127.0.0.1만) | 6080 + k | 6080 |
| gz-gui 가상 X display 번호 | 90 + k | 90 |

도메인 0은 다른 ROS 2 프로젝트가 흔히 쓰므로 피한다. compose 프로젝트 이름을 명시하지 않으면 디렉터리 이름이 프로젝트 이름이 되어 같은 이름을 쓰는 다른 프로젝트의 컨테이너까지 함께 내릴 수 있다. k가 다르면 스택 둘을 동시에 띄울 수 있다(스모크 포함). 포트 비충돌은 생성기 단위 테스트가 k 0-9, N 1-9 전 범위에서 검사한다.

## 사용법

이미지 빌드. 저장소 루트에서 실행한다. docker buildx가 필요하다. 빌드 스크립트가 `versions.env`를 읽고 이미지마다 key를 계산해 bake를 의존 순서대로 부른다. CI도 같은 스크립트를 쓴다.

```
python3 tools/ci/build_images.py --mode load
```

특정 이미지만 빌드할 때는 이미지 이름을 붙인다. 의존 이미지는 함께 빌드된다. 실제로 빌드하지 않고 bake 명령만 보려면 `--dry-run`을 붙인다.

```
python3 tools/ci/build_images.py --mode load px4
```

이미지 key는 그 이미지의 Dockerfile, bake 정의(tags, 공백, 주석을 뺀 빌드 입력), COPY하는 파일, `versions.env` 중 그 Dockerfile이 쓰는 줄, 베이스 이미지의 key에서 계산한다. key가 같으면 같은 이미지로 보고, CI는 registry(`ghcr.io/danielhongwoo/idsim/<이미지>:<key>`)에 같은 key의 그 플랫폼 이미지가 있으면 빌드를 건너뛴다. 계산 근거는 아래 명령으로 볼 수 있다.

```
python3 tools/ci/image_keys.py --explain px4
```

### 플랫폼 (amd64와 arm64)

두 아키텍처가 같은 Dockerfile, `docker-bake.hcl`, 스크립트를 쓴다. 아키텍처별 사본을 두지 않는다. 갈리는 것은 다음뿐이며 모두 한 곳에 모은다.

- 빌드 플랫폼: `docker-bake.hcl`에는 `platforms`를 두지 않는다. `build_images.py`가 호스트 아키텍처(`platform.machine()`, `--platform`으로 바꿀 수 있다)로 플랫폼을 정해 모든 모드에서 bake에 `--set *.platform=<플랫폼>`을 준다. x86_64 호스트는 `linux/amd64`, arm64 호스트(Apple Silicon Mac 포함)는 `linux/arm64`다. 다른 아키텍처를 emulation(QEMU)으로 빌드하거나 돌리지 않는다.
- `versions.env`의 값: 플랫폼에 따라 값이 다른 줄은 amd64 값을 접미사 없는 이름에, arm64 값을 `<이름>_ARM64`에 두고 `tools/ci/image_keys.py`의 `PLATFORM_DEPENDENT_NAMES`에 등록한다. 지금은 apt 미러(`UBUNTU_APT_MIRROR`, `UBUNTU_APT_MIRROR_ARM64`)와 gz-sim 버전(`GZ_SIM_VERSION`, `GZ_SIM_VERSION_ARM64`) 둘이다. gz-sim은 OSRF apt의 amd64와 arm64 색인에 올라온 판이 달라 갈려 있고, 합치는 조건은 `versions.env`의 주석에 있다. 한 줄이라도 없으면 어느 호스트에서든 key 계산과 빌드가 멈추고 단위 테스트가 실패한다.
- 외부 이미지(`UBUNTU_IMAGE`, `LICHTBLICK_IMAGE`, `LINT_*`)는 multi-arch index digest로 고정한다. 한 줄이 두 플랫폼을 함께 고정하고 docker가 호스트에 맞는 manifest를 고른다. 갱신할 때도 index digest(`docker buildx imagetools inspect <이미지>:<태그>`의 맨 위 `Digest`)를 적는다.
- Dockerfile 안의 apt 아키텍처는 `dpkg --print-architecture`로 얻는다(ROS, OSRF 저장소 줄).

이미지 key는 플랫폼과 무관하게 이미지마다 하나다. 빌드 호스트는 key 재료가 아니고, 플랫폼별 값은 모든 플랫폼의 값이 재료에 들어간다(arm64 값만 바꿔도 key가 바뀐다. 미러는 어느 플랫폼 값도 key에 들어가지 않고, `GZ_SIM_VERSION`은 두 값이 모두 들어간다). 그래서 같은 commit이면 amd64와 arm64 호스트에서 `tools/ci/image_keys.py`의 결과와 `stack.json`의 이미지 태그가 같다.

CI와 registry

- runner: lint를 뺀 workflow(build, unit, sitl)는 같은 job을 matrix로 `ubuntu-24.04`(linux/amd64)와 `ubuntu-24.04-arm`(linux/arm64)에서 돌린다. 두 runner 목록과 runner별 apt 미러 값의 유일한 정의는 `tools/ci/image_keys.py`의 `CI_MATRIX`이고, 각 workflow의 `matrix.include`가 이와 같은지 단위 테스트가 검사한다(GitHub Actions는 workflow 사이에 matrix를 공유할 수단이 없다). amd64 job의 이름은 전과 같고 arm64 job은 이름 끝에 `arm64`가 붙는다.
- registry 태그: `<이미지>:<key>`는 두 플랫폼의 manifest를 묶은 multi-arch index다. main의 build workflow가 플랫폼마다 native runner에서 빌드해 플랫폼 태그 `<이미지>:<key>-<arch>`로 push하고(`--mode push`), 두 플랫폼이 모두 성공한 뒤에만 merge job이 key 태그를 index로 만든다(`--mode merge`, `docker buildx imagetools create`). 한 플랫폼이라도 실패하면 key 태그는 바뀌지 않으므로 반쪽 index는 생기지 않는다. 실패한 job을 다시 돌리면 남은 플랫폼만 빌드하고 merge가 index를 완성한다. merge는 원본을 판단한 시점의 digest(`<repo>@<digest>`)로 고정해 넘기므로, 이 구조 이전에 올린 amd64 전용 key 태그(linux/amd64 manifest와 attestation의 OCI index)에 arm64를 더할 때 amd64 manifest의 digest는 바뀌지 않는다(병합 뒤에 다시 확인한다). 지금 이 구조의 key 다섯은 GHCR에 없으므로 첫 main 실행은 두 플랫폼을 처음부터 올린다. 대가로, 한 플랫폼의 push만 실패하면 key 태그가 없다. main의 sitl은 publish가 성공한 뒤에만 build workflow가 부르므로 돌지 않고, 그 key를 쓰는 PR의 sitl workflow는 두 아키텍처 모두 pull에서 실패한다.
- 플랫폼별 판정: "이 플랫폼의 이미지가 있다"는 key 태그에 그 플랫폼 manifest가 있거나 플랫폼 태그가 있다는 뜻이다. 빌드 건너뛰기와 베이스 context가 이 판정을 쓰므로, 자식 이미지는 merge 전에도 자기 플랫폼의 베이스를 받는다.
- 레이어 cache: `<이미지>:buildcache-<arch>`(type=registry, mode=min). 플랫폼마다 따로 두어 섞지 않는다.
- PR은 push하지 않는다(스모크하는 실행은 `--load`로 type=docker, 아니면 type=cacheonly). packages: write는 main의 build job에만 있다.

`--mode pull`은 key 태그만 본다. 태그에 이 호스트 플랫폼의 manifest가 있는지 확인하고, 없으면(key가 아직 main에 올라가지 않았거나 merge 전) 받지 않고 `--mode load`로 안내하며 실패한다(다른 플랫폼 이미지를 emulation으로 돌리지 않는다). 로컬의 `idsim/<이미지>:local`이 호스트와 다른 아키텍처이면 `tools/check_host.sh`가 FAIL로 알린다. arm64의 apt 미러는 아래 "apt 미러" 절을 본다.

이미지를 바꾸는 PR은 새 key가 GHCR에 없어 sitl workflow가 두 runner 모두 pull에서 실패한다. 그래서 build workflow가 PR에서 빌드한 이미지를 docker 저장소에 올려(`--mode pr --load`) 두 runner에서 스모크(`tools/ros_ws.sh build` 뒤 `tests/smoke/run_smoke.sh images`, `px4-out`, `px4-in`, `clock`)를 돌린다. SITL 시나리오까지 머지 전에 보려면 build workflow를 그 branch에서 수동 실행하며 입력 `sitl`을 켠다. 두 runner에서 스모크 뒤에 `tests/sitl/run_sitl.sh --stack 0`이 돈다.

### ROS 2 패키지 빌드 (tools/ros_ws.sh)

`ros_ws/src`의 패키지는 호스트가 아니라 ros-ws 컨테이너 안에서 빌드한다. install의 setup 스크립트와 CMake 경로가 `/opt/idsim/...` 절대 경로라 호스트에서는 쓸 수 없고, 스택의 노드 서비스도 같은 마운트 경로에서 `ros_ws/install`을 읽는다. 산출물은 저장소의 `ros_ws/build`, `ros_ws/install`, `ros_ws/log`(git 무시)에 호스트 uid:gid 소유로 생긴다.

| 명령 | 하는 일 |
| --- | --- |
| `tools/ros_ws.sh build [colcon 인자...]` | `colcon build`(RelWithDebInfo, `compile_commands.json` 생성) |
| `tools/ros_ws.sh test [colcon 인자...]` | build 뒤 `colcon test --return-code-on-test-failure`, `colcon test-result`, 테스트 수 > 0 단정 |
| `tools/ros_ws.sh tidy` | build 뒤 `run-clang-tidy-18`(저장소 루트 `.clang-tidy`, 각 패키지 `src/`의 C++ 소스) |
| `tools/ros_ws.sh ci` | build, test, tidy를 한 번씩. CI의 unit job이 이것만 부른다 |
| `tools/ros_ws.sh clean` | `ros_ws/build`, `install`, `log` 삭제 |
| `tools/ros_ws.sh shell` | 같은 조건의 대화형 bash |

컨테이너는 `--user <호스트 uid:gid>`, `--network none`, `HOME=/tmp/idsim-home`, `CYCLONEDDS_URI=` 비움, `ROS_DOMAIN_ID=99`로 돈다. 단위 테스트가 같은 호스트의 개발 스택(도메인 20 + k)과 섞이지 않게 하는 조건이다. 실행 전에 이미지에 있는 `IDSIM_BUILD_*` 값(`PX4_MSGS_REF`, `PX4_ROS_COM_REF`, `LLVM_MAJOR`, `FOXGLOVE_BRIDGE_VERSION`)만 `versions.env`와 대조해 다르면 중단하고(ENV가 없는 옛 이미지는 통과한다), 그래서 `versions.env`를 올린 뒤에는 `python3 tools/ci/build_images.py --mode load ros-ws`로 이미지를 다시 빌드한다. foxglove_bridge는 ROS apt가 최신 빌드 하나만 남겨 정확한 판을 pin할 수 없어, 설치한 dpkg 판이 `FOXGLOVE_BRIDGE_VERSION-` 접두로 시작하는지 빌드에서 단정하고 `IDSIM_BUILD_FOXGLOVE_BRIDGE_VERSION`으로 남긴다. 병렬 수는 `IDSIM_JOBS`(기본 min(코어 수, 4))로 바꾼다. 스택이 떠 있을 때 다시 빌드하면 실행 중인 노드의 `.so`가 바뀌므로 경고가 나온다.

`colcon test`는 테스트가 실패해도 0을 돌려주고 `colcon test-result`는 빌드가 실패해도 "0 tests"로 0을 돌려준다. 그래서 `test`는 `--return-code-on-test-failure`를 쓰고 테스트 수가 0이면 실패시킨다. 단위 층에는 재시도를 두지 않는다.

clang-format 검사는 CI lint job이 `LINT_PYTHON_IMAGE`에 pip `clang-format==$LINT_CLANG_FORMAT_VERSION`을 설치해 돌린다(`tools/ci/lint.sh clang-format`). ros-ws의 `clang-format-18`은 컨테이너 안에서 손으로 쓰는 같은 major이며, 두 값의 major가 `LLVM_MAJOR`와 같은지 lint.sh가 단정한다. clang-tidy와 ament_lint는 `compile_commands.json`과 ROS 헤더가 필요해 lint job이 아니라 `tools/ros_ws.sh ci`(unit job)에서 돈다.

### apt 미러

이미지 빌드의 우분투 apt 미러는 `versions.env`의 `UBUNTU_APT_MIRROR`(기본 `http://kr.archive.ubuntu.com/ubuntu`)이다. `ros-base`와 `xrce-agent`(build 단계)가 첫 `apt-get update` 앞에서 `/etc/apt/sources.list.d/ubuntu.sources`의 archive와 security 주소를 이 값으로 바꾸고, `sim-base`, `px4`, `ros-ws`는 `ros-base`를 상속한다. packages.ros.org와 packages.osrfoundation.org는 바꾸지 않는다. kr 미러는 noble, noble-updates, noble-security를 모두 제공한다.

이 값은 이미지 key에 들어가지 않는다(`tools/ci/image_keys.py`의 `KEY_EXCLUDED_ARGS`). `ubuntu.sources`는 이미지에 남아 미러별로 바이트가 다르지만 런타임이 apt를 쓰지 않으므로 같은 이미지로 본다. 미러 동기화 시차로 패키지 버전이 조금 다를 수 있으나, 이미지 key는 원래 apt 패키지 버전을 고정하지 않는다. 다만 빌드 시점에 gz-sim 판(`GZ_SIM_VERSION`)과 foxglove_bridge 판(`FOXGLOVE_BRIDGE_VERSION`)을 `versions.env`와 대조하므로 upstream 버전은 막힌다(deb revision은 대조하지 않는다).

다른 미러를 쓰려면 같은 이름의 환경변수를 주고 빌드한다. 환경변수가 `versions.env`보다 우선한다(`build_images.py` 경로에 한함. `versions.env`를 source하는 직접 bake 경로에서는 `versions.env`가 이긴다). 값을 바꿔도 이미 캐시된 `apt` 레이어는 인자가 달라진 단계부터 다시 만들어진다.

http 미러만 가능하다(베이스 이미지에 CA 인증서가 없어 https 미러는 첫 apt 단계에서 인증서 오류).

```
UBUNTU_APT_MIRROR=http://archive.ubuntu.com/ubuntu python3 tools/ci/build_images.py --mode load
```

CI의 amd64 runner는 미국에 있어 위 방식으로 우분투 기본 미러를 쓴다(`tools/ci/image_keys.py`의 `CI_MATRIX`. arm64 runner는 아래와 같이 ports 값을 쓴다). `tools/check_host.sh`의 미러 검사도 같은 값을 읽는다(`tools/ci/image_keys.py --print-value UBUNTU_APT_MIRROR`).

arm64 패키지는 archive.ubuntu.com과 그 미러(kr 미러 포함)에 없고 ports.ubuntu.com 계열에만 있다. arm64 빌드는 `UBUNTU_APT_MIRROR` 대신 `UBUNTU_APT_MIRROR_ARM64`(`http://ports.ubuntu.com/ubuntu-ports`)를 쓴다. arm64 베이스 이미지의 `ubuntu.sources`가 이미 이 주소라 미러 치환은 검사만 통과한다. Dockerfile의 치환식은 archive와 security 주소만 바꾸므로 arm64에서는 다른 ports 미러를 쓸 수 없고, `build_images.py`는 arm64에서 다른 값의 `UBUNTU_APT_MIRROR` 환경변수를 받으면 빌드 전에 멈춘다.

스택 올리기와 내리기. 저장소 루트에서 실행한다. `up` 한 번이 생성, 떠 있던 같은 스택 내리기, 인프라 세 단계 `up --wait`(에이전트와 gazebo, px4-N, bridge. 1단계 뒤 이 스택의 모델이 Gazebo에 남아 있지 않은지 확인한다), 노드 단계(Mission Executor `ops-N`이 lifecycle active가 되고 `targets`와 `sim-oracle`의 표시 파일이 생길 때까지)를 모두 한다. `ros_ws/install/idsim_mission/`(표적이 있으면 `ros_ws/install/idsim_sim/`도)이 없거나 `ros_ws/src/idsim_sim/scripts/sim_oracle.py`가 없으면 아무것도 올리기 전에 실패하므로 먼저 `tools/ros_ws.sh build`를 한다(`sim-oracle`은 빌드 없이 마운트로 돈다). 실패하면 에이전트의 `bind error`와 px4의 `bind failed`를 찾아 알려 준다.

```
tools/sim_stack.sh up                 # 스택 0. 실행 디렉터리 경로를 출력한다
tools/sim_stack.sh up --stack 1       # 스택 1을 동시에
tools/sim_stack.sh up --viz           # Gazebo GUI까지
tools/sim_stack.sh up --infra-only    # Executor(ops-N), 표적 어댑터(targets), sim-oracle 없이 인프라만(스모크가 쓴다)
tools/sim_stack.sh ps
tools/sim_stack.sh logs px4-1
tools/sim_stack.sh down               # docker compose -p idsim-0 down
tools/sim_stack.sh restart-ops        # ops-N만 새 ros_ws/install로 다시 만든다(아래 "개발 반복")
```

생성만 하려면 `tools/gen_compose.sh --stack k`를 쓴다. 생성기는 ros-ws 컨테이너 안에서 돌므로(호스트에 PyYAML이 필요 없다) ros-ws 이미지가 있어야 한다. 기체, 월드(`world.name`, 월드 템플릿 `world.template`), 원점(`world.origin`), SITL 파라미터는 `config/fleet.yaml`에서 고친다(`schema`는 2). 생성기는 템플릿에 월드 이름과 `<spherical_coordinates>`(`world.origin`, heading 0, ENU)를 넣어 실행 디렉터리의 `world/<월드>.sdf`로 쓰고, 기체별 기대 GPS(`stack.json`의 `vehicles[].expect_gps`, 스폰 pose와 센서 높이 반영)를 계산한다. 템플릿에 월드 직속 `<plugin>`, `<spherical_coordinates>`, `<actor>`, `<include>`가 있거나 `world.origin`이 없으면 생성이 실패한다.

스모크 실행. 같은 생성기와 `tools/sim_stack.sh up`으로 스택을 올리고 판정한 뒤 내린다.

```
tests/smoke/run_smoke.sh images
tests/smoke/run_smoke.sh px4-out
tests/smoke/run_smoke.sh --stack 1 px4-out         # 다른 스택 번호로
tests/smoke/run_smoke.sh --update-golden golden   # 골든이 없을 때 처음 한 번
```

실행 결과는 `artifacts/runs/<실행 id>/`에 남는다(`compose.yaml`, `stack.json`, 판정과 로그 `smoke/`, ULog `px4-N/log/`). 모든 파일이 호스트 사용자 소유다.

스모크는 `--infra-only`로 스택을 올리므로 Executor는 뜨지 않는다.

통합 테스트. 저장소 루트에서 실행하며 스택 올리기와 내리기는 wrapper가 `tools/sim_stack.sh`로 한다.

```
tests/sitl/run_sitl.sh --stack 0                 # 시나리오 B, C, A, D, T
tests/sitl/run_sitl.sh --stack 0 --repeat 3      # 회마다 down 뒤 cold up. 첫 실패에서 멈춘다
tests/sitl/run_sitl.sh --attach <실행 디렉터리>   # 떠 있는 스택에 붙어 pytest와 수집만 한다
```

`--attach`는 사용자가 `tools/sim_stack.sh up --viz`로 스택을 올리고 Gazebo GUI로 눈으로 확인할 때 쓴다(스택을 올리지도 내리지도 않는다). 산출물은 `<실행 디렉터리>/sitl/`(attach는 `sitl-attach-<시각>/`)에 남고 실패한 CI 실행은 이 디렉터리 전체를 아티팩트로 올린다. 옵션과 판정은 `tests/sitl/README.md`를 본다.

### 개발 반복 (ops-N만 다시 띄우기)

`idsim_mission` 같은 ros_ws 코드를 고치며 SITL을 반복할 때, 스택 전체를 cold up(`sim_stack.sh up`만 이 호스트에서 약 48초)하고 내리는 것을 매번 하지 않는 절차다. merge 전 확인은 이 절차가 아니라 cold `tests/sitl/run_sitl.sh` 1회로 한다. 시뮬레이션 속도(RTF)는 바뀌지 않는다.

`ops-N`은 이미지에 코드를 굽지 않고 저장소 전체를 bind mount해 `ros_ws/install`을 그대로 쓴다. 그래서 `tools/ros_ws.sh build` 뒤 `ops-N` 컨테이너만 다시 만들면 새 코드가 돈다. gazebo, px4-N, bridge, targets, sim-oracle은 그대로 둔다.

```
tools/sim_stack.sh up --stack 8                       # 한 번만. 마지막 줄이 실행 디렉터리
tests/sitl/run_sitl.sh --stack 8 --attach DIR -- -k test_b   # 시나리오 하나
# 코드 수정
tools/ros_ws.sh build
tools/sim_stack.sh restart-ops --stack 8              # 또는 --build로 빌드까지, --vehicle N으로 기체 하나만
tests/sitl/run_sitl.sh --stack 8 --attach DIR -- -k test_b
tools/sim_stack.sh down --stack 8                     # 끝나면
```

`restart-ops`는 대상 기체의 `vehicle_status`가 DISARMED(`arming_state`만 본다)인지 먼저 보고 아니면 거부한다(공중에서 Executor를 다시 띄우면 기체 상태가 새 노드와 어긋난다). 이 판정은 `--build`보다 먼저이므로 거부되면 빌드도 하지 않는다(비행 중 build가 bind mount된 `install`의 `.so`를 덮어 돌고 있는 Executor를 깨뜨릴 수 있다). `--force`로 판정을 건너뛴다. 통과하면 읽은 `arming_state`를 한 줄 찍는다. 실행 디렉터리는 떠 있는 컨테이너에서 찾으므로 `--stack`만 주면 되고, `--run-dir`을 주면 떠 있는 컨테이너의 디렉터리와 같아야 한다. 빌드가 실패하면 `ops`를 다시 띄우지 않지만 `ros_ws/install`은 일부만 갱신됐을 수 있으므로 돌고 있는 `ops`가 그 상태의 코드를 쓸 수 있다. 판독 실패의 stderr는 `<실행 디렉터리>/restart-ops-probe-<N>.log`에 남는다.

제약.

- 기체 상태가 이월된다. attach 실행은 스택을 새로 만들지 않으므로 앞 시나리오가 끝난 상태(착륙 뒤 DISARMED, PX4가 쌓은 EKF 상태와 위치)에서 다음이 시작한다. 시나리오의 사전조건 단정(지상 DISARMED 3회 연속)이 어긋나면 `PRECONDITION`으로 실패하며, 그때는 스택을 새로 올린다.
- `Preflight Fail: Battery unhealthy`처럼 px4 쪽 상태 때문에 arm이 거부되면 `tools/sim_stack.sh up`으로 새로 올린다. `restart-ops`는 px4를 초기화하지 않는다.
- `-- -k`로 일부 시나리오만 돌리면 pytest는 통과해도 wrapper 종료 코드가 1이고 summary의 전체 결과가 "실패"다(다섯 시나리오가 모두 passed여야 통과로 세기 때문이다). 판정은 pytest 요약 줄과 summary.md의 시나리오 표로 한다.
- px4, bridge, 월드, 파라미터, 생성기 출력(`compose.yaml`, `params/ops-N.yaml`), targets와 sim-oracle 코드(`idsim_sim`)가 바뀌는 수정은 이 절차로 반영되지 않는다(`ops-N`만 다시 만들기 때문이다). `tools/sim_stack.sh up`으로 새로 올린다.

## 시각 도구

이 절의 도구는 개발자가 눈으로 보기 위한 화면이다. 판정, 스모크, CI와 무관하며 어떤 테스트도 이 도구에 의존하지 않는다(본 스택 서비스는 `viz` 프로필 서비스에 의존하지 않고, 스모크와 CI는 이 프로필을 켜지 않는다). `tools/sim_stack.sh up`으로 올린 standalone 스택 위에서 쓴다.

### Gazebo GUI (viz 프로필)

생성된 compose의 `gz-gui` 서비스(sim-base, 프로필 `viz`)가 이미 떠 있는 `gazebo` 서버에 GUI 클라이언트만 붙인다. 같은 `GZ_PARTITION`, 호스트 uid:gid, `ipc: host`, X11 소켓과 Xauthority를 읽기 전용으로 마운트하고 `idsim_sim`의 `gz_gui.sh`와 `gui.config`를 쓴다.

화면 방식은 둘이다. `IDSIM_GZ_GUI_DISPLAY`(호스트 셸에 있으면 그대로 넘어간다)로 고른다.

| 값 | 동작 |
| --- | --- |
| `auto`(기본) | `DISPLAY`가 비어 있지 않고 Xauthority 파일(`XAUTHORITY`가 가리키는 파일)을 읽을 수 있고 비어 있지 않으면 `host`, 아니면 `virtual` |
| `host` | 호스트 X 서버에 띄운다(X11 소켓 마운트). 호스트 X11이 없으면 `gz_gui.sh`가 안내와 함께 끝난다 |
| `virtual` | 컨테이너 안의 가상 화면(Xvnc, display 번호 90 + k)에 띄우고 noVNC로 브라우저에 내보낸다. 호스트 X11이 필요 없다(Mac의 OrbStack에서 확인했다. Linux 호스트에서는 돌려 보지 않았다) |

가상 화면 방식의 주소는 `http://127.0.0.1:<6080 + k>/vnc.html?autoconnect=1&resize=scale`이다(스택 0이면 6080). `tools/sim_stack.sh up --viz`가 `stack.json`의 `stack.gz_gui_web_port`를 읽어 출력한다. 포트와 display 번호는 compose가 `IDSIM_GZ_GUI_WEB_PORT`, `IDSIM_GZ_GUI_VDISPLAY`로 넣는다. host network라 compose `ports`는 없고 `gz_gui.sh`가 127.0.0.1에만 연다(`foxglove`, `lichtblick`과 같다).

- 화면 크기는 `gui.config`의 창 크기(1000x845)로 고정된다. client의 화면 크기 변경 요청은 받지 않으므로 `resize=scale`로 축소, 확대해 본다.
- 열린 포트: host netns의 TCP LISTEN 가운데 화면 관련은 `127.0.0.1:6089`(websockify, 스택 9에서 잰 값) 하나이고 5900대와 6000대는 없다. X는 abstract socket `@/tmp/.X11-unix/X99`, VNC는 컨테이너 안 unix socket이다.
- 비밀번호가 없다. 그 호스트에 로그인한 사용자는 누구나 화면을 보고 조작할 수 있고, websockify가 WebSocket의 Origin을 검사하지 않으므로 그 호스트의 브라우저가 연 웹 페이지도 이 포트에 붙을 수 있다(재현하지 않은 일반 지식). 개발용 화면이라는 전제이며 공용 호스트에서는 쓰지 않는다.
- 원격 호스트에서는 SSH 포트 전달(`ssh -L 6080:127.0.0.1:6080 <호스트>`) 뒤 로컬 브라우저에서 같은 주소를 연다. 이 방법은 확인하지 않았다.
- 호스트에 `/tmp/.X11-unix`가 없으면(XQuartz가 없는 Mac 등) compose의 bind 원본이 없어 컨테이너가 만들어지지 못하므로, `tools/sim_stack.sh`가 실행 디렉터리의 빈 `x11-empty/`를 `IDSIM_X11_SOCKET_DIR`로 넘겨 대신 마운트한다(호스트 `/tmp`에는 만들지 않는다). compose를 직접 올릴 때는 `IDSIM_X11_SOCKET_DIR`을 빈 디렉터리로 주거나 `/tmp/.X11-unix`를 만들어 둔다. 없는 경로의 bind가 실패하고 빈 디렉터리를 주면 컨테이너가 만들어지는 것은 1회성 compose로 확인했다.
- 확인한 범위: 가상 화면 방식은 Mac(OrbStack)에서 확인했다. 읽기 전용 root 소유 0755 `/tmp/.X11-unix`(named volume으로 Linux 조건을 흉내 냄)에서도 Xvnc가 abstract socket으로 뜨고 `vnc.html`이 200이었다. 실제 Linux 호스트에서는 돌려 보지 않았다. 호스트 방식도 이번 변경 뒤에는 다시 돌리지 않았고 코드 대조만 했다.

가상 화면은 GPU 없이 Mesa llvmpipe(OpenGL 4.5) software 렌더링이다. Mac(OrbStack VM CPU 10개), 기체 1대, 인프라만(운용 노드 없음)에서 30 s 창을 네 번씩 잰 RTF가 GUI와 함께 0.9993-0.9998, GUI 없이 0.9984-0.9997로 차이가 없다. `gz-gui` 컨테이너는 CPU 약 2코어(180-217%)를 쓴다. 그 밖의 조건(CPU가 적은 호스트, 기체 여러 대)은 재지 않았다. 3D view 갱신은 llvmpipe에서 월드 광원 sunUTC의 그림자를 끈 상태(`idsim_base.sdf`)로 초당 19-22장(프레임 시간 48-52 ms)이고, 그림자를 켜면 약 8장(132 ms)이다(기체 1대, 카메라를 10초 돌리며 gz-gui 프레임 시간을 잰 값. 끈 쪽은 실행 중에 끈 두 번과 바뀐 월드 파일로 올린 두 번, 켠 쪽 두 번).

```
tools/sim_stack.sh up --viz           # 스택과 GUI를 함께
tools/sim_stack.sh up                 # 또는 스택을 올린 뒤
docker compose -f artifacts/runs/<실행 id>/compose.yaml --profile viz up -d gz-gui
docker compose -p idsim-0 stop gz-gui   # GUI만 끈다. 서버는 계속 돈다
```

- 호스트 방식(`host`)은 호스트 셸에 `DISPLAY`와 `XAUTHORITY`가 있어야 한다. compose는 `${DISPLAY:-}`와 `${XAUTHORITY:-/dev/null}`을 넘기므로 비어 있으면 `auto`는 가상 화면으로 가고, `host`로 강제했을 때는 `gz_gui.sh`가 안내 메시지와 함께 끝난다. GNOME Wayland(Xwayland)에서는 로그인마다 이름이 바뀌는 `/run/user/<uid>/.mutter-Xwaylandauth.*`를 쓴다: `export XAUTHORITY=$(ls /run/user/$(id -u)/.mutter-Xwaylandauth.* | head -n 1)`.
- GUI 렌더 엔진은 `IDSIM_GZ_GUI_ENGINE`(기본 ogre2), 깜빡임 시도용 `QSG_RENDER_LOOP`, `vblank_mode`는 호스트 셸에 있으면 그대로 넘어간다(예: `QSG_RENDER_LOOP=basic vblank_mode=1 tools/sim_stack.sh up --viz`).
- `gui.config`는 WorldControl 플러그인을 뺐으므로 GUI에서 월드를 멈출 수 없다. 화면에서 실수로 일시정지하는 것을 막기 위해서다.
- GUI 오른쪽 위 메뉴로 plugin을 더하거나 `IDSIM_GUI_CONFIG`로 다른 설정 파일을 주지 않는다(이 변수는 호스트 셸에 둬도 컨테이너에 넘어가지 않고, compose를 고치거나 `docker compose run -e`로만 닿는다). `gui.config`의 plugin 목록은 `idsim_sim` 단위 테스트가 고정하고, 목록 밖의 plugin(특히 `<topic>`으로 구독 대상을 받는 TopicEcho, TopicViewer, Plotting 계열)이 Actor 월드에서 `dynamic_pose/info`를 구독하면 gazebo 서버가 내려가고 lockstep 때문에 PX4가 멈춘다.
- 수동 확인(서버 120 s 생존, GUI 재접속, ogre2와 ogre 화면)을 다시 하는 조건: Actor 표본 간격이나 궤적 길이 합 상한을 바꿀 때, `gui.config`나 sim-base의 gz-sim, gz-gui 버전이 바뀔 때, 표적을 4개 넘게 쓰는 fleet을 처음 화면으로 볼 때(32개의 GUI 비용은 재지 않았다).
- Actor 좌표는 GUI Component Inspector에 Pose로 나오지 않고 `pose/info`에도 없다. 표적 좌표는 `TargetState`로 본다.
- 측정 호스트(VMware VM)에서 GUI가 코어 2개 남짓(173-219%)을 썼다. renderer는 기록하지 못했다. SITL 테스트와 함께 띄우면 CPU를 다툴 수 있다.
- `ipc: host`가 없으면 GPU 가속이 없는 호스트(소프트웨어 렌더링)에서 창이 검게 나온다. Mesa의 소프트웨어 경로가 X 서버와 MIT-SHM 공유 메모리로 화면을 전달하는데, 컨테이너의 IPC 네임스페이스가 분리되어 있으면 X 서버가 그 메모리에 붙지 못하기 때문이다. GPU 가속(DRI3) 경로에서는 없어도 되지만 항상 붙인다.
- `gui.config`는 바닥 격자(GridConfig, 2m 간격, 500 x 500 m, 어두운 선)를 켠다. PX4 기본 월드는 배경과 바닥이 균일한 회색이라 격자가 없으면 기체 이동이 보이지 않는다. 왼쪽 패널의 "Grid config"에서 칸 수와 간격을 바꿀 수 있다.
- 화면이 깜빡이면 `QSG_RENDER_LOOP=basic vblank_mode=1`을 호스트 셸에 두고 올려 본다. Qt 렌더 루프를 단일 스레드로 고정하고 Mesa 수직 동기를 켜 주사율 이하로 그린다. 가상머신에서의 효과는 확인되지 않았다.
- 도구 모음 아이콘이 보이도록 `sim-base`에 `libqt5svg5`가 들어 있다.
- 기체가 보이지 않으면 대개 거리 때문이다(기본 카메라는 원점 근처를 본다). Entity Tree에서 `x500_1`을 오른쪽 클릭해 Move To를 한 뒤 Follow를 건다. Move To 없이 Follow만 걸면 따라가지 않는 경우가 있다.
- 종료는 `docker compose -p idsim-<k> stop gz-gui`다. GUI만 끝나고 서버는 계속 돈다.
- 창이 뜨지 않거나 경고를 보려면 `docker compose -f <compose.yaml> --profile viz run --rm --no-deps gz-gui /opt/idsim/sim/scripts/gz_gui.sh -v 4`로 플러그인 로드 줄과 Qt 메시지를 확인한다. WorldStats의 "Binding loop detected" 한 줄은 gz 자체 경고라 무시한다.

### Foxglove와 Lichtblick (viz 프로필)

`foxglove`(ros-ws의 foxglove_bridge)와 `lichtblick`(Foxglove 호환 오픈소스 뷰어의 공식 이미지, `versions.env`의 `LICHTBLICK_IMAGE`)이 같은 프로필에 든다. Offboard 진입 디버깅용으로 setpoint와 `vehicle_local_position`을 같은 플롯에 놓고 본다.

```
tools/sim_stack.sh up --viz --stack 1
# 출력 예: Lichtblick: http://127.0.0.1:18081/?ds=foxglove-websocket&ds.url=ws://127.0.0.1:8766
```

- 두 서비스 모두 127.0.0.1에만 연다. foxglove_bridge는 포트 8765 + k, Lichtblick은 18080 + k다.
- foxglove_bridge는 읽기 전용이다. `capabilities`는 `connectionGraph`뿐이고(clientPublish, services, parameters 없음) client 토픽, service, 파라미터 허용 목록은 아무것과도 맞지 않는 정규식이다. 토픽 허용 목록은 기체마다 `^/px4_N/.*`이며 `/clock`은 250 Hz라 넣지 않는다.
- 브라우저에서 Lichtblick이 열리면 자동으로 WebSocket에 연결된다. 연결되지 않으면 "Open connection"에서 Foxglove WebSocket을 고르고 `ws://127.0.0.1:<8765 + k>`를 입력한다.
- 기체 토픽은 `/px4_N/fmu/in/...`, `/px4_N/fmu/out/...`이다. 플롯에 setpoint(`/px4_N/fmu/in/trajectory_setpoint`)와 `/px4_N/fmu/out/vehicle_local_position_v1`을 함께 놓는다(토픽 이름의 버전 접미사는 스택에서 `ros2 topic list`로 본다).
- GPU(WebGL)가 없는 VM의 브라우저에서는 Lichtblick 기본 레이아웃의 3D 패널이 "Error creating WebGL context"로 뜨지 않는다. 그 패널을 지우고 Plot 패널로 `/px4_<N>/fmu/out/vehicle_local_position_v1.z`와 `/px4_<N>/fmu/in/trajectory_setpoint.position[2]`를 본다. 3D 패널이 필요하면 브라우저의 소프트웨어 WebGL을 켠다(Chrome `chrome://flags`의 "Override software rendering list", Firefox `about:config`의 `webgl.force-enabled`).
- 끄기는 `docker compose -p idsim-<k> stop foxglove lichtblick`. 서버와 기체는 계속 돈다.

## 버전을 올릴 때

1. `versions.env`의 값을 바꾼다. 플랫폼별 줄(`GZ_SIM_VERSION`과 `_ARM64`)은 해당 플랫폼 줄을 바꾼다. PX4 태그를 올리면 `PX4_MSGS_REF`도 같은 릴리스 브랜치의 커밋으로 함께 올린다.
2. 이미지를 다시 빌드한다.
3. `run_smoke.sh images`로 이미지 버전과 `versions.env`가 일치하는지 확인한다(ros-ws의 PyYAML과 `LINT_PYYAML_VERSION` 대조 포함).
4. PX4 태그를 올렸다면 `docker/Dockerfile.px4`의 `sha256sum -c` 줄이 빌드에서 실패한다. 이것은 의도된 것이다. 상류 `ROMFS/px4fmu_common/init.d-posix/px4-rc.mavlink`를 새 태그에서 받아 `docker/px4/px4-rc.mavlink`와 비교하고(GCS, API 링크 정의와 포트 식이 바뀌었는지), idsim 파일을 맞춘 뒤 새 상류 파일의 sha256(`sha256sum`)으로 그 줄을 바꾼다. 상류에 `.post`가 있는 gz airframe이 생겨도 빌드가 실패하므로 같은 때에 본다. 검토는 px4-engineer다.
5. PX4 태그를 올렸다면 `run_smoke.sh --update-golden golden`으로 새 태그의 골든을 만들고, 옛 태그 디렉터리는 지운다.
6. 생성기 골든(`tests/fixtures/gen_compose/`)은 이미지 버전과 무관하다. 생성 규칙이나 `config/px4/sitl_params.env`를 바꾸면 `python3 -m pytest tests/tools --update-golden`(PyYAML이 있는 환경, 예: ros-ws 컨테이너)으로 다시 만들고 diff를 리뷰한다.

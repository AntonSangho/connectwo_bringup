# Connectwo Bringup

ROS Noetic 기반 Connectwo 로봇 제어 패키지

## 개요

이 패키지는 STM32F446RE 기반의 Connectwo 로봇을 ROS Noetic 환경에서 제어하기 위한 launch 파일과 설정을 포함하고 있습니다. rosserial을 통해 STM32와 통신하며, RPLidar를 이용한 SLAM 기능을 지원합니다.

## 시스템 요구사항

- **OS**: Ubuntu 20.04 LTS
- **ROS**: Noetic
- **Python**: 3.8+
- **하드웨어**: 
  - Raspberry Pi 4 (4GB 이상 권장)
  - STM32F446RE (Connectwo 커스텀 보드)
  - RPLidar A1/A2 (선택)

## 패키지 구조

```
connectwo_bringup/
├── CMakeLists.txt              # Catkin 빌드 설정
├── package.xml                 # 패키지 메타데이터
├── README.md                   # 본 문서
├── Doc/                        # 문서 디렉토리
│   └── connectwo_setup_guide.md  # 라즈베리파이4 설치 가이드
├── launch/                     # ROS launch 파일들
│   ├── connectwo_core.launch       # STM32 rosserial 통신
│   ├── connectwo_keyboard.launch   # 키보드 제어
│   ├── connectwo_remote.launch     # 로봇 모델 및 TF 발행
│   ├── connectwo_rplidar.launch    # RPLidar 구동
│   ├── connectwo_gmapping.launch   # Gmapping SLAM
│   ├── connectwo_slam.launch       # 전체 SLAM 시스템
│   ├── connectwo_view_imu.launch   # IMU 시각화
│   └── connectwo_view_rplidar.launch # RPLidar 시각화
└── rviz/                       # RViz 설정 파일들
    ├── imu.rviz                    # IMU 시각화 설정
    ├── rplidar.rviz                # RPLidar 시각화 설정
    └── slam.rviz                   # SLAM 시각화 설정
```

## 주요 파일 설명

### Launch 파일

#### `connectwo_core.launch`
STM32와 rosserial 통신을 시작합니다.
- **포트**: `/dev/Connectwo` (또는 `/dev/ttyUSB0`)
- **Baud Rate**: 57600
- **발행 토픽**: `/imu`, `/odom`, `/tf`
- **구독 토픽**: `/cmd_vel`

#### `connectwo_keyboard.launch`
키보드로 로봇을 제어합니다.
- `connectwo_core.launch` 포함
- `teleop_twist_keyboard` 노드 실행

#### `connectwo_remote.launch`
로봇 모델과 TF를 발행합니다.
- TurtleBot3 URDF 로드
- `robot_state_publisher` 실행

#### `connectwo_rplidar.launch`
RPLidar 센서를 구동합니다.
- **포트**: `/dev/Rplidar` (또는 `/dev/ttyUSB1`)
- **Baud Rate**: 115200 (A1/A2), 256000 (A3)

#### `connectwo_gmapping.launch`
Gmapping SLAM 알고리즘을 실행합니다.
- **base_frame**: `base_footprint`
- **odom_frame**: `odom`
- **map_frame**: `map`

#### `connectwo_slam.launch`
전체 SLAM 시스템을 한 번에 실행합니다.
- 키보드 제어
- RPLidar
- 로봇 모델
- Gmapping
- RViz

#### `connectwo_view_imu.launch`
IMU 데이터를 RViz로 시각화합니다.

#### `connectwo_view_rplidar.launch`
RPLidar 스캔 데이터를 RViz로 시각화합니다.

### RViz 설정 파일

#### `rviz/imu.rviz`
IMU 센서 시각화 설정
- **Fixed Frame**: `imu_link`
- **Display**: IMU Plugin

#### `rviz/rplidar.rviz`
RPLidar 레이저 스캔 시각화 설정
- **Fixed Frame**: `map`
- **Display**: LaserScan

#### `rviz/slam.rviz`
SLAM 전체 시각화 설정
- **Fixed Frame**: `map`
- **Display**: Grid, RobotModel, LaserScan, Map

## 설치 방법

### 1. 의존성 패키지 설치

```bash
sudo apt install -y \
  ros-noetic-turtlebot3 \
  ros-noetic-gmapping \
  ros-noetic-rplidar-ros \
  ros-noetic-rviz-imu-plugin \
  ros-noetic-teleop-twist-keyboard \
  ros-noetic-rosserial \
  ros-noetic-rosserial-python
```

### 2. 워크스페이스 생성 및 빌드

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone <repository-url> connectwo_bringup
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

### 3. 환경 변수 설정

```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

## 사용 방법

### 기본 통신 테스트

#### 표준 설정 (기본 포트 및 Baud Rate)

```bash
roslaunch connectwo_bringup connectwo_core.launch
```

#### 커스텀 포트/Baud Rate 사용

다른 포트나 Baud Rate를 사용해야 하는 경우:

```bash
roslaunch connectwo_bringup connectwo_core.launch port:=/dev/ttyUSB0 baud:=230400
```

**파라미터**:
- `port`: 시리얼 포트 (기본값: `/dev/Connectwo`)
- `baud`: 통신 속도 (기본값: `57600`)
- `multi_robot_name`: 멀티 로봇 환경에서 TF prefix (기본값: 빈 문자열)

### 키보드 제어

```bash
roslaunch connectwo_bringup connectwo_keyboard.launch
```

**키 조작**:
- `i`: 전진 / `,`: 후진
- `j`: 좌회전 / `l`: 우회전
- `k`: 정지
- `q`/`z`: 속도 증가/감소

### IMU 시각화

```bash
roslaunch connectwo_bringup connectwo_view_imu.launch
```

### RPLidar 시각화

```bash
roslaunch connectwo_bringup connectwo_view_rplidar.launch
```

### SLAM 실행

```bash
roslaunch connectwo_bringup connectwo_slam.launch
```

## 하드웨어 설정

### STM32 연결

1. STM32를 USB로 연결
2. 포트 확인:
   ```bash
   ls /dev/ttyUSB* /dev/ttyACM*
   ```
3. `launch/connectwo_core.launch` 파일에서 포트 수정:
   ```xml
   <param name="port" value="/dev/ttyUSB0"/>
   ```

### RPLidar 연결

1. RPLidar를 USB로 연결
2. `launch/connectwo_rplidar.launch` 파일에서 포트 확인:
   ```xml
   <param name="serial_port" type="string" value="/dev/Rplidar"/>
   ```

### udev 규칙 설정 (권장)

디바이스 이름을 고정하려면:

```bash
sudo nano /etc/udev/rules.d/99-connectwo.rules
```

다음 내용 추가:
```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", SYMLINK+="Connectwo"
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", SYMLINK+="Rplidar"
```

규칙 적용:
```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## 토픽 및 서비스

### 발행 토픽 (Published Topics)

| 토픽 | 타입 | 설명 |
|------|------|------|
| `/imu` | `sensor_msgs/Imu` | IMU 센서 데이터 |
| `/odom` | `nav_msgs/Odometry` | 오도메트리 |
| `/tf` | `tf/tfMessage` | 좌표 변환 |
| `/scan` | `sensor_msgs/LaserScan` | 레이저 스캔 데이터 |
| `/map` | `nav_msgs/OccupancyGrid` | SLAM 지도 |

### 구독 토픽 (Subscribed Topics)

| 토픽 | 타입 | 설명 |
|------|------|------|
| `/cmd_vel` | `geometry_msgs/Twist` | 속도 명령 |

## 문제 해결

### 포트 권한 에러

```bash
sudo usermod -aG dialout $USER
sudo reboot
```

### rosserial 연결 실패

1. 포트 이름 확인
2. STM32 펌웨어 확인 (Baud: 57600)
3. USB 케이블 재연결

### tf_prefix 파라미터 에러

`[ERROR] Parameter ~tf_prefix does not exist` 에러가 발생하는 경우:

**원인**: rosserial_python을 직접 실행할 때 `tf_prefix` 파라미터가 누락됨

**해결 방법 (권장)**: launch 파일 사용
```bash
roslaunch connectwo_bringup connectwo_core.launch port:=/dev/ttyUSB0 baud:=230400
```

**대안**: 직접 실행 시 파라미터 추가
```bash
rosrun rosserial_python serial_node.py /dev/ttyUSB0 _baud:=230400 _tf_prefix:=""
```

### RPLidar 연결 실패

1. 포트 이름 확인
2. Baud Rate 확인 (A1/A2: 115200, A3: 256000)
3. USB 케이블 재연결

### 자세한 문제 해결

- [Doc/connectwo_setup_guide.md](/Doc/connectwo_setup_guide.md) 참조

## 문서

- **설치 가이드**: [Doc/connectwo_setup_guide.md](Doc/connectwo_setup_guide.md)
  - 라즈베리파이4 Ubuntu 설치
  - ROS Noetic 설치
  - 전체 시스템 설정

## 참고 자료

- [ROS Noetic Documentation](http://wiki.ros.org/noetic)
- [TurtleBot3 Manual](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)
- [rosserial Tutorial](http://wiki.ros.org/rosserial)
- [Gmapping](http://wiki.ros.org/gmapping)

## 라이센스

**비상업적 이용 전용 (Non-Commercial Use Only)**

본 프로젝트는 교육 및 연구 목적으로만 사용할 수 있으며, 상업적 이용은 금지됩니다.

## 기여

버그 리포트나 기능 제안은 이슈를 통해 제출해주세요.

## 문의

- **Maintainer**: Sangho Lee
- **Email**: sangho@microschool.kr

---

**버전**: 1.0.0  
**최종 수정일**: 2025-10-12

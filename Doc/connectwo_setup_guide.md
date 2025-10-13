# Connectwo 로봇 시작 가이드 (라즈베리파이4 + Ubuntu 20.04)

이 문서는 라즈베리파이4에 Ubuntu Server 20.04를 설치하고, ROS Noetic과 Connectwo 로봇을 설정하는 전체 과정을 다룹니다.

## 목차
1. [하드웨어 요구사항](#1-하드웨어-요구사항)
2. [Ubuntu Server 20.04 설치](#2-ubuntu-server-2004-설치)
3. [초기 설정](#3-초기-설정)
4. [ROS Noetic 설치](#4-ros-noetic-설치)
5. [Connectwo 패키지 설정](#5-connectwo-패키지-설정)
6. [하드웨어 연결 및 설정](#6-하드웨어-연결-및-설정)
7. [테스트 및 실행](#7-테스트-및-실행)
8. [GUI 설치 (선택)](#8-gui-설치-선택)
9. [WiFi 설정](#9-wifi-설정)
10. [문제 해결](#10-문제-해결)

---

## 1. 하드웨어 요구사항

### 필수 하드웨어
- **라즈베리파이4** (4GB 이상 RAM 권장)
- **microSD 카드** (32GB 이상 Class 10)
- **STM32F446RE** 보드 (Connectwo 커스텀 모터 제어 보드)
- **이더넷 케이블** (초기 설정용)
- **전원 어댑터** (5V 3A USB-C)
- **키보드, 마우스, 모니터** (초기 설정용)

### 선택 하드웨어
- **RPLidar A1/A2** (SLAM 기능 사용 시)
- **DC 모터 4개** + **MDDS10 모터 드라이버**
- **IMU 센서** (이미 STM32 보드에 통합)

---

## 2. Ubuntu Server 20.04 설치

### 2.1 Ubuntu Server 이미지 다운로드

1. [Ubuntu 공식 사이트](https://cdimage.ubuntu.com/releases/20.04/release/)에서 ubuntu-20.04.5-preinstalled-server-arm64+raspi.img.xz다운로드
   

2. **Raspberry Pi Imager** 다운로드 및 설치
   - Windows: https://www.raspberrypi.com/software/
   - macOS: `brew install --cask raspberry-pi-imager`
   - Linux: `sudo apt install rpi-imager`

### 2.2 이미지 굽기

1. Raspberry Pi Imager 실행
2. **CHOOSE OS** → **Other general-purpose OS** → **Ubuntu** → **Ubuntu Server 20.04.5 LTS (64-bit)**
3. **CHOOSE STORAGE** → microSD 카드 선택
4. **톱니바퀴 아이콘** 클릭하여 고급 설정
   - hostname: `ubuntu` (또는 원하는 이름)
   - SSH 활성화 ✓
   - 사용자 이름/비밀번호 설정 (예: `ubuntu` / `password`)
   - **WiFi 설정은 건너뛰기** (나중에 GUI에서 설정)
5. **WRITE** 클릭

### 2.3 첫 부팅

1. microSD 카드를 라즈베리파이에 삽입
2. **이더넷 케이블**을 라즈베리파이와 공유기에 연결
3. 모니터, 키보드 연결 후 전원 연결
4. 부팅 완료까지 대기 (약 2~3분)
5. 설정한 사용자명/비밀번호로 로그인

### 2.4 IP 주소 확인

```bash
ip addr show
```

이더넷 인터페이스(eth0)의 IP 주소를 확인하세요.

---

## 3. 초기 설정

### 3.1 시스템 업데이트

```bash
sudo apt update
sudo apt upgrade -y
```

**주의**: 업데이트 중 다른 프로세스가 apt를 사용하고 있다면 기다리세요.
```
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock
```
이 메시지가 나오면 5~10분 대기 (자동 업데이트 프로세스)

### 3.2 필수 도구 설치

```bash
sudo apt install -y curl wget git vim net-tools
```

### 3.3 시리얼 포트 권한 설정

```bash
sudo usermod -aG dialout $USER
```

**재부팅 필요**:
```bash
sudo reboot
```

---

## 4. ROS Noetic 설치

### 4.1 ROS 저장소 추가

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
```

### 4.2 키 등록

```bash
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
```

### 4.3 ROS Noetic 설치

```bash
sudo apt update
sudo apt install ros-noetic-ros-base -y
```

설치 시간: 약 15~20분

### 4.4 환경 설정

```bash
echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### 4.5 ROS 의존성 도구 설치

```bash
sudo apt install python3-rosdep python3-rosinstall python3-rosinstall-generator python3-wstool build-essential -y
```

### 4.6 rosdep 초기화

```bash
sudo rosdep init
rosdep update
```

---

## 5. Connectwo 패키지 설정

### 5.1 필수 ROS 패키지 설치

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

### 5.2 Catkin 워크스페이스 생성

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
```

### 5.3 Connectwo 패키지 복사

```bash
# 패키지를 USB나 Git에서 복사
# 예: USB에서 복사
cp -r /media/ubuntu/USB/connectwo_bringup ~/catkin_ws/src/

# 또는 Git 클론 (저장소가 있는 경우)
# git clone https://github.com/your-repo/connectwo_bringup.git
```

### 5.4 워크스페이스 빌드

```bash
cd ~/catkin_ws
catkin_make
```

### 5.5 환경 설정

```bash
echo "source ~/catkin_ws/devel/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

---

## 6. 하드웨어 연결 및 설정

### 6.1 STM32 보드 연결

1. STM32 보드를 USB로 라즈베리파이에 연결
2. 디바이스 확인:
   ```bash
   ls /dev/ttyUSB* /dev/ttyACM*
   ```
   예상 결과: `/dev/ttyUSB0` 또는 `/dev/ttyACM0`

### 6.2 포트 설정

**방법 1: Launch 파일 수정 (빠름)**
```bash
nano ~/catkin_ws/src/connectwo_bringup/launch/connectwo_core.launch
```

다음 라인을 수정:
```xml
<param name="port" value="/dev/ttyUSB0"/>
```
실제 포트 이름으로 변경 (예: `/dev/ttyACM0`)

**방법 2: udev 규칙 설정 (영구적)**

1. 디바이스 정보 확인:
   ```bash
   udevadm info -a -n /dev/ttyUSB0 | grep '{idVendor}\|{idProduct}'
   ```

2. udev 규칙 파일 생성:
   ```bash
   sudo nano /etc/udev/rules.d/99-connectwo.rules
   ```

3. 다음 내용 추가 (idVendor, idProduct는 실제 값으로 교체):
   ```
   # STM32 Connectwo
   SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="5740", SYMLINK+="Connectwo"
   
   # RPLidar (있는 경우)
   SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", SYMLINK+="Rplidar"
   ```

4. 규칙 적용:
   ```bash
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```

5. 디바이스 재연결 후 확인:
   ```bash
   ls -l /dev/Connectwo
   ```

### 6.3 STM32 펌웨어

Connectwo는 **rosserial** 펌웨어가 STM32에 미리 업로드되어 있어야 합니다.
- Baud Rate: **57600**
- 통신 프로토콜: rosserial

---

## 7. 테스트 및 실행

### 7.1 ROS Core 통신 테스트

```bash
roslaunch connectwo_bringup connectwo_core.launch
```

**정상 출력 예시**:
```
[INFO] [xxxxx]: ROS Serial Python Node
[INFO] [xxxxx]: Connecting to /dev/ttyUSB0 at 57600 baud
[INFO] [xxxxx]: Requesting topics...
[INFO] [xxxxx]: Setup publisher on imu [sensor_msgs/Imu]
[INFO] [xxxxx]: Setup subscriber on cmd_vel [geometry_msgs/Twist]
```

### 7.2 토픽 확인

새 터미널에서 (SSH 접속 또는 로컬 터미널):
```bash
source ~/catkin_ws/devel/setup.bash
rostopic list
```

예상 토픽:
- `/cmd_vel` - 모터 제어
- `/imu` - IMU 센서
- `/odom` - 오도메트리
- `/tf` - 좌표 변환

### 7.3 키보드로 모터 제어

```bash
roslaunch connectwo_bringup connectwo_keyboard.launch
```

**키보드 조작**:
- `i` : 전진
- `,` : 후진
- `j` : 좌회전
- `l` : 우회전
- `k` : 정지
- `q/z` : 속도 증가/감소

### 7.4 IMU 데이터 확인

```bash
rostopic echo /imu
```

---

## 8. GUI 설치 (선택)

RViz나 rqt 같은 시각화 도구를 사용하려면 GUI가 필요합니다.

### 8.1 Ubuntu Desktop 설치

```bash
sudo apt install ubuntu-desktop-minimal -y
```

설치 시간: 약 30~40분
디스크 공간: 약 2~3GB 추가 필요

### 8.2 설치 후 재부팅

```bash
sudo reboot
```

재부팅 후 자동으로 GUI 로그인 화면이 나타납니다.

### 8.3 SSH 접속 유지

GUI 설치 후에도 SSH로 원격 접속하려면:
```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

### 8.4 GUI 환경에서 ROS 테스트

**IMU 시각화**:
```bash
roslaunch connectwo_bringup connectwo_view_imu.launch
```

**RPLidar 시각화** (센서 있는 경우):
```bash
roslaunch connectwo_bringup connectwo_view_rplidar.launch
```

**SLAM 실행**:
```bash
roslaunch connectwo_bringup connectwo_slam.launch
```

---

## 9. WiFi 설정

GUI 설치 후 WiFi를 설정할 수 있습니다.

### 9.1 GUI에서 WiFi 설정

1. 화면 우측 상단의 네트워크 아이콘 클릭
2. WiFi 네트워크 선택
3. 비밀번호 입력

### 9.2 명령줄에서 WiFi 설정 (GUI 없는 경우)

```bash
# WiFi 어댑터 확인
ip link show

# nmcli로 WiFi 연결
sudo nmcli device wifi connect "WiFi이름" password "비밀번호"

# 또는 netplan 설정 (고급)
sudo nano /etc/netplan/50-cloud-init.yaml
```

netplan 예시:
```yaml
network:
  version: 2
  wifis:
    wlan0:
      dhcp4: true
      access-points:
        "WiFi이름":
          password: "비밀번호"
```

적용:
```bash
sudo netplan apply
```

### 9.3 연결 확인

```bash
ip addr show wlan0
ping -c 4 8.8.8.8
```

---

## 10. 문제 해결

### 10.1 apt 잠금 에러

```
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock
```

**해결**: 5~10분 대기 (자동 업데이트 프로세스)

강제 해결 (권장하지 않음):
```bash
sudo killall unattended-upgr
sudo rm /var/lib/dpkg/lock-frontend
sudo rm /var/lib/dpkg/lock
sudo dpkg --configure -a
```

### 10.2 시리얼 포트 권한 에러

```
[ERROR] could not open port /dev/ttyUSB0: Permission denied
```

**해결**:
```bash
sudo chmod 666 /dev/ttyUSB0  # 임시
# 또는
sudo usermod -aG dialout $USER
sudo reboot  # 재부팅 필요
```

### 10.3 roslaunch 패키지를 찾을 수 없음

```
RLException: [connectwo_core.launch] is neither a launch file...
```

**해결**:
```bash
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

### 10.4 모터가 안 움직임

1. PWM 신호 확인:
   ```bash
   rostopic echo /cmd_vel
   ```

2. STM32 연결 확인:
   ```bash
   rostopic list | grep imu
   ```

3. 모터 드라이버 전원 확인

### 10.5 이더넷 연결이 안 됨

```bash
# 네트워크 인터페이스 확인
ip link show

# DHCP 재시도
sudo dhclient eth0

# 또는 고정 IP 설정
sudo nano /etc/netplan/50-cloud-init.yaml
```

---

## 11. 추가 정보

### 시스템 사양
- **OS**: Ubuntu 20.04 LTS (64-bit)
- **ROS**: Noetic
- **Python**: 3.8
- **최소 RAM**: 2GB (4GB 권장)
- **최소 저장공간**: 16GB (32GB 권장)

### 주요 포트
- **roscore**: 11311
- **STM32 시리얼**: 57600 baud
- **RPLidar**: 115200 baud

### 유용한 명령어

```bash
# ROS 마스터 확인
rosnode list

# 토픽 모니터링
rostopic echo /imu

# 토픽 주기 확인
rostopic hz /odom

# 네트워크 그래프 (GUI 필요)
rqt_graph

# 모든 ROS 노드 종료
pkill -9 -f ros
```

### 참고 자료
- [ROS Noetic 공식 문서](http://wiki.ros.org/noetic)
- [TurtleBot3 매뉴얼](https://emanual.robotis.com/docs/en/platform/turtlebot3/overview/)
- [rosserial 튜토리얼](http://wiki.ros.org/rosserial)

---

## 라이센스

**비상업적 이용 전용 (Non-Commercial Use Only)**

본 프로젝트는 교육 및 연구 목적으로만 사용할 수 있으며, 상업적 이용은 금지됩니다.

## 문의
- **Maintainer**: Sangho Lee
- **Email**: sangho@microschool.kr

---

**작성일**: 2025-10-12  
**버전**: 1.0.0

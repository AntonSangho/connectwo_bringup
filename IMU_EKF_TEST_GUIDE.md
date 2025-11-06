# IMU + EKF 센서 융합 테스트 가이드

## 변경사항 요약

### 1. connectwo-controller (STM32 펌웨어)
- **파일**: `stm32cubeide/MC_lib/main/ros/src/ros_main.cpp:465-468`
- **변경**: TF 발행 비활성화 (주석 처리)
- **이유**: EKF가 odom->base_footprint transform을 관리하도록

### 2. connectwo_bringup (ROS Launch)
- **파일**: `launch/connectwo_ekf.launch:63`
- **변경**: `publish_tf: false -> true`
- **이유**: EKF가 센서 융합된 TF를 발행

## 빌드 및 플래시

### STM32 펌웨어 빌드
```bash
cd ~/projects/connectwo-controller/stm32cubeide/motor_controller
rm -rf build
mkdir build
cd build
cmake ..
make
```

### 펌웨어 플래시
```bash
make flash
# 또는
st-flash write motor_controller.bin 0x8000000
```

## 테스트 절차

### 1단계: 기본 연결 확인

```bash
# 터미널 1: roscore
roscore

# 터미널 2: 로봇 연결
rosrun rosserial_python serial_node.py /dev/ttyUSB0

# 터미널 3: topic 확인
rostopic list
# 예상 출력:
# /imu
# /odom
# /tresc3/chatter

# IMU 데이터 확인
rostopic echo /imu -n 1

# Odometry 데이터 확인
rostopic echo /odom -n 1
```

### 2단계: EKF 실행 확인

```bash
# 터미널 4: EKF + Gmapping 실행
roslaunch connectwo_bringup connectwo_gmapping_ekf.launch

# 터미널 5: EKF 노드 확인
rosnode list | grep ekf
# 예상 출력: /ekf_localization

# EKF 출력 확인
rostopic echo /odometry/filtered -n 1

# TF 트리 확인
rosrun tf view_frames
# 생성된 frames.pdf 확인:
# map -> odom -> base_footprint -> imu_link
# EKF가 odom->base_footprint를 발행해야 함
```

### 3단계: TF 발행 검증

```bash
# TF가 누가 발행하는지 확인
rostopic echo /tf | grep -A 5 "base_footprint"

# EKF에서 발행되어야 함 (STM32가 아님!)
rosrun tf tf_echo odom base_footprint
# Translation과 Rotation이 출력되어야 함
```

### 4단계: 매핑 테스트

#### A. 직진 테스트
```bash
# 키보드로 직진 (w키)
# 맵에서 직선이 곧게 그려지는지 확인
```

#### B. 회전 테스트 (중요!)
```bash
# 키보드로 제자리 회전 (a 또는 d키)
# 이전보다 맵이 덜 휘어지는지 확인
# 360도 회전 후 원점 복귀 시 맵이 닫히는지 확인
```

#### C. Loop Closure 테스트
```bash
# 사각형 경로로 주행
# 출발점으로 돌아왔을 때 맵이 제대로 닫히는지 확인
```

## 예상 개선 효과

### Before (IMU 없음)
- ❌ 회전 시 맵 왜곡
- ❌ 긴 주행 시 yaw drift
- ❌ Loop closure 실패

### After (IMU + EKF)
- ✅ 회전 시 왜곡 50-70% 감소
- ✅ Yaw drift 38% 개선 (IMU 테스트 결과)
- ✅ Loop closure 성공률 향상

## 문제 해결

### 문제 1: TF가 여전히 STM32에서 발행됨
**증상**: `rosrun tf tf_echo odom base_footprint`에서 여전히 STM32 데이터가 보임

**해결**:
1. 펌웨어가 제대로 플래시되었는지 확인
2. STM32 리셋 (전원 재시작)
3. ros_main.cpp의 주석 처리 확인

### 문제 2: EKF 노드가 실행 안 됨
**증상**: `rosnode list`에 ekf_localization이 없음

**해결**:
```bash
# robot_localization 패키지 설치 확인
rospack find robot_localization

# 없으면 설치
sudo apt-get install ros-noetic-robot-localization
```

### 문제 3: /odometry/filtered가 발행 안 됨
**증상**: EKF 노드는 있지만 topic이 없음

**해결**:
```bash
# /imu와 /odom이 발행되는지 확인
rostopic hz /imu
rostopic hz /odom

# EKF 로그 확인
rosnode info /ekf_localization
```

### 문제 4: 맵 품질이 오히려 나빠짐
**원인**: IMU covariance 값이 부적절할 수 있음

**해결**:
`connectwo_ekf.launch` 파일에서 process_noise_covariance 조정
- 값을 높이면: 센서를 덜 신뢰 (더 부드러운 융합)
- 값을 낮추면: 센서를 더 신뢰 (더 민감한 반응)

## 성능 비교 데이터 수집

### Before 데이터 (odom4 브랜치)
```bash
git checkout odom4
# 펌웨어 빌드 & 플래시
rosbag record -O before_ekf.bag /scan /odom /imu /tf
# 테스트 주행
```

### After 데이터 (imu 브랜치)
```bash
git checkout imu
# 펌웨어 빌드 & 플래시
rosbag record -O after_ekf.bag /scan /odom /imu /odometry/filtered /tf
# 동일한 경로로 테스트 주행
```

### 비교 분석
```bash
# 두 맵 저장
rosrun map_server map_saver -f map_before
rosrun map_server map_saver -f map_after

# 육안 비교:
# - 이중 벽 개수
# - Loop closure 품질
# - 맵 전체 일관성
```

## 다음 단계

성공 시:
1. main 브랜치에 merge
2. 다른 환경에서 추가 테스트
3. 파라미터 미세 조정

실패 시:
1. odom4 브랜치로 롤백
2. 로그 분석 및 이슈 보고
3. 대안 방법 검토 (Cartographer 등)

---
**작성일**: 2025-11-06
**브랜치**: imu
**관련 커밋**: 
- controller: 4fd0c3b
- bringup: d10c2a6

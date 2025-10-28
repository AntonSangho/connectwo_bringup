# robot_localization 사용 가이드

## 개요

`robot_localization`은 여러 센서(엔코더, IMU 등)를 확장 칼만 필터(EKF)로 융합하여 정확한 오도메트리를 제공하는 ROS 패키지입니다.

### 왜 필요한가?

**문제**: 바퀴가 헛돌 때 엔코더 기반 `/odom`이 부정확함
- 바퀴 슬립 → 엔코더는 회전 감지 → 실제로는 이동 안 함
- 맵에서 위치가 틀어짐

**해결**: EKF로 엔코더와 IMU 융합
- 엔코더: 위치(x, y) 추정
- IMU: 회전(yaw) 보정 및 각속도 제공
- 융합: 서로의 단점 보완

---

## 설치

```bash
sudo apt-get install ros-noetic-robot-localization
```

---

## 사용 방법

### 방법 1: EKF만 실행 (테스트용)

```bash
# Terminal 1: STM32 연결 (rosserial)
rosrun rosserial_python serial_node.py /dev/ttyUSB0

# Terminal 2: EKF 실행
roslaunch connectwo_bringup connectwo_ekf.launch

# Terminal 3: 토픽 확인
rostopic echo /odometry/filtered  # 융합된 오도메트리
```

### 방법 2: EKF + gmapping (맵핑)

```bash
# Terminal 1: STM32 + 라이다 + EKF + gmapping
roslaunch connectwo_bringup connectwo_gmapping_ekf.launch

# Terminal 2: RViz 시각화
rviz

# RViz 설정:
# - Fixed Frame: map
# - Add: Map (/map)
# - Add: TF
# - Add: Odometry (/odometry/filtered)
```

---

## EKF 동작 원리

### 입력 센서

1. **`/odom`** (STM32 엔코더 기반)
   - 사용: x, y, yaw, vx, vy, vyaw
   - 장점: 위치 추정
   - 단점: 슬립에 취약

2. **`/imu`** (IMU 센서)
   - 사용: roll, pitch, yaw, 각속도(vyaw)
   - 장점: 회전 정확
   - 단점: 위치 추정 불가

### 출력

- **`/odometry/filtered`**: 융합된 오도메트리
  - 엔코더의 위치 정보 + IMU의 회전 정확도
  - 슬립에 강함

---

## 튜닝 가이드

EKF 성능이 만족스럽지 않을 때 조정할 파라미터:

### 1. 센서 신뢰도 조정

**파일**: `connectwo_ekf.launch`

```xml
<!-- 엔코더를 더 신뢰하려면 -->
<rosparam param="odom0_config">[true,  true,  false, ...]</rosparam>
<!-- 더 많은 true 값 -->

<!-- IMU를 더 신뢰하려면 -->
<rosparam param="imu0_config">[false, false, false,
                                 true,  true,  true, ...]</rosparam>
```

### 2. 프로세스 노이즈 조정

`process_noise_covariance`의 값:
- **높은 값**: 센서를 덜 신뢰, 모델을 더 신뢰
- **낮은 값**: 센서를 더 신뢰

```xml
<!-- x, y 위치 노이즈 (첫 두 값) -->
<rosparam param="process_noise_covariance">[0.05, 0, ...
                                             0,    0.05, ...]</rosparam>
<!-- 0.05 → 0.1로 증가: 엔코더를 덜 신뢰 -->
```

### 3. 주파수 조정

```xml
<!-- EKF 업데이트 주파수 -->
<param name="frequency" value="30"/>  <!-- 기본: 30Hz -->
<!-- 높이면 더 반응이 빠르지만 CPU 사용량 증가 -->
```

---

## 문제 해결

### Q1: `/odometry/filtered` 토픽이 안 나옴

**확인사항:**
```bash
# EKF 노드 실행 중인지 확인
rosnode list | grep ekf

# 입력 토픽이 있는지 확인
rostopic list | grep -E "odom|imu"

# EKF 로그 확인
rosnode info /ekf_localization
```

**해결:**
- `/odom`과 `/imu` 토픽이 발행되고 있어야 함
- Frame ID가 일치해야 함 (`odom`, `base_footprint`)

### Q2: 융합 결과가 이상함

**진단:**
```bash
# 각 센서 데이터 확인
rostopic echo /odom
rostopic echo /imu
rostopic echo /odometry/filtered

# TF 트리 확인
rosrun tf view_frames
evince frames.pdf
```

**해결:**
- `connectwo_ekf.launch`에서 `odom0_config`, `imu0_config` 조정
- 프로세스 노이즈 튜닝

### Q3: 여전히 벽이 중복됨

**원인:**
1. 엔코더 값이 잘못됨 → STM32 디버깅 필요
2. IMU 캘리브레이션 필요
3. 바퀴 슬립이 너무 심함

**해결:**
```bash
# STM32 디버깅 출력 확인
# 시리얼 모니터에서 "ENC: LF=... LR=... RF=... RR=..." 확인

# 로봇을 손으로 들어서 바퀴를 돌려보고 엔코더 값이 증가하는지 확인
```

---

## 비교: 기존 vs EKF

### 기존 방식 (STM32 직접 계산)

**장점:**
- 간단함
- 지연 없음

**단점:**
- 바퀴 슬립에 취약
- 센서 노이즈 그대로 반영

### EKF 방식 (robot_localization)

**장점:**
- 센서 융합으로 정확도 향상
- 슬립 보정
- 노이즈 필터링

**단점:**
- 설정이 복잡함
- 약간의 지연

---

## 다음 단계

1. **STM32 디버깅** (필수)
   ```bash
   # 빌드 & 플래시
   cd /home/anton/projects/connectwo-controller-build/stm32cubeide/motor_controller
   rm -rf build && mkdir build && cd build
   cmake .. && make && make flash

   # 시리얼 모니터로 엔코더 값 확인
   screen /dev/ttyUSB0 115200
   # 출력: "ENC: LF=... LR=... RF=... RR=..."
   ```

2. **EKF 테스트**
   ```bash
   roslaunch connectwo_bringup connectwo_ekf.launch
   rostopic echo /odometry/filtered
   ```

3. **맵핑 테스트**
   ```bash
   roslaunch connectwo_bringup connectwo_gmapping_ekf.launch
   # RViz에서 맵 확인
   ```

4. **튜닝**
   - `connectwo_ekf.launch` 파라미터 조정
   - 반복 테스트

---

## 참고 자료

- [robot_localization 공식 문서](http://docs.ros.org/en/noetic/api/robot_localization/html/index.html)
- [robot_localization 튜닝 가이드](http://docs.ros.org/en/noetic/api/robot_localization/html/configuring_robot_localization.html)
- [EKF vs UKF 비교](http://docs.ros.org/en/noetic/api/robot_localization/html/state_estimation_nodes.html)

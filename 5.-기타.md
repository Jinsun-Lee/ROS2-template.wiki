### 5.1 초음파 센서 launch 실행 명령어
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/9d7da3d1-747e-4674-8daa-26e248a9d466" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/f7a15b05-39de-495c-9d83-dd2b5bce13ca" alt="image" /></td>
  </tr>
</table>

```
sudo killall -9 gazebo gzserver gzclient; ros2 launch simulation_pkg parking_only_sonar_sim.launch.py
``` 
시뮬레이션을 종료하고 싶으면 터미널에서 ctrl + c 입력    
예시 코드에서는 초음파 센서 12개를 사용  
샘플데이터의 값을 1과 5로 사용

<br>  

### 5.2 군집 주행 launch 실행 명령어
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/d9db1315-1307-45fd-b71f-5f61effb5825" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/2cfa805d-fd38-451e-bb3c-6b03815a4cb5" alt="image" /></td>
  </tr>
</table>

```
sudo killall -9 gazebo gzserver gzclient; ros2 launch simulation_pkg platooning_sim.launch.py
``` 
시뮬레이션을 종료하고 싶으면 터미널에서 ctrl + c 입력  
예시 코드에서는 동시 주행하는 차량을 3대를 사용  
1차선 주행, 2차선 주행, 2차선 주행 차량 뒤에서 주행  
```
alias MOVE='ros2 service call /go std_srvs/srv/SetBool "{data: true}"'
alias STOP='ros2 service call /go std_srvs/srv/SetBool "{data: false}"'

alias MOVE2='ros2 service call /car2/go std_srvs/srv/SetBool "{data: true}"'
alias STOP2='ros2 service call /car2/go std_srvs/srv/SetBool "{data: false}"'

alias MOVE3='ros2 service call /car3/go std_srvs/srv/SetBool "{data: true}"'
alias STOP3='ros2 service call /car3/go std_srvs/srv/SetBool "{data: false}"'
```
각각의 차량은 위의 명령어로 제어 가능  
`/go` 앞에는 namespace에 맞게 적절하게 수정

<br>  

### 5.3 자동 채점 launch 실행 명령어
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/b9f32dd3-23c4-4b05-962d-496359622a2e" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/69414c9d-29cb-4dd4-8013-7e42eda4150c" alt="image" /></td>
  </tr>
</table>

```
sudo killall -9 gazebo gzserver gzclient; ros2 launch simulation_pkg lobby_sim.launch.py
``` 
시뮬레이션을 종료하고 싶으면 터미널에서 ctrl + c 입력  
예시 코드에서는 성균관대 반도체관 로비에 경기를 재현해 사용   
```
ros2 service call /reset_simulation std_srvs/srv/Empty
```
직접 리셋하고 싶으면 위의 명령어를 실행
```
ros2 run simulaton_pkg collision_detector_node
```
연습 시 차량 충돌 정보를 확인하고 싶으면 위의 명령어를 실행

<br>  

### 5.4 강화학습 주차 launch 실행 명령어
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/9dc2c41b-d50e-4e62-a3e2-b6e2f24c7fe1" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/c7d6c006-13be-4c69-a0ad-c6273c5e50ba" alt="image" /></td>
  </tr>
</table>

```
sudo killall -9 gazebo gzserver gzclient; ros2 launch simulation_pkg rl_sac_parking_sim.launch.py
``` 
시뮬레이션을 종료하고 싶으면 터미널에서 ctrl + c 입력  
예시 코드에서는 SAC를 적용하여 사용
학습을 먼저 진행한 후 실행  
```
tensorboard --logdir ~/Desktop/SAC_log/
```
학습을 시작한 후, 학습 데이터를 기반으로 모니터링 가능

<br>  

### 5.5 [예시 코드](https://github.com/Jinsun-Lee/ROS2-template/discussions)(추가중정리필요)
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/0fbd1130-3e26-4bcf-86b3-e204b4dc01a1" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/85312568-baf4-45a2-b202-9610f81f9b52" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/e2c00329-23f1-4d9c-a896-83d9a0fece8d" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/0b027c2a-ed51-4983-850f-8366da7621e8" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/12dd5595-e921-43cc-8588-aecd60ca0743" alt="image" /></td>
    <td><img src="https://github.com/user-attachments/assets/8f9cd8fb-0d10-4bcc-a65b-4768b83188f5" alt="image" /></td>
  </tr>
</table>

- [lane_info_extractor_node](https://github.com/Jinsun-Lee/ROS2-template/discussions/categories/lane_info_extractor_node): BEV 변환, 이미지 Publish
- [lidar_obstacle_detector_node](https://github.com/Jinsun-Lee/ROS2-template/discussions/categories/lidar_obstacle_detector_node): LiDAR 데이터 처리
- [traffic_light_detector_node](https://github.com/Jinsun-Lee/ROS2-template/discussions/categories/traffic_light_detector_node): YOLOv8 Instance Segmentation 추론 결과 기반 HSV 색공간 기반 색상 인식
- [motion_planner_node](https://github.com/Jinsun-Lee/ROS2-template/discussions/categories/motion_planner_node): 주행 경로 계획 예시
- 카메라 영상 녹화
- 시뮬레이션 상의 좌표값 저장
- 스플라인 곡선 시각화
- 실시간 궤적 시각화

</br>
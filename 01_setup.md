
# 1.0 ROS 2 Humble 설치
[Ubuntu에서 실행하니 설치를 선행할 것!!!](https://github.com/Jinsun-Lee/ROS2-template/wiki)    
[아래 내용을 전부 한 번에 실행하고 싶으면 참고](https://github.com/Jinsun-Lee/ROS2-template/issues/33)

<br>

설치 스크립트 다운로드
```
sudo apt install -y wget curl gnupg
```
```
curl -L -O https://github.com/Jinsun-Lee/ros2_humble_install_sh/raw/main/run.sh
```

<br>

설치 스크립트 실행
```
sh run.sh
```

<br>

ROS 2 Humble 설치 확인       
새 터미널을 열고 아래 명령어를 입력했을 때 Hello World가 출력되어야 함 
```
source ~/.bashrc
ros2 run demo_nodes_cpp talker
```

<br>

<img width="632" height="190" alt="image" src="https://github.com/user-attachments/assets/d918a79b-1782-4036-97c1-cf1e5ecbe76e" />
<img width="632" height="417" alt="image" src="https://github.com/user-attachments/assets/0a69b31f-00a7-467c-817e-9e5a57c59d95" />

<br><br>



# 1.1 코드 다운로드
```
cd
git clone https://github.com/SKKUAutoLab/H-Mobility-Autonomous-Advanced-Course-Simulation.git ros2_ws 
cd ~/ros2_ws
```

<br>


# 1.2 개발 환경 세팅
```
cd ~/ros2_ws
sh install.sh
source ~/.bashrc
```
레포의 가장 상위 경로에 있는 install.sh 파일 실행   
해당 스크립트로 종속 패키지 설치,모델 파일 복사, bashrc에 설정 추가 등 수행 

<br>

# 1.3 패키지 빌드
인터페이스 패키지 빌드
```
cd ~/ros2_ws
export AMENT_PREFIX_PATH=''
export CMAKE_PREFIX_PATH=''
source /opt/ros/humble/setup.bash
rosdep install -i --from-path src --rosdistro humble -y
```
```
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select interfaces_pkg --allow-overriding interfaces_pkg 
source install/local_setup.bash

colcon build --symlink-install --packages-select camera_perception_pkg --allow-overriding camera_perception_pkg 
source install/local_setup.bash

colcon build --symlink-install --packages-select lidar_perception_pkg --allow-overriding lidar_perception_pkg 
source install/local_setup.bash

colcon build --symlink-install --packages-select decision_making_pkg --allow-overriding decision_making_pkg 
source install/local_setup.bash

colcon build --symlink-install --packages-select serial_communication_pkg --allow-overriding serial_communication_pkg 
source install/local_setup.bash
```

<br>

시뮬레이션 패키지 빌드
```
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install --packages-select simulation_pkg --allow-overriding simulation_pkg
source install/local_setup.bash
```

<br>  

# 1.4 확인
## 1.4.1 가제보 확인
```
gazebo --verbose
```
![image](https://github.com/user-attachments/assets/e90ec9c4-9fed-47c8-997a-20b8e1279205)  
위와 같은 화면이 뜨는지 확인 후, Insert 탭 클릭  
![image](https://github.com/user-attachments/assets/86178c08-5775-4363-9f27-917a4e6b13eb)  
.gazebo/models 경로에 있는 모든 모델들을 확인하기 위해 클릭  
첫 실행에는 위와 같이 로딩 표시가 뜨며 모델이 바로 보이지 않음  
![image](https://github.com/user-attachments/assets/9a158f1b-46e0-4804-9879-f1a5bdaf7e14)  
로딩 표시가 사라진 후에도 일부 모델이 표시되지 않을 경우, 화면에 커서를 대면 확인 가능   
이때 화면을 클릭하지 않아도 됨  
prius hybrid 모델은 특히 오래 걸림  
![image](https://github.com/user-attachments/assets/b884e45d-4ad5-4496-ae60-45f225d48196)  
확인이 끝나면 x를 눌러 종료

<br>

## 1.4.2 rqt 확인
```
rqt
```
![image](https://github.com/user-attachments/assets/1e582bb5-753b-4f3d-b711-226c03252aae)  
위와 같은 화면이 뜨는지 확인

<br>  

# ⭐ 환경 설정 적용
```
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
source install/local_setup.bash
```
ROS2를 사용하기 위해 터미널을 열 때마다 매번 위의 명령어 실행 필요 

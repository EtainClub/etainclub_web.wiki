## Gazebo Mobile Robot Simulator 꾸미기
이번 강좌는 Gazebo를 이용하여 Mobile Robot Simulation 환경을 꾸미는 부분이다.
로봇은 Turtlebot with ASUS Xtion Pro를 사용하고, 추가적으로 Hokuyo 2D Laser Scanner를 부착한다.

### 설명 동영상

### URDF 모델
ROS Indigo에서 제공하는 Turtlebot (Kobuki)의 urdf 파일을 사용하고, Hokuyo laser scanner urdf 파일을 생성한다.
먼저, Turtlebot 관련 urdf 파일 (common_properties.urdf.xacro, turtlebot_gazebo.urdf.xacro, turtlebot_library.urdf.xacro, turtlebot_properties.urdf.xacro)을 복사하여 mobile_robot_sim 패키지에 복사한다. 
```
$ roscd mobile_robot_sim
$ mkdir urdf
$ roscd turtlebot_description
$ cp *.xacro ~/catkin_ws/src/mobile_robot_sim/urdf
```

## Gazebo Mobile 로봇 모델 만들기
이번 강좌는 Gazebo를 이용하여 Mobile 로봇을 만드는 부분이다.
로봇 모델은 Turtlebot with ASUS Xtion Pro를 기본으로 사용하고, 추가적으로 Hokuyo 2D Laser Scanner가 부착된 형태이다.

### 설명 동영상

### URDF 모델
ROS Indigo에서 제공하는 Turtlebot (Kobuki)의 urdf 파일을 사용하고, Hokuyo laser scanner urdf 파일을 생성한다.
먼저, Turtlebot 관련 패키지를 아래와 같이 모두 설치한다.
```
$ sudo apt-get install ros-indigo-turtlebot-*
```
그런 다음, 아래와 같이 Turtlebot 관련 urdf 파일 (common_properties.urdf.xacro, turtlebot_gazebo.urdf.xacro, turtlebot_library.urdf.xacro, turtlebot_properties.urdf.xacro)을 복사하여 mobile_robot_sim 패키지에 복사한다. 
```
$ roscd mobile_robot_sim
$ mkdir urdf
$ roscd turtlebot_description
$ cp *.xacro ~/catkin_ws/src/mobile_robot_sim/urdf
```

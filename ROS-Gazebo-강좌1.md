## Gazebo Mobile Robot Simulator 프로젝트 생성 및 설정

### 프로젝트 생성 및 설정 설명 동영상
동영상

### 프로젝트 생성
프로젝트 이름은 mobile_robot_sim으로 한다. 

- catkin workspace에 패키지를 생성한다. 본 강좌에서는 ~/catkin_ws가 workspace 위치이다.
workspace밑의 src폴더에서 아래 명령을 실행한다.
```
$ catkin_create_pkg mobile_robot_sim
```
- 소스 파일을 생성한다. mobile_robot_sim 폴더 밑에서 아래와 같이 실행한다.
```
$ roscd mobile_robot_sim
$ mkdir src
$ touch src/mobile_robot_sim.cpp
```
roscd로 패키지 이동이나 탭키를 눌렀을 때 패키지가 나타나지 않는다면 아래와 같이 실해한다.
```
$ source ~/catkin_ws/devel/setup.bash
```
- CMakeLists.txt 설정
mobile_robot_sim 패키지 밑에 CMakeLists.txt를 수정한다. 먼저, ```find_package(catkin REQUIRED)```라고 되어 있는 부분에 아래와 같이 필요한 package를 추가한다. 이 부분은 빌드를 할 때 필요한 의존 CMake 패키지들로서, 의존 패키지 각각을 찾는다. 이 때, COMPONENTS라고 선언하게 되면 의존 패키지들을 catkin의 컴포넌트들로 만들어 준다. 따라서, 의존 패키지들을 개별적으로 find_package() 하지 않아도 되므로 편리하다. CMakeLists.txt 각 부분의 보다 자세한 [설명](http://wiki.ros.org/catkin/CMakeLists.txt)을 참고하면 된다. 각 패키지가 뭘 의미하는지는 ROS 위키에서 찾아볼 수 있다. 
```
find_package( catkin REQUIRED COMPONENTS
  roscpp
  std_msgs
  tf2
  tf2_ros
  tf2_sensor_msgs
  roslib
  actionlib
  move_base
)
```
그 다음으로 ```catkin_package( ... )``` 부분을 아래와 같이 수정한다. 이 부분은 빌드시에 include할 디렉터리, 필요한 libraries, 의존 패키지 등을 설정한다.
```
catkin_package(
#  INCLUDE_DIRS include
#  LIBRARIES rvc_sim
  CATKIN_DEPENDS roscpp std_msgs sensor_msgs tf2 tf2_ros
#  DEPENDS system_lib
)
```
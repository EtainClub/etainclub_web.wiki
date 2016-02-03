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
mobile_robot_sim 패키지 밑에 CMakeLists.txt를 수정한다. 먼저, ```find_package(catkin REQUIRED)```라고 되어 있는 부분에 알애ㅘ 같이 필요한 package를 추가한다.

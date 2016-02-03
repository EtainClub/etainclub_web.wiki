## Gazebo Mobile Robot Simulator 프로젝트 생성 및 설정

### 프로젝트 생성 및 설정 설명 동영상
동영상

### 프로젝트 생성
프로젝트 이름은 mobile_robot_sim으로 한다. 

1. catkin workspace에 패키지를 생성한다. workspace밑의 src폴더에서 아래 명령을 실행한다.
```
$ catkin_create_pkg mobile_robot_sim
```

2. 소스 파일을 생성한다. mobile_robot_sim 폴더 밑에서 아래와 같이 실행한다.
```
$ roscd mobile_robot_sim
$ mkdir src
$ touch src/mobile_robot_sim.cpp
```

3. CMakeLists.txt 설정

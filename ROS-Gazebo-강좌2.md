## Gazebo 3D Model 생성
이번 강좌는 Gazebo를 이용하여 Mobile Robot Simulation 환경을 꾸미는 부분이다.
Gazebo의 Building Editor를 이용하여 간단한 3D 환경 모델을 생성한다.

### 설명 동영상

### 3D Model 생성
먼저 패키지 root 디렉터리 밑에 ```worlds```라는 디렉터리를 만든다.
그런 후 gazebo를 실행한다. 만약 설치가 안되어 있다면 아래와 같이 설치 후 실행한다.
ROS Indigo에서 지원하는 공식 gazebo 버전은 2.x 이다. ROS Jade에서는 5.x을 지원하지만 여기서는 Indigo를 사용하기로 한다.
```
$ sudo apt-get install ros-indigo-gazebo-ros-pkgs
$ gazebo
```
gazebo가 처음 실행될 때 모델 정보를 다운로드 받는데 약간 시간이 걸린다. gazebo가 실행되면, 메뉴중 Edit -> Building Editor를 클릭한다.
gazebo 실행화면
![](https://github.com/EtainClub/etainclub/blob/master/assets/img/gazebo_empty.png)


![실행화면](gazebo 실행화면 ![](https://github.com/EtainClub/etainclub/blob/master/assets/img/gazebo_empty.png))
Model을 만들고 왼편의 Save버튼을 눌러 만든 모델을 저장하고, 꼭 왼편 버튼 중 Done을 눌러서 Building Editor를 종료한다.

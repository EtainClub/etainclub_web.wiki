# Gazebo에 kobuki 여러 대 올리기
이번 강좌는 아래 그림과 같이 Gazebo에 kobuki를 여러 대 올리는 방법을 설명한다.
[이전 강좌](ROS-Kinetic-강좌1)의 kobuki_hokuyo 패키지에 추가하여 작업 한다. 이번 강좌에서는 소스 파일을 생성하지 않고 urdf 파일과 launch 파일만을 이용하려고 한다.

![](https://github.com/EtainClub/etainclub/blob/master/assets/img/kinetic/multiple_kobuki.png)

## kobuki 색깔 추가
kobuki_description 패키지가 없다면 설치한다.
```
sudo apt-get install ros-kinetic-kobuki-description
```
kobuki_description 패키지의 meshes 디렉터리 밑에 main_body.dae라는 파일이 있다.
이 파일을 색깔별로 복사하여 생성한다. 여기서는 검정, 파랑, 초록, 하양 4가지 파일을 만든다.
파일 이름은 main_body_black.dae, main_body_blue.dae, main_body_green.dae, main_body_white.dae로 하기로 한다.
main_body_black.dae 파일을 에디터로 열어보면 아래와 같은 코드를 찾아간다.
```
<technique sid="common">
          <blinn>
            <emission>
     	      <!-- change color here -->
              <color>0 0 1 1</color>
            </emission>
            ...
```

여러 대의 kobuki를 색깔로 구별하기 위해 kobuki의 top plate 색깔을 다르게 하여 urdf 파일을 만든다.


# Kobuki 모델에 Hokuyo 센서 모델 추가하기서
이번 강좌는 ROS Indigo에서 했던 내용을 Kinectic 버전으로 수정한다.
[참고 사이트](https://github.com/DaikiMaekawa/sandbox/tree/master/robot_model_example)

## 준비 사항
이번 강좌를 따라하기 위해서는 Kinectic용 kobuki package들이 설치되어 있어야 한다.
[이곳](https://github.com/rohbotics/kobuki_desktop/tree/kinetic)에서 kobuki_desktop을 clone한 후 branch를 kinetic으로 변경한다.
```
$ cd ~/catkin_ws/src
$ git clone https://github.com/rohbotics/kobuki_desktop.git
$ git checkout kinetic
```
이번 강좌를 위해서 package를 하나 만든다.
```
$ cd ~/cakin_ws/src
$ catkin_create_pkg kobuki_hokuyo
```

## Kobuki URDF 준비
Kobuki의 URDF를 변경할 것이므로, 변경할 URDF 파일을 자신의 package로 복사한다.

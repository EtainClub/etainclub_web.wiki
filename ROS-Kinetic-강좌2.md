# Gazebo에 kobuki 여러 대 올리기
이번 강좌는 아래 그림과 같이 Gazebo에 kobuki를 여러 대 올리는 방법을 설명한다.
[이전 강좌](ROS-Kinetic-강좌1)의 kobuki_hokuyo 패키지에 추가하여 작업 한다. 이번 강좌에서는 소스 파일을 생성하지 않고 urdf 파일과 launch 파일만을 이용하려고 한다.

![](https://github.com/EtainClub/etainclub/blob/master/assets/img/kinetic/multiple_kobuki.png)

## kobuki 색깔 추가
kobuki_description 패키지가 없다면 설치한다.
```
sudo apt-get install ros-kinetic-kobuki-description
```
### 색깔별 mesh 파일 생성
kobuki_description 패키지의 meshes 디렉터리 밑에 main_body.dae라는 파일이 있다.
이 파일을 색깔별로 복사하여 생성한다. 여기서는 검정, 파랑, 초록, 하양 4가지 파일을 만든다.
파일 이름은 main_body_black.dae, main_body_blue.dae, main_body_green.dae, main_body_white.dae로 하기로 한다.
main_body_black.dae 파일을 에디터로 열어보면 아래와 같은 코드를 찾아간다.
```
<technique sid="common">
          <blinn>
            <emission>
     	      <!-- change color here -->
              <color>0 0 0 1</color>
            </emission>
            ...
```
위 코드에 주석을 달아놓았는데 주석 밑의 <color> 태그에 값을 변경하면 main_body의 색깔이 변경된다.
<color>태그의 값은 R G B Alpha 값으로 ``<color>0 0 0 1</color>``은 경우 검정색을 나타내고 있다.
이것을 파랑으로 하려면 ``<color>0 0 1 1</color>``로 바꿔주면 된다. 나머지 파일들도 색깔에 맞게 바꿔서 저장한다.

### 색깔별 urdf 파일 생성
[이전 강좌](ROS-Kinetic-강좌1)의 kobuki.urdf.xacro 파일을 색깔별로 복사하여 생성한다.
즉, kobuki_black.urdf.xacro, kobuki_blue.urdf.xacro, kobuki_green.urdf.xacro, kobuki_white.urdf.xacro와 같이 생성한다.
kobuki_black.urdf.xacro 파일을 열어서 먼저 아래와 같이 패키지가 설정되어 있는지 확인한다.
```
<robot name="kobuki" xmlns:xacro="http://ros.org/wiki/xacro">
  <xacro:include filename="$(find kobuki_hokuyo)/urdf/common_properties.urdf.xacro"/>
  <xacro:include filename="$(find kobuki_hokuyo)/urdf/kobuki_gazebo.urdf.xacro"/>
```
만약 find 패키지 부분이 위와 같지 않다면 위와 같이 변경시켜준다.
그 다음 파일에서 아래와 같은 부분을 찾느다.
```
<link name="base_link">
      <visual>
        <geometry>
          <!-- new mesh -->
          <mesh filename="package://kobuki_hokuyo/urdf/meshes/main_body_black.dae" />
        </geometry>
```
위 파일에서 <!-- new mesh -->라고 주석을 달아놓은 곳이 변경할 곳이다.
앞에서 생성한 mesh 파일을 이곳에 적어준다. 위의 경우는 검정색이므로 mesh 파일이 main_body_black.dae이다.
나머지 urdf.xacro 파일들도 색깔별로 맞는 mesh 파일 이름으로 바꿔준다.

그 다음으로는 hokuyo 센서가 추가된 kobuki_hokuyo.urdf.xacro 파일도 색깔별로 복사하여 생성한다.
파일 이름은 kobuki_hokuyo_black.urdf.xacro, kobuki_hokuyo_blue.urdf.xacro, kobuki_hokuyo_green.urdf.xacro, kobuki_hokuyo_white.urdf.xacro로 한다.
kobuki_hokoyo_black.urdf.xacro파일을 열면 아래와 같다.
```
<?xml version="1.0"?>
<robot name="kobuki_hokuyo"
       xmlns:sensor="http://playerstage.sourceforge.net/gazebo/xmlschema/#sensor"
       xmlns:controller="http://playerstage.sourceforge.net/gazebo/xmlschema/#controller"
       xmlns:interface="http://playerstage.sourceforge.net/gazebo/xmlschema/#interface"
       xmlns:xacro="http://ros.org/wiki/xacro">

  <!-- Defines the kobuki component tag. -->
  <xacro:include filename="$(find kobuki_hokuyo)/urdf/kobuki_black.urdf.xacro" /> 
  <!-- include hokuyo model and set its pose -->
  <xacro:include filename="$(find kobuki_hokuyo)/urdf/hokuyo.urdf.xacro"/> 
		<xacro:sensor_hokuyo name="laser" parent="base_link">
        <origin xyz="0 0 0.12" rpy="0 0 0"/>
    </xacro:sensor_hokuyo> 
  <kobuki/> 
</robot>
```
위 코드를 보면 ``<xacro:include filename="$(find kobuki_hokuyo)/urdf/kobuki_black.urdf.xacro" />``부분에 위에서 생성한 kobuki_black.urdf.xacro 파일이 사용되고 있는 것을 알 수 있다. 다른 파일들도 색깔별로 변경하여 저장한다.

이렇게 하면 색깔별 urdf 파일 준비가 완료된다. 이제 이 파일들을 gazebo에서 불러들이는 launch 파일들을 생성한다.

## Single robot launch
앞에서 생성한 것들은 동일한 kobuki 로봇인데 main_body 색깔만 다른 것이다. 따라서 아래와 같이 launch 파일 템플릿을 사용한다. 단, 로봇의 이름, 초기 위치, 색깔 정보를 argument로 받게 한다. robot.launch.xml이란 파일을 만들고 아래와 같이 채워넣는다.
```
<!--
  Spawns Kobuki inside a Gazebo simulation
  -->
<launch>
  <arg name="robot_name" default="mobile_base"/>
  <arg name="init_pose"  default="-x 0 -y 0 -z 0"/>
  <arg name="color" default="black"/>

  <param name="robot_description"
        command="$(find xacro)/xacro.py '$(find kobuki_hokuyo)/urdf/kobuki_hokuyo_$(arg color).urdf.xacro'"/>
  <node pkg="gazebo_ros" type="spawn_model" name="spawn_$(arg robot_name)" 
        args="$(arg init_pose) -unpause -urdf -param robot_description -model $(arg robot_name)" respawn="false">
  </node>

  <node pkg="robot_state_publisher" type="robot_state_publisher" name="robot_state_publisher">
    <param name="publish_frequency" type="double" value="30.0" />
  </node>
  
  <node pkg="nodelet" type="nodelet" name="$(arg robot_name)_nodelet_manager" args="manager"/>
</launch>
```



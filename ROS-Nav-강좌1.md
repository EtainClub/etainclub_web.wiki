# Waypoint Navigation

## explanation

## CMakeLists.txt
```
find_package(PkgConfig)
pkg_search_module(yaml-cpp REQUIRED yaml-cpp)
```
```
## set waypoint navigation
ADD_DEFINITIONS( -D__WAYPOINT_NAV__=1 )
```

```
## waypoint nav node
add_executable( waypoint_nav_node src/waypoint_nav.cpp )

## Specify libraries to link a library or executable target against
target_link_libraries( waypoint_nav_node
  ${catkin_LIBRARIES}
  yaml-cpp
)
```

## mobile_robot_sim.cpp

```
void MRS::run()
{
  int queue_size= 1000; //50;

  // subscribe the scan message. use remap tag for the scan topic name
//  scan_sub_= ros_nh_.subscribe( "hokuyo_scan", queue_size, &MRS::scanCB, this );
  scan_sub_= ros_nh_.subscribe( "scan", queue_size, &MRS::scanCB, this );

  ...

#if !__WAYPOINT_NAV__
  // run the publishing thread; 30Hz
  publish_thread_= new boost::thread( boost::bind( &MRS::publishTransform, this ) );
#endif
  // coverage map publisher
  coverage_map_pub_= ros_nh_.advertise<nav_msgs::OccupancyGrid>( "coverage_map", 1, true );
}
```

```
void MRS::scanCB( const sensor_msgs::LaserScanConstPtr& _scan )
{
  ...

#if !__WAYPOINT_NAV__
  // determine obstacle state
  bool detected= determineObsState( ranges );

  ...
  default:
    ROS_WARN( "Driving state is undefined" );
    break;
  } // end of switch( driving_state_ )
#endif  // end of #if !__WAYPOINT_NAV__
  
  // publish map in case that either no map generated or update time reached
  if( !got_map_ || (_scan->header.stamp - map_updated_time ) > map_update_interval )
  {
    // update the coverage map
    updateCoverageMap( gt_pose_ );
    // publish the coverage map message
    coverage_map_pub_.publish( coverage_map_ );
    // update the time of map updating
    map_updated_time= _scan->header.stamp;
  }
}
```

## turtlebot_hokuyo.launch
```
<launch>
  <!-- waypoint navigation option -->
  <arg name="waypoint_nav" value="true" />
  
  <!-- scan topic name -->
  <arg name="scan_topic" default="/hokuyo_scan" />
  ...

  <!-- include mobile robot sim launch file -->   
  <include file="$(find mobile_robot_sim)/launch/includes/mrs.launch.xml"> 
    <arg name="waypoint_nav" value="$(arg waypoint_nav)"/>
    <arg name="scan_topic" value="$(arg scan_topic)" />
    <arg name="init_x"     value="$(arg init_x)"/>
    <arg name="init_y"     value="$(arg init_y)"/>
    <arg name="init_theta" value="$(arg init_theta)"/> 
  </include>

<!-- waypoint navigation -->
  <group if="$(arg waypoint_nav)" >    
    <!-- gmapping -->
    <include file="$(find turtlebot_navigation)/launch/includes/gmapping.launch.xml">
      <arg name="scan_topic" value="$(arg scan_topic)" /> 
    </include>
    <!-- Move base -->
    <include file="$(find turtlebot_navigation)/launch/includes/move_base.launch.xml"> 
      <arg name="laser_topic" value="$(arg scan_topic)" />
    </include>     
    <!-- waypoint navigation -->
    <include file="$(find mobile_robot_sim)/launch/includes/waypoint_nav.launch.xml" />
  </group>
</launch>
```

## mrs.launch.xml
<launch>  
  <arg name="waypoint_nav" default="false" />
  <arg name="scan_topic" default="/scan" />
  ...
  <!-- mobile robot sim node -->  
  <node pkg="mobile_robot_sim" type="mobile_robot_sim_node" name="mobile_robot_sim_node" output="screen" args="-init_x $(arg init_x) -init_y $(arg init_y) -init_theta $(arg init_theta)">
    <remap from="scan" to="$(arg scan_topic)"/> 

    ...

  </node>
</launch>

## waypoint_nav.cpp

```

//////////// ros related
// ros
#include <ros/ros.h>
// ros package to access package directory
#include <ros/package.h>
// move base
#include <move_base_msgs/MoveBaseAction.h>
// simple move action
#include <actionlib/client/simple_action_client.h>
// stamped point message
#include <geometry_msgs/PointStamped.h>
// tf2 matrix
#include <tf2/LinearMath/Matrix3x3.h>
#include <tf2/LinearMath/Quaternion.h>
#include <tf2/LinearMath/Transform.h>
// yaml file handling
#include <yaml-cpp/yaml.h>
//
#include <fstream>

// typedef
typedef actionlib::SimpleActionClient<move_base_msgs::MoveBaseAction> MoveBaseClient;

// parameter struct
struct WaypointNavParam
{
  // waypoint filename
  std::string waypoints_filename;
  // reference frame. the robot wil move based on this frame
  std::string ref_frame;
  // number of runs
  int num_runs;

};

template<typename T>
void operator >> ( const YAML::Node& node, T& i )
{
    i= node.as<T>();
}

/*
 * Waypoint Navigation class
 */
class WaypointNav
{
public:
  ///
  WaypointNav();
  ///
  ~WaypointNav();
  ///
  void init();
  ///
  void run();
  ///
  bool buildWaypointsFromFile();

private:
  /// ros node handle
  ros::NodeHandle ros_nh_;
  ///
  WaypointNavParam params_;
  /// input image file name including the path
  std::string waypoints_filename_;
  /// array of waypoint
  std::vector<geometry_msgs::PointStamped> waypoints_;
};

/*
 * Constructor
 */
WaypointNav::WaypointNav()
{

}

/*
 * Destructor
 */
WaypointNav::~WaypointNav()
{

}

/*
 * Initialize parameters
 */
void WaypointNav::init()
{
  // private node handle for getting parameters
  ros::NodeHandle ros_nh("~");

  // number of runs to repeat the waypoint navigation
  ros_nh.param<int>( "num_loops", params_.num_runs, 1 );

  //// setup waypoints filename
  // input waypoint filename
  ros_nh.param<std::string>( "waypoints_filename", params_.waypoints_filename, "launch/waypoints/waypoints.yaml" );
  // referece frame
  ros_nh.param<std::string>( "ref_frame", params_.ref_frame, "base_link" );
  // get the package path
  std::string pkg_path= ros::package::getPath( "mobile_robot_sim" );
  waypoints_filename_= pkg_path + "/" + params_.waypoints_filename;
#if __DEBUG__
  ROS_INFO( "number of runs: %d", params_.num_runs );
  ROS_INFO( "waypoints filename: %s", waypoints_filename_.c_str() );
#endif
}

/*
 * Run coverage calculation.
 */
void WaypointNav::run()
{
  bool built= buildWaypointsFromFile();
  if( !built )
  {
    ROS_FATAL( "building waypoints from a file failed" );
    return;
  }
  // tell the action client that we want to spin a thread by default
  MoveBaseClient action_client( "move_base", true );

  // wait for the action server to come up
  while( !action_client.waitForServer( ros::Duration(5.0) ) )
  {
    ROS_INFO("Waiting for the move_base action server to come up");
  }

  for( int i=0; i<params_.num_runs; i++ )
  {
    for( int j=0; j<waypoints_.size(); j++ )
    {
      move_base_msgs::MoveBaseGoal goal;
      // send a goal to the robot
      goal.target_pose.header.frame_id= params_.ref_frame;
      goal.target_pose.header.stamp= ros::Time::now();
      goal.target_pose.pose.position.x= waypoints_[j].point.x;
      goal.target_pose.pose.position.y= waypoints_[j].point.y;
      goal.target_pose.pose.position.z= 0.0;

      // convert the degrees to quaternion
      double yaw= waypoints_[j].point.z*M_PI/180.;
      tf2::Quaternion q;
      q.setRPY( 0., 0., yaw );
      goal.target_pose.pose.orientation.x= q.x();
      goal.target_pose.pose.orientation.y= q.y();
      goal.target_pose.pose.orientation.z= q.z();
      goal.target_pose.pose.orientation.w= q.w();

      ROS_INFO("Sending goal: (%.2f, %.2f, %.2f)", goal.target_pose.pose.position.x, goal.target_pose.pose.position.y, goal.target_pose.pose.orientation.z );
      action_client.sendGoal( goal );
      action_client.waitForResult();
      if(action_client.getState() == actionlib::SimpleClientGoalState::SUCCEEDED)
        ROS_INFO("The base moved");
      else
        ROS_INFO("The base failed to move");
      ros::Duration(0.5).sleep();
    }
  }
}

/*
 * Build waypoints from file
 */
bool WaypointNav::buildWaypointsFromFile()
{
  // clear way points vector
  waypoints_.clear();
  try
  {
    // check file open
    std::ifstream ifs( waypoints_filename_.c_str(), std::ifstream::in );
    if( !ifs.good() )
    {
      return false;
    }
    // yaml node
    YAML::Node yaml_node;
    yaml_node= YAML::Load(ifs);
    const YAML::Node &wp_node_tmp= yaml_node[ "waypoints" ];
    const YAML::Node *wp_node= wp_node_tmp ? &wp_node_tmp : NULL;

    if(wp_node != NULL)
    {
      // loop over all the waypoints
      for(int i=0; i < wp_node->size(); i++)
      {
        // get each waypoint
        geometry_msgs::PointStamped point;
        (*wp_node)[i]["point"]["x"] >> point.point.x;
        (*wp_node)[i]["point"]["y"] >> point.point.y;
        (*wp_node)[i]["point"]["th"] >> point.point.z;
        waypoints_.push_back(point);
      }
    }
    else
    {
      return false;
    }
  }
  catch(YAML::ParserException &e)
  {
      return false;
  }
  catch(YAML::RepresentationException &e)
  {
      return false;
  }

  return true;
}

/*
 * main function
 */
int main( int argc, char **argv )
{
  // ros init
  ros::init( argc, argv, "waypoint_nav_node" );

  // create a waypoint navigation instance
  WaypointNav nav;
  // initialize waypoint navigation
  nav.init();
  // ros run
  nav.run();

  // spin ROS
  try
  {
    // ros takes all
    ros::spin();
  }
  catch( std::runtime_error& e )
  {
    ROS_ERROR( "ros spin failed: %s", e.what() );
    return -1;
  }

  return 0;
}
```

## waypoint_nav.launch
```
<!-- waypoints navigation -->
<launch>
  <arg name="num_runs"     default="1"/>
  
  <node pkg="mobile_robot_sim" type="waypoint_nav_node" name="waypoint_nav_node" output="screen" >
    <param name="waypoints_filename" value="launch/waypoints/waypoints.yaml" />
    <param name="ref_frame" value="base_link" />
    <param name="num_runs"    value="$(arg num_runs)"/>
  </node>
</launch>
```
## waypoints.yaml
```
# note that the initial pose is (0, 0, 0)
waypoints:
  - point: #1
      x  : 2.0
      y  : 0.0
      th : 0.0
  - point: #2
      x  : 2.0
      y  : 1.0
      th : 90.0      
  - point: #3
      x  : 3.0
      y  : 1.0
      th : 0.0   
```

## turtlebot_navigation/param/costmap_common_params.yaml

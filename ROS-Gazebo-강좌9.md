# Coverage

## youtube

## include files
```
// boost thread
#include <boost/thread.hpp>
// coverage grid map
#include <nav_msgs/OccupancyGrid.h>
```
## structs and enums 
```
enum
{
  GRID_UNKNOWN= -1,
  GRID_EMPTY= 0,
  GRID_OCCUPIED= 100
};

struct MRSParameters
{
  ...

  /// map grid resolution
  double map_resolution;
  /// map minimum size in x axis
  double map_xmin;
  /// map minimum size in y axis
  double map_ymin;
  /// map maximum size in x axis
  double map_xmax;
  /// map maximum size in y axis
  double map_ymax;
  /// time interval to update the coverage map
  double map_update_interval;

  /// radius of robot baseline
  double robot_radius;
};
```

## modify class

```
class MRS
{
  ...
public:
  /////// coverage map
  /// publish tf; from map frame to odom frame
  void publishTransform();
  /// update the coverage grid map at the current robot pose
  void updateCoverageMap( const geometry_msgs::Pose2D& _pose );

private:
    /////// coverage
  /// coverage map publisher
  ros::Publisher coverage_map_pub_;
  /// coverage grid map
  nav_msgs::OccupancyGrid coverage_map_;
  /// flag for having the coverage map
  bool got_map_;
  /// mutex for coverage map
  boost::mutex map_mutex_;

  /// boost thread for tf publish
  boost::thread* publish_thread_;
};
```

## init
```
void MRS::init( const geometry_msgs::Pose2D& _init_pose )
{
  ...

  ros_nh.param<double>( "map_xmin", params_.map_xmin, -10.0 );
  ros_nh.param<double>( "map_ymin", params_.map_ymin, -10.0 );
  ros_nh.param<double>( "map_xmax", params_.map_xmax, 10.0 );
  ros_nh.param<double>( "map_ymax", params_.map_ymax, 10.0 );
  ros_nh.param<double>( "map_resolution", params_.map_resolution, 0.05 );

  ros_nh.param<double>( "robot_radius", params_.robot_radius, 0.12 );
}
```

## run
```
void MRS::run()
{
  ...

  // run the publishing thread; 30Hz
  publish_thread_= new boost::thread( boost::bind( &MRS::publishTransform, this ) );

  // coverage map publisher
  coverage_map_pub_= ros_nh_.advertise<nav_msgs::OccupancyGrid>( "coverage_map", 1, true );
}
```

## initScan
```
bool MRS::initScan( const sensor_msgs::LaserScanConstPtr& _scan )
{
  ...

  // initialize coverage grid map
  coverage_map_.header.frame_id= params_.map_frame;
  coverage_map_.info.resolution= params_.map_resolution;
  coverage_map_.info.height= int( (params_.map_ymax-params_.map_ymin)/params_.map_resolution );
  coverage_map_.info.width= int( (params_.map_xmax-params_.map_xmin)/params_.map_resolution );
  coverage_map_.info.origin.position.x= params_.map_xmin;
  coverage_map_.info.origin.position.y= params_.map_ymin;
  coverage_map_.info.origin.position.z= 0.0f;
  tf2::Quaternion q;
  q.setRPY( 0.0, 0.0, 0.0 );
  coverage_map_.info.origin.orientation.x= q.x();
  coverage_map_.info.origin.orientation.y= q.y();
  coverage_map_.info.origin.orientation.z= q.z();
  coverage_map_.info.origin.orientation.w= q.w();
  coverage_map_.data.resize( coverage_map_.info.height * coverage_map_.info.width );
}
```

## scan callback
```
void MRS::scanCB( const sensor_msgs::LaserScanConstPtr& _scan )
{
  // increase the scan count
  scan_count_++;
  // handle only if the throttle condition is met
  if( scan_count_%params_.throttle_scans != 0 )
    return;

  // time when the map is updated lastly
  static ros::Time map_updated_time(0,0);
  // map update interval threshold
  ros::Duration map_update_interval;
  map_update_interval.fromSec( params_.map_update_interval );

  ...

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
}	// end of scanCB
```

## publish transform
```
/*
 * Publish transform: odom_frame based on the map frame
 * @param period publishing period
 */
void MRS::publishTransform()
{
  // publish rate 30hz
  ros::Rate rate( 1.0/0.033 );
  // loop
  while( ros::ok() )
  {
    // set identity transform for now
    geometry_msgs::TransformStamped transformStamped;
    transformStamped.header.stamp= ros::Time::now();
    transformStamped.header.frame_id= params_.map_frame;
    transformStamped.child_frame_id= params_.odom_frame;
    transformStamped.transform.translation.x= 0.0;
    transformStamped.transform.translation.y= 0.0;
    transformStamped.transform.translation.z= 0.0;
    tf2::Quaternion q;
    q.setRPY(0.0, 0.0, 0.0);
    transformStamped.transform.rotation.x = q.x();
    transformStamped.transform.rotation.y = q.y();
    transformStamped.transform.rotation.z = q.z();
    transformStamped.transform.rotation.w = q.w();
    // send the tf
    tf2_broadcaster_->sendTransform( transformStamped );
    // sleep for other threads
    rate.sleep();
  }
} // end of publishTransform()
```

## update coverage map
```
/*
 * Update the coverage map.
 * Set occupancy grids within the robot baseline
 * @param pose ground truth pose of the robot
 */
void MRS::updateCoverageMap( const geometry_msgs::Pose2D& _pose )
{
  // indices of grid map boundary
  int xmin_idx= 0;
  int ymin_idx= 0;
  int xmax_idx= coverage_map_.info.width;
  int ymax_idx= coverage_map_.info.height;
  int xmid_idx= int( coverage_map_.info.width/2 );
  int ymid_idx= int( coverage_map_.info.height/2 );
  int left_idx= (_pose.x - params_.robot_radius)/params_.map_resolution + xmid_idx;
  int right_idx= (_pose.x + params_.robot_radius)/params_.map_resolution + xmid_idx;
  int top_idx= (_pose.y - params_.robot_radius)/params_.map_resolution + ymid_idx;
  int bottom_idx= (_pose.y + params_.robot_radius)/params_.map_resolution + ymid_idx;

  // lock the map message
  boost::mutex::scoped_lock lock( map_mutex_ );
  // loop over the grids occupied by the robot
  for( int y=top_idx; y<bottom_idx; y++ )
  {
    for( int x=left_idx; x<right_idx; x++ )
    {
      // boundary check
      if( x < xmin_idx || x >= xmax_idx || y < ymin_idx || y >= ymax_idx )
        continue;
      coverage_map_.data[ y*coverage_map_.info.width + x ]= GRID_OCCUPIED;
    }
  }
  // set stamp
  coverage_map_.header.stamp= ros::Time::now();

  // now we got the map
  if( !got_map_ )
    got_map_= true;
}
```
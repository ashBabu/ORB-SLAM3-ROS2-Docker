### GoPro Visual Odometry

* `git clone --recurse-submodules https://github.com/suchetanrs/ORB-SLAM3-ROS2-Docker.git`
* `cd ORB-SLAM3-ROS2-Docker`
* `docker build --build-arg USE_CI=false --build-arg TARGET=nvidia_gpu -t orb-slam3-humble-nvidia:22.04 .`
* `xhost +`
* `docker compose run --name orb-slam3-ros2-humble --rm orb_slam3_22_humble_nvidia`
* The `FastTrack` folder is already mounted on to the container as `/home/orb/ORBSLAM` as shown in the `docker-compose.yaml`. For testing purposes, add the GoPro video and the `mp4_to_ros_topic.py` code here itself
`cd /home/orb/ORB_SLAM3/ && sudo chmod +x build.sh && ./build.sh`. This will install sophus and other dependencies
`cd /root/colcon_ws/ && rm -rf build && colcon build --symlink-install --cmake-args -DORB_SLAM3_ROS2_WRAPPER_ENABLE_CUDA=ON && source install/setup.bash`. To build with CUDA
* `ros2 launch orb_slam3_ros2_wrapper unirobot.launch.py sensor_config:=mono orb_slam3_param_file:=test_loris_cafe.yaml ros_params_file:=test-loris-cafe-ros-params.yaml`  # for just mono
* `ros2 launch orb_slam3_ros2_wrapper unirobot.launch.py sensor_config:=mono_imu orb_slam3_param_file:=go_pro_mono_imu.yaml ros_params_file:=gopro_mono_imu-ros-params.yaml`  # for mono + IMU
* `docker exec -it orb-slam3-ros2-humble bash`
* `python3 /home/orb/ORB_SLAM3/mp4_to_ros_topic.py`
* The video shows tracking if possible but as of 16 March 2026, monocular vslam does not work!!

### Some usefule sites
* [gopro_ros](https://github.com/AutonomousFieldRoboticsLab/gopro_ros/tree/main): Convert GoPro video to rosbags
    * Cloned the [data_processing](https://github.com/headlightai/data-processing) repo and used gopro_ros to convert gopro videos into rosbags with image and imu data. For a 45 sec video in 4k, the rosbag is 4.2 GB
    * `roslaunch gopro_ros gopro_to_rosbag.launch gopro_video:=/path/to/video.MP4 rosbag:=/home/gopro_rosbag/ros1bag_2026-05-19-10-48-32.bag compressed_image_format:=false`, where rosbag is created by `rosbag record -a` of arbitrary length
    * `ros2 run imu_filter_madgwick imu_filter_madgwick_node --ros-args -r imu/data_raw:=/gopro/imu -r imu/data:=/gopro/imu/filtered -p use_mag:=false` to get the orientation
* [Useful resource](https://joshi-bharat.github.io/projects/gopro/)


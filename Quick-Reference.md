source /opt/ros/kinetic/setup.bash         # One time thingy

mkdir -p rosbook/src                       # Create a directory

cd rosbook/src/                            # Get in

catkin_init_workspace                      # Initialize the ros workspace

cd ..                                      # Get to the right folder to make

catkin_make                                # Make the ros way

source devel/setup.bash                    # This should be done every time a new shell is opened

catkin_create_pkg my_code rospy            # Create a package 

export ROS_HOSTNAME=localhost              # Network configuration before running anything. #Do these 2 lines in .bashrc so that it runs every time

export ROS_MASTER_URI=http://localhost:11311 # More Network configuration

roscore                                      # This is the core service required to connect the nodes etc 

rosrun rospy_tutorials talker                # Start a node

rosrun rospy_tutorials listener              # Start a node

rqt_graph                                    # show the ros graph

./image_view image:=right/image              # Command-line remapping - Ex: When a node on a different namespace is required

./camera __ns:=right                         # Launch a node into a different namespace

./talker __name:=talker1                     # Launch a node as an instance with different name. Ex: when we also need this: ./talker __name:=talker2

roslaunch PACKAGE LAUNCH_FILE                # launch a ros package based on a .launch file. Example Command:

roslaunch rospy_tutorials talker_listener.launch
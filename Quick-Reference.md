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

chmod u+x src/basics/src/topic_publisher.py  # Make file runnable

rosrun basics topic_publisher.py             # Run a python node

rostopic list                                # List out all the available topics

rostopic echo counter                        # Print out a topic on the screen

rostopic echo -n 5 counter                   # Print out only 5 items of a topic on the screen

rostopic hz counter                          # Print out frequence of a topic

rostopic info counter                        # Print out topic type, its publishers and subscribers

rostopic type counter                        # Print out topic type

rostopic find std_msgs/Int32                 # Find out which topics are printing out a certain message type etc

rostopic pub counter std_msgs/Int32 12345    # Publish a number to a topic

rosmsg show Complex                          # Show a certain msg's properties

rosmsg list                                  # List out all msg types

rosmsg package basics                        # List out all msg types in a package

rossrv show WordCount                        # Show a certain service's properties

rossrv list                                  # List out all service types

rossrv package basics                        # List out all service types in a package

rosservice list                              # List out all running services

rosservice info wordCount                    # Information about a particular running service
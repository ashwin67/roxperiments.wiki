source /opt/ros/kinetic/setup.bash         # One time thingy

mkdir -p rosbook/src                       # Create a directory

cd rosbook/src/                            # Get in

catkin_init_workspace                      # Initialize the ros workspace

cd ..                                      # Get to the right folder to make

catkin_make                                # Make the ros way

source devel/setup.bash                    # This should be done every time a new shell is opened

catkin_create_pkg my_code rospy            # Create a package 
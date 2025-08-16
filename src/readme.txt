sudo ip link set can0 up type can bitrate 500000
-> set up CAN (Controller Area Network) interface. Make sure robot is turned on. Open in new terminal

candump can0
-> start listening on can0 interface and log every message.

source install/setup.bash
-> source the package. make sure you are at ros2_ws directory (root directory). Open in new terminal

ros2 run bobby_pkg can_bus_data
-> run the can bus data node to collect info from the robot.

ros2 launch rosbridge_server rosbridge_websocket_launch.xml
-> start ros2 bridge on port 9090. Open in new terminal

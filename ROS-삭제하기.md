# 1. 패키지 삭제
    sudo apt purge ros-*

# 2. 연관된 패키지 삭제
    sudo apt autoremove

# 3. 디렉토리 삭제
    sudo rm -rf /opt/ros
    sudo rm -rf ~/catkin_ws

# 4. ~/.bashrc의 아래 내용 삭제
    source /opt/ros/melodic/setup.bash
    source ~/catkin_ws/devel/setup.bash

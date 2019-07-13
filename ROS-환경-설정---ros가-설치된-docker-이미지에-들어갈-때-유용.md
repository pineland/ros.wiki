* 참고 사이트 : http://wiki.ros.org/ko/ROS/Tutorials/InstallingandConfiguringROSEnvironment

# 1. ROS 기본 환경 설정하기 (ROS 명령어 PATH 추가 등)
만약 ROS가 설치되어 있다면, /opt/ros/<distro>/ 디렉토리가 존재하고 setup.*sh를 찾을 수 있다. 존재하지 않는다면, ROS를 설치해야 한다.  
vi ~/.bashrc에 아래의 명령어를 추가한다.
######
    source /opt/ros/<distro>/setup.bash

# 2. ROS 작업공간 만들고 등록하기
아래의 명령어를 통해 catkin 작업공간을 만들어 본다.
######
    $ mkdir -p ~/catkin_ws/src
    $ cd ~/catkin_ws/src
    $ catkin_init_workspace
**위의 명령들을 실행하고 난 뒤,** 작업공간이 비어있지만(src폴더 안에는 어떤 패키지도 없고 CMakeLists.txt만 존재한다.) **이 작업공간을 "빌드"하는 것이 가능**하다.
######
    $ cd ~/catkin_ws/
    $ catkin_make
현재 폴더를 살펴보면 'build'와 'devel'폴더가 생긴 것을 알 수 있다. 'devel'폴더의 안에는 몇 가지 setup.*sh파일이 들어있다. 이 파일들을 쉘에 등록하면 이 작업공간이 ROS 환경의 최상위에 오버레이된다. 자세한 이해를 위해서는 [catkin 링크](http://wiki.ros.org/catkin)를 확인하기 바란다. ~/.bashrc에 아래의 명령어를 추가하여 작업공간을 등록한다.
######
     source ~/catkin_ws/devel/setup.bash

이제 환경설정은 끝났다. 
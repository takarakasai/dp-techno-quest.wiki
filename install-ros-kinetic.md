# ROS kinetic

## add apt repository

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt-get update
```

## install ROS

```
sudo apt-get install ros-kinetic-desktop-full
```

## initial setup for ROS

```
sudo rosdep init
rosdep update
```

```
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
```
sudo apt-get install python-rosinstall
```

# ref

- [1] http://wiki.ros.org/ja/kinetic/Installation/Ubuntu
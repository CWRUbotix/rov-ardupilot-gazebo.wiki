# Install Dependencies
## Update Packages
Run `sudo apt update`

Run `sudo apt upgrade`

## Install gstreamer
`sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio`

## Install OpenCV
`sudo apt-get install libgtk2.0-dev libgtk-3-dev cmake python3-pip`

If you are using a VM you may get the following message: "Meda change: please insert the disc labeled...". In this case run `sudo sed -i '/cdrom/d' /etc/apt/sources.list` and rerun the previous command.

`pip install numpy`





## Install Gazebo
`curl -sSL http://get.gazebosim.org | sh`

## Set Up Ardusub
`git clone https://github.com/ArduPilot/ardupilot.git`

`cd ardupilot`

`git submodule update --init --recursive`

`Tools/environment_install/install-prereqs-ubuntu.sh -y`

`. ~/.profile`

### Running SITL for the first time
`cd ArduSub`

`sim_vehicle.py -w`

Use ctrl-C to exit SITL

Source: https://ardupilot.org/dev/docs/building-setup-linux.html

## Build Gazebo plugins
Navigate back to your home directory.

`git clone git@github.com:CWRUbotixROV/ardupilot_gazebo.git`

`cd ardupilot_gazebo`

`mkdir build`

`cd build`

`cmake ..`

`make -j4`

`sudo make install`

## Clone Gazebo Models
Navigate back to your home directory.

`git clone git@github.com:CWRUbotixROV/gazebo_rov.git`
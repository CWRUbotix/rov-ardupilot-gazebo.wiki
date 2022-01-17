# Install Dependencies
## Update Packages
Run `sudo apt update`

Run `sudo apt upgrade`

## Install gstreamer
`sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio`

## Install OpenCV
### OpenCV Dependencies
`sudo apt-get install cmake gcc g++ libavcodec-dev libavformat-dev libswscale-dev libgtk2.0-dev libgtk-3-dev python3-pip`

If you are using a VM you may get the following message: "Media change: please insert the disc labeled...". In this case run `sudo sed -i '/cdrom/d' /etc/apt/sources.list` and rerun the previous command.

`pip install numpy`

### Build OpenCV
`git clone https://github.com/opencv/opencv.git`

`cd opencv`

`mkdir build`

`cd build`

`cmake ..`

Before moving on to the next step, first check the output of the `cmake` command. You should see a section titled "Python 3" with 4 lines following. You should see a folder path for "Interpreter", "Libraries", "numpy", and "install path". Scroll up through the output and look for a section title "GUI". Ensure that "GTK+" is marked as "YES". Scroll up and look for a line with "GStreamer: YES". If you have all of these lines in the output, move on to the next step of compiling OpenCV. This step may take up to an hour to run and will take a lot of CPU resources.

`make -j4`

`sudo make install`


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
# First Terminal - ArduSub SITL
Navigate to the `ardupilot/ArduSub` directory. Run `sim_vehicle.py -f gazebo-bluerov2 --out=udp:0.0.0.0:14550 --console`

# Second Terminal - Gazebo
Whenever the terminal is restarted you will first need to navagate to the `gazebo_rov` repository and run `source gazebo.sh`.

To start gazebo, run `gazebo worlds/underwater.world -u`

The `-u` option makes gazebo paused on startup. Add `--verbose` to get debug messages. `words/underwater.world` is the world file being used from the `gazebo_rov` repository.

# Third Terminal - Test Video Stream
This is not required for running the simulation. This is just for testing that the video stream from gazebo is working. Run `gst-launch-1.0  -v udpsrc port=5600 caps='application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264' ! rtph264depay ! avdec_h264 ! videoconvert ! autovideosink fps-update-interval=1000 sync=false`

# Useful Documentation
ArduSub SITL: https://www.ardusub.com/developers/sitl.html

ArduSub pymavlink: https://www.ardusub.com/developers/pymavlink.html
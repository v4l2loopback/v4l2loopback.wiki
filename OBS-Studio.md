# OBS Studio 26.1 and above
You don't have to build a specific plugin anymore. Everything needed is available.
You just have to load the v4l2loopback module 

`modprobe v4l2loopback devices=1 video_nr=10 card_label="OBS Cam" exclusive_caps=1`

and press the "Start Virtual Camera" button in OBS Studio.

If you have multiple v4l2loopback devices, OBS take the first one as it's virtual camera. It looks like you cannot change that.

# OBS Studio 26.0 and below

To stream the output of OBS into a v4l2loopback device for use as a virtual webcam input in Skype, jitsi or any other videoconferencing solution follow these steps:


`modprobe v4l2loopback devices=1 video_nr=10 card_label="OBS Cam" exclusive_caps=1`

To add the video4l2 sink to OBS install this plugin:

First, add dependencies:

## Debian

    sudo apt install qtbase5-dev

## Fedora

    sudo dnf install qt5-qtbase-devel obs-studio-devel

Then build:

    git clone --recursive https://github.com/obsproject/obs-studio.git
    git clone https://github.com/CatxFish/obs-v4l2sink.git
    cd obs-v4l2sink
    mkdir build && cd build
    cmake -DLIBOBS_INCLUDE_DIR="../../obs-studio/libobs" -DCMAKE_INSTALL_PREFIX=/usr ..
    make -j4
    sudo make install

In OBS, go to `Menu → Tools → V4lsinkProperties` and activate the sink

[Source](https://srcco.de/posts/using-obs-studio-with-v4l2-for-google-hangouts-meet.html)
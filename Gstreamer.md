some simple gstreamer examples (assuming that the v4l2loopback-device is /dev/video1)  
you might need to upgrade to a recent version of GStreamer (>=0.10.27) for full support (note that version of Ubuntu-Maverick (0.10.25) might be too old)

# test
feed a test image to a loopback device and read it
## producer
```$ gst-launch videotestsrc ! v4l2sink device=/dev/video1```
## consumer
```$ gst-launch v4l2src device=/dev/video1 ! xvimagesink```
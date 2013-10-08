some simple gstreamer examples (assuming that the v4l2loopback-device is /dev/video1)  
you might need to upgrade to a recent version of GStreamer (>=0.10.27) for full support (note that version of Ubuntu-Maverick (0.10.25) might be too old)

# test
feed a test image to a loopback device and read it
## producer
### videotestsrc
```$ gst-launch videotestsrc ! v4l2sink device=/dev/video1```

Different videotestsrc patterns with different resolutions:
```gst-launch -v videotestsrc pattern=snow ! "video/x-raw-yuv,width=640,height=480,framerate=15/1,format=(fourcc)YUY2" ! v4l2sink device=/dev/video1```
```gst-launch -v videotestsrc pattern=ball ! "video/x-raw-yuv,width=800,height=600,framerate=30/1,format=(fourcc)YUY2" ! v4l2sink device=/dev/video1```
```gst-launch -v videotestsrc pattern=smpte horizontal-speed=1 ! "video/x-raw-yuv,width=1280,height=720,framerate=30/1,format=(fourcc)YUY2" ! v4l2sink device=/dev/video1```

### Desktop capture
```gst-launch -v ximagesrc startx=0 starty=0 endx=1279 endy=1023 ! ffmpegcolorspace ! "video/x-raw-yuv,width=1280,height=1024,framerate=10/1" ! v4l2sink device=/dev/video1```

### Video file as producer
```gst-launch -v filesrc location=test.avi ! avidemux ! ffdec_huffyuv ! ffmpegcolorspace ! v4l2sink device=/dev/video1```

Video file "test.avi" must be encoded with huffyuv codec.

## consumer
```$ gst-launch v4l2src device=/dev/video1 ! xvimagesink```
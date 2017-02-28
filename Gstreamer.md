Some simple gstreamer examples (assuming that the v4l2loopback-device is `/dev/video1`).


# test
feed a test image to a loopback device and read it
## producer
### videotestsrc
```
gst-launch-1.0 videotestsrc ! v4l2sink device=/dev/video1
```

Different videotestsrc patterns with different resolutions:
```
gst-launch-1.0 -v videotestsrc pattern=snow ! "video/x-raw,width=640,height=480,framerate=15/1,format=YUY2" ! v4l2sink device=/dev/video1
gst-launch-1.0 -v videotestsrc pattern=ball ! "video/x-raw,width=800,height=600,framerate=30/1,format=YUY2" ! v4l2sink device=/dev/video1
gst-launch-1.0 -v videotestsrc pattern=smpte horizontal-speed=1 ! "video/x-raw,width=1280,height=720,framerate=30/1,format=YUY2" ! v4l2sink device=/dev/video1
```

### Desktop capture as producer
```
gst-launch-1.0 -v ximagesrc startx=1 starty=1 endx=320 endy=240 ! videoconvert ! "video/x-raw,format=YUY2" ! v4l2sink device=/dev/video1
```

### Video file as producer
```
gst-launch-1.0 -v filesrc location=test.avi ! avidemux ! decodebin ! videoconvert ! "video/x-raw,format=YUY2" ! v4l2sink device=/dev/video1
```
This producer is not infinite. When the file ends, the producer will stos.

### Separate PNG frames as infinite producer
Create frames (in this example video file "test.avi" was encoded with huffyuv codec):
```
mkdir test
gst-launch-1.0 -v filesrc location=test.avi ! avidemux ! decodebin ! videoconvert ! pngenc snapshot=false ! multifilesink location=test/%05d.png
```

Use frames as infinite producer:
```
gst-launch-1.0 -v multifilesrc location=test/%05d.png loop=1 caps="image/png,framerate=30/1" ! pngdec ! videoconvert ! "video/x-raw,format=YUY2" ! v4l2sink device=/dev/video1
```
When producing frames to v4l2sink, framerate can differ from framerate of the original video file. It can be set freely (60, 30, 15, 10, 5 or any other). This allows one to produce different framerates with the same frame set.<br/>
Decoding PNG can consume much CPU time. To reduce the load on the processor use raw YUV frames.

### Separate YUV frames as infinite producer
Create frames (in this example video file "test.avi" was encoded with huffyuv codec with 640x480@30):
```
mkdir test
gst-launch-1.0 -v filesrc location=test.avi ! avidemux ! decodebin ! videoconvert ! videoscale ! videorate ! "video/x-raw,width=640,height=480,framerate=30/1,format=YUY2" ! multifilesink location=test/%05d.yuv
```

Use frames as infinite producer:
```
gst-launch-1.0 -v multifilesrc location=test/%05d.yuv loop=1 caps="video/x-raw,width=640,height=480,framerate=30/1,format=YUY2" ! videoconvert ! v4l2sink device=/dev/video1
```
When producing frames to v4l2sink, framerate can differ from framerate of the original video file. It can be set freely (60, 30, 15, 10, 5 or any other). This allows to produce different framerates with the same frame set.<br/>
Decoding YUV frames does not consume much CPU time. But YUV frames consumes much disk space and memory.

#### NOTE
This exampe doesn't really work yet...


## Consumer
```$ gst-launch-1.0 v4l2src device=/dev/video1 ! xvimagesink```

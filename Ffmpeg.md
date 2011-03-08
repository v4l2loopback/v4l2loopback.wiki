# creating flash movies using FFmpeg

## producer
this is a dummy producer using Gstreamer, forcing the format to I420 (i'm not sure whether this is needed, probably not)  
```gst-launch -v videotestsrc ! "video/x-raw-yuv,width=640,height=360,framerate=30/1,format=(fourcc)I420" ! v4l2sink device=/dev/video1```

## consumer
this encodes the v4l2loopback output into a flash video and writes it to /tmp/flash.flv  
```ffmpeg -f video4linux2 -s 640x360 -i /dev/video1 -r 30 -vcodec libx264 -vpre placebo -b 800k -coder 0 -g 2 -bf 0 -ab 64k -f flv /tmp/flash.flv```
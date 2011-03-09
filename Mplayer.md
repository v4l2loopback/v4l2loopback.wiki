# playing back v4l2loopback devices using MPlayer
## producer
again a dummy producer, using gstreamer  
```gst-launch -v videotestsrc ! "video/x-raw-yuv,width=640,height=360,framerate=30/1,format=(fourcc)I420" ! v4l2sink device=/dev/video1```
## consumer
minimal mplayer playback
```mplayer tv:// -tv device=/dev/video1```

# feeding the pipe with MPlayer's "v4l2" output module
it seems like MPlayer's "v4l2" output module is really only meant for MPEG-decoders.
it doesn't support uncompressed video, which is what v4l2loopback is using...


# feeding the pipe with MPlayer's "yuv4mpeg" output module
this currently doesn't work, but i wonder whether it should...
## producer
```mplayer someVideo.mp4 -vo yuv4mpeg:file=/dev/video1```
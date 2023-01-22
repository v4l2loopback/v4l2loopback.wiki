## How to stream the preview image from a photo camera via USB

Webcam image looks noisy and blurry, but you have a top DSLR camera? Stream the preview and use it as an (expensive) webcam:
```sh
gphoto2 --stdout --capture-movie | gst-launch-1.0 fdsrc fd=0 ! decodebin name=dec ! queue ! videoconvert ! tee ! v4l2sink device=/dev/video0
```
[Source](https://stackoverflow.com/questions/12278688/canon-dslr-video-loop-back-using-v4l2loopback-and-edsdk-liveview) Tested with a 5D Mark II.

Same functionality as above, but using FFmpeg instead of GStreamer:
```sh
gphoto2 --stdout --capture-movie | ffmpeg -i - -vf format=yuv420p -f v4l2 /dev/video0
```

This should work with [all the cameras listed here](http://www.gphoto.org/doc/remote/).

You system might mount the camera automatically as a file system and then some gphoto2 commands outpout the error message "cannot claim device". In this case unmount the camera using your file browser or by running `gio mount -s gphoto2`.

Further information about [gPhoto2 can be found here](http://www.gphoto.org/doc/manual/using-gphoto2.html).
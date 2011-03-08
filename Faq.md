Frequently Asked Questions for the v4l2loopback kernel module


Q: I need to use several loopback devices simultaneously. How?

A: use the 'devices' module parameter. e.g. 
```# modprobe v4l2loopback devices=3``` 
will create 3 loopback devices
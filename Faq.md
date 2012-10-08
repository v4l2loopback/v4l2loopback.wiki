Frequently Asked Questions for the v4l2loopback kernel module
***

Q: I need to use several loopback devices simultaneously. How?

A: use the 'devices' module parameter. e.g. 
```# modprobe v4l2loopback devices=3``` 
will create 3 loopback devices

---

Q: How can I use mplayer to write to a v4l2loopback device?

A: Please refer to the [[MPlayer]] examples to see how to do that

---

Q: How can i use skype with v4l2loopback devices?

A: Please refer to the [[Skype]] examples to see how to do that
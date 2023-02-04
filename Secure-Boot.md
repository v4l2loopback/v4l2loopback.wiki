Loading the `v4l2loopback` module in a *Secure Boot* environment
================================================================

If your system has *Secure Boot* enabled, it might refuse to load any unsigned kernel modules.

Typically, you would get something like the following error:
~~~
modprobe: ERROR: could not insert 'v4l2loopback': Operation not permitted
Lockdown: modprobe: unsigned module loading is restricted; see man kernel_lockdown.7
~~~

Go through the following steps to see if it corrects the problem.

(note the name `OBS.priv`, `OBS.der`, and `/CN=OBS/` are the names I just gave it, you can call it whatever you want)

The first six steps only need to be done once:

1. `openssl req -new -x509 -newkey rsa:2048 -keyout OBS.priv -outform DER -out OBS.der -nodes -days 36500 -subj "/CN=OBS/"`
2. `sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 ./OBS.priv ./OBS.der $(modinfo -n v4l2loopback)`
_If you're using Fedora/RHEL/... you have to change `linux-headers-` to `kernels/`_
3. `tail $(modinfo -n v4l2loopback) | grep "Module signature appended"` (confirm that the module is now signed)
4. `sudo mokutil --import OBS.der` - you'll have to make a password at this step **REMEMBER IT!**
5. *Reboot*; You will go through a MOK enrollment process in the BIOS; This is where you need the password from step 4.
6. `mokutil --test-key OBS.der` (this just confirms it's enrolled)
7. `sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 ./OBS.priv ./OBS.der $(modinfo -n v4l2loopback)`
_If you're using Fedora/RHEL/... you have to change `linux-headers-` to `kernels/`_

(Not sure if the last step is needed the first time (since you already do it in in the beginning), but I had it in my notes for another module with the same issue so I'm including it here.)

Now every time there's a kernel update, or the `v4l2loopback` module is updated, you'll have to go through the last step again and reboot.

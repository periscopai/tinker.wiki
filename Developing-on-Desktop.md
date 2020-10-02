# Purpose

I think it would make much more sense to start initial development on desktop before we try to run this stuff on the boards.
The question is what kind of configuration do we need to run all the NVidia SW Stack on our desktops

# Installation on Ubuntu 20.04

Okay, I am taking a chance here and I will try to install deepstream on 20.04

This is based on [those instructions](https://docs.nvidia.com/metropolis/deepstream/dev-guide/index.html#page/DeepStream_Development_Guide/deepstream_quick_start.html#wwpID0E0VF0HA)

## GStreamer Standard stuff
```
sudo apt-get install libssl1.1 libgstreamer1.0-0 gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-tools gstreamer1.0-plugins-ugly gstreamer1.0-libav libgstrtspserver-1.0-0 libjansson4

```
## Update the drivers

Check the version you currently have
```
$modinfo nvidia
filename:       /lib/modules/5.4.0-48-generic/updates/dkms/nvidia.ko
version:        450.66
```
And check the drivers available on the [nvidia display archive](https://www.nvidia.com/en-us/drivers/unix/linux-amd64-display-archive/)







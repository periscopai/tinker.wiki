# Purpose

I think it would make much more sense to start initial development on desktop before we try to run this stuff on the boards.
The question is what kind of configuration do we need to run all the NVidia SW Stack on our desktops

**YOU MUST INSTALL UBUNTU 18.04**

# Installation on Ubuntu 18.04

Okay, I am taking a chance here and I will try to install deepstream on 20.04

This is based on [those instructions](https://docs.nvidia.com/metropolis/deepstream/dev-guide/index.html#page/DeepStream_Development_Guide/deepstream_quick_start.html#wwpID0E0VF0HA)

## GStreamer Standard stuff
```
sudo apt-get install libssl1.1 libgstreamer1.0-0 gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-tools gstreamer1.0-plugins-ugly gstreamer1.0-libav libgstrtspserver-1.0-0 libjansson4 pkg-config libegl1 libglvnd-dev

```

## Graphics Driver

[download the driver 450.51](https://www.nvidia.com/Download/driverResults.aspx/160555/en-us)
and runn the command 

```shell
$ chmod 755 NVIDIA-Linux-x86_64-450.51.run
$ ./NVIDIA-Linux-x86_64-450.51.run
```

## Update the drivers and Cuda

Check the version you currently have
```
$ modinfo nvidia
filename:       /lib/modules/5.4.0-48-generic/updates/dkms/nvidia.ko
version:        450.66
```
Now, the instructions call for installing Cuda 11.1 which comes with it's own driver 

```
$ modinfo nvidia 
filename:       /lib/modules/5.4.0-48-generic/kernel/drivers/video/nvidia.ko
alias:          char-major-195-*
version:        455.23.05
```

So first download the cuda installer matching the version in the instructions into your home dir.
Then remove the existing driver

```
$ sudo dpkg -P $(dpkg -l | grep nvidia-driver | awk '{print $2}')
$ sudo apt autoremove
```
and reboot. In my case, I had to go in recovery mode to install the driver. Once you get the
root prompt, go to location where you downloaded the installer and run it. 

After all this is done, set the env variable, ldconfig and so on and you should be all set. 
to make sure
```
nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2020 NVIDIA Corporation
Built on Tue_Sep_15_19:10:02_PDT_2020
Cuda compilation tools, release 11.1, V11.1.74
Build cuda_11.1.TC455_06.29069683_0
```






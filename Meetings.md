# Meetings

**Table Of Content**
  - [01/13/2021](#01132021)
  - [01/06/2021](#01062021)
  - [10/06/2020](#10062020)

<hr style="border:2px solid gray"> </hr>

# 01/13/2021

## Agenda

 - Moving Forward

### Moving Forward

There is a ton of stuff to run. Right I have been "learning" without producing anything meaningful. 
So I think we need to specify the architecture and start working on some components. 

Here are the things that I see:

- API - What would the rest API look like.
  * Perhaps it would make sense to define user stories - think how would this thing work from the end-user perspective. Doing this should help us understand what needs to be created.
- Backend Server - Do we use Rocket? Or something else? I think we should drop python all together and go Rust all the way. 
  Note that we were looking at FastAPI and there is not equivalent at this time (But this guy seems intent on creating [FastAPI Rust](https://dev.to/dbanty/replacing-fastapi-with-rust-part-2-research-36pj))
- Front End - What technology should we use? 
- WebRTC - This is a long pole. I recently came across [this blog](https://cedricverst.medium.com/streaming-surveillance-cameras-using-webrtc-403ef36795f8). This is interesting because it is very close to what we want to do in terms of video streaming. The blog speaks about WebRTC but the [open source version of kerberos](https://github.com/kerberos-io/opensource) doesn't seem to use webRTC. I was thinking of reaching out to the developer.
- Kubernetes - All right the goal is to deliver this via EKS (which is what Kerberos is doing). 

We ought to decide whether we want to work on an individual piece (divide and conquer) but considering that there is so many new things, I think we should tackle one piece at the time. 


# 01/06/2021

## Agenda

 - Discuss Cloud Approach with WebRTC
 - Discuss Architecture
 - Front End
 - Misc.

### Cloud approach with WebRTC

The idea is to run inference on the Cloud and feed the model over WebRTC using a standard web
browser, this requiring no installation on the client side. The input could be a web or usb 
camera connected to the laptop. Alternatively, one could connect a board like a raspberry pi, 
attached with a camera and establish the session. 

The incoming would be fed in the AI pipeline, and after composition, the resulting video stream 
would be sent back to the client for monitoring. 

![webrct](https://github.com/periscopai/tinker/blob/main/doc/images/webrtc-cloud.png)

### Architecture

This is really open for discussion. But basically connection scaling would take place via *k8s*, where either 
the entire stack would reside in pod or only the backend with a front end in a separate pod. The problem is that 
these pods are not stateless, so requests can not be load balanced randomly. 

![https://github.com/periscopai/tinker/blob/main/doc/images/periscopai-deployment-highlevel.png](https://github.com/periscopai/tinker/blob/main/doc/images/periscopai-deployment-highlevel.png)


### Front End

### Other Topics

I am getting up to speed with Kubernetes. Two things came to my attention recently:

* [microk8s](https://kubernetes.io/blog/2019/11/26/running-kubernetes-locally-on-linux-with-microk8s/) which allows you to create a working kubernetes deployment on your machine, or even add nodes such as our boards. 
* [EKS Distro](https://aws.amazon.com/blogs/opensource/introducing-amazon-eks-distro/) which is basically the same stack that you find on AWS EKS but that you can use to prototype on your own infrastructure. 

*EKS Distro* [can be combined with Microk8s](https://snapcraft.io/eks). thus providing a "AWS EKS" like environment on a single machine.
Finally, there is an [experimental version of Rancher (RK2)](https://rancher.com/blog/2020/rke2-supports-amazon-eks-distro) which supports EKS Distro.

The whole point of this is to create a fully operational k8s cluster on our dev machine that is in no way different with what we would have on AWS EKS (Cloud). 

![https://aws.amazon.com/blogs/opensource/introducing-amazon-eks-distro/](https://d2908q01vomqb2.cloudfront.net/ca3512f4dfa95a03169c5a670a4c91a19b3077b4/2020/11/30/hausenblas_options-1000x.png)

# 10/06/2020

## Agenda

 - [Expectations (Miro)](https://miro.com/app/board/o9J_kjkVHDA=/?moveToWidget=3074457350304728061&cot=14)
 - [Design Decision (Miro)](https://miro.com/app/board/o9J_kjkVHDA=/?moveToWidget=3074457350304435378&cot=12)
 - [Gstreamer Pipeline](https://github.com/periscopai/tinker/blob/main/doc/gstreamer_c_pipeline.md)
 - Random
   - Teams versus Google Meet versus ...

<hr style="border:2px solid gray"> </hr>



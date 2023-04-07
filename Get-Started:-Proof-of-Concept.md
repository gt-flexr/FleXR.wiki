# Prerequisite

This wiki assumes you finished setting up FleXR already. If not, follow [this instruction](https://github.com/jheo4/FleXR/wiki/Installation-Instructions:-Ubuntu-18.04-&-20.04). 

Or, a quick test can be done with our container images -- We assume the host is on Ubuntu 18.04/20.04.
```
# Increase UDP buffer size on host
sudo sysctl -w net.core.rmem_max=26214400
sudo sysctl -w net.core.rmem_default=26214400

# Get docker image
docker pull jheo4/flexr:dev_2004

# Run container
docker run -it \
  --net=host \
  --ipc=host \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix/:/tmp/.X11-unix/ \
  --privileged \
  --name flexr_poc jheo4/flexr:dev_2004
```

# Run simpleAR
## Deployment Scenarios
In FleXR, _**when a developer writes a kernel, it can be flexibly deployed by a user**_. The user does **_not need to change codes for enabling different deployment scenarios_**.

With this tutorial, you locally emulate a sample AR pipeline in 4 different deployment scenarios as introduced in our FleXR paper: **Local**, **Perception**, **Renderer**, and **Full Offloading**. The descriptions are following. The remote kernels are colored blue, and the remote connections are dotted lines. The compression kernels are not added for simplicity.

* **Local**: running all pipeline kernels locally

![](https://github.com/gt-flexr/FleXR_Page/blob/main/figs/local.jpeg)

* **Perception**: running the perception kernel (Marker Detector) remotely with remote connections

![](https://github.com/gt-flexr/FleXR_Page/blob/main/figs/perception.jpeg?raw=true)

* **Renderer**: running the renderer kernel (Retector) remotely with remote connections

![](https://github.com/gt-flexr/FleXR_Page/blob/main/figs/renderer.jpeg?raw=true)

* **Full Offloading**: running the perception and renderer kernels remotely with remote connections

![](https://github.com/gt-flexr/FleXR_Page/blob/main/figs/full.jpeg?raw=true)

## Run!
```
# start & attach to the container
docker start flexr_poc
docker attach flexr_poc

user:~$ cd FleXR
user:~/FleXR$ mkdir build && cd build
user:~/FleXR/build$ cmake .. && make -j$(nproc)
user:~/FleXR/build$ cd ~/FleXR/bin

# You can move the AR overlay with keyboards (WASD + QE) and reset its location with (R)

# Run simple Local
user:~/FleXR/bin$ ./runner -y ../examples/poc/simple_local.yaml

# Run simple Perception
user:~/FleXR/bin$ ./runner -y ../examples/poc/simple_perception.yaml

# Run simple Renderer
user:~/FleXR/bin$ ./runner -y ../examples/poc/simple_renderer.yaml

# Run simple Full Offloading
user:~/FleXR/bin$ ./runner -y ../examples/poc/simple_full.yaml
```

When each case runs, you can check the logs of the kernel executions in `~/FleXR/bin/flexr_logs`. 

# Next
Via this example, you did the tasks as a kernel user who uses the existing kernels via the pipeline recipe.
We have some example pipeline recipes [here]()





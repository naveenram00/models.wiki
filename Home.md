Welcome to the models wiki!

# NVIDIA drivers and CUDA Toolkit

Followed installation instructions on (https://medium.com/@taylordenouden/installing-tensorflow-gpu-on-ubuntu-18-04-89a142325138)

You can install the proper NVIDIA Driver with these instructions (https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-18-04-bionic-beaver-linux)


# Docker

Installed docker 

Installed nvidia-docker (https://github.com/NVIDIA/nvidia-docker)

# TensorFlow Container

Tried running the container at https://hub.docker.com/r/tensorflow/tensorflow/

It worked but we decided to run the code at https://blog.sicara.com/tensorflow-gpu-opencv-jupyter-docker-10705b6cd1d to download the image locally

Got to step "git clone https://githucate with github for some reasonb.com/datitran/object_detector_app.git && cd object_detector_app/" doesn't work because bash can't communicate with github for some reason

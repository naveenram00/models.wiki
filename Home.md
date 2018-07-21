Welcome to the models wiki! below areinstructions on how to install Ubuntu, CUDA, Docker, and Tensoflow the way I did.

# Ubuntu
follow this guide (start at the shrink step): 
http://dailylinuxuser.com/2015/11/how-to-install-ubuntu-linux-alongside.html

When you get to the shrink disk step, create about 160 GB of space for the ubuntu machine

IMPORTANT: When you get to the "Installation Type" page of the installer, make sure to click "Something Else" to specify the proper drive partitions

The partitions should be as follows:

500 MB for... I don't remember exactly what it was called. One of the last options. I think it was like ext4 something. If I’m not there text me a pic of the options

~12 GB Swap Area

~150 GB File system

REALLY IMPORTANT: make sure the installation device is set to the usb, otherwise it won't be able to run the installation.


# NVIDIA drivers and CUDA Toolkit

Followed installation instructions on (https://medium.com/@taylordenouden/installing-tensorflow-gpu-on-ubuntu-18-04-89a142325138)

You can install the proper NVIDIA Driver with these instructions (https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-18-04-bionic-beaver-linux)


# Docker

Installed docker 

Installed nvidia-docker (https://github.com/NVIDIA/nvidia-docker)

# TensorFlow Container

Tried running the container at https://hub.docker.com/r/tensorflow/tensorflow/

It worked but we decided to run the code at https://blog.sicara.com/tensorflow-gpu-opencv-jupyter-docker-10705b6cd1d to download the image locally

when you get to step "sudo docker run -p 8888:8888 --device /dev/video0 --env="DISPLAY" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" -it image_processing bash" run instead "sudo nvidia-docker run -p 8888:8888 --device /dev/video0 --env="DISPLAY" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" -it redaboumahdi/image_processing bash"

Then close and run: "nvidia-docker run -it --privileged --net="host" --rm redaboumahdi/image_processing bash"

This command fixes network communication issues with the command in the tutorial. Now run "apt-get update" to test if the container is communicating with the internet.

Make a folder that can be linked to a folder in the container. I called mine notebooks and located it at ~/repos this can be changed later. (if you called yours something else adjust the code below to reflect your name and filepath)

Had to use :  sudo nvidia-docker run -p 8888:8888 -w /usr/src -v ~/repos:/usr/src redaboumahdi/image_processing:gpu jupyter notebook --allow-root

This binds a folder on the ubuntu machiine with the src folder in the container. Created a jupyter notebook file on localhost which appeared in the ubuntu filesystem!!!

Test it out by creating a new notebook then checking the ubuntu folder you linked

I figured this out by adapting the commands in this article (https://www.dataquest.io/blog/docker-data-science/), but this might not be useful now that we know how to do it.

Once you run the container you're going to have a browser with Jupyter and a terminal showing the logs from what yo're doing in the browser. If you want to run code and do other bash actions you're going to have to open another terminal (ctrl+T) then enter "docker stats" to get the container id of the container then "docker exec -it <CONTAINER ID> bash"
thi will open another bash which can run the code you edit in Jupyter.

Try it out:

Open the container, open the link to Jupyter, open another terminal and start up a bash for the container. Create a new python file "touch test.py"

wait a few seconds and it should appear in the jupyter window. now you can test it out. enter "import tensorflow as tf" and any other testing code {hellow world or something). Save. in the bash window run the program using "python test.py" Hopefully no errors...
Suggested workflow:

clone github code into the linked ubuntu folder. Open in container (in jupyter), edit, run in another terminal (with the container opened, commit changes back to github through ubuntu bash

# Complete docker command

This docker command combines several of the previous docker commands I found on various websites. It sets the ports, work directory, network connection, bound folder, jupyter, etc. this should be you're go to for starting the docker container.

docker run -it     --env="DISPLAY"     --env="QT_X11_NO_MITSHM=1"     --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw"  --privileged --net="host" --rm -p 8888:8888 -w /usr/src -v ~/repos:/usr/src   naveenram00/lego_container jupyter notebook --allow-root


--

alias tfcon='sudo nvidia-docker run -it --privileged --net="host" --rm -p 8888:8888 -w /usr/src -v ~/repos:/usr/src redaboumahdi/image_processing:gpu jupyter notebook --allow-root'

----

docker run -ti --rm        -e DISPLAY=$DISPLAY        -v /tmp/.X11-unix:/tmp/.X11-unix    --privileged --net="host" --rm -p 8888:8888 -w /usr/src -v ~/repos:/usr/src naveenram00/lego_container jupyter notebook --allow-root


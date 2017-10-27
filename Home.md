# Welcome to the openCV-ffmpeg-Installation-steps wiki!

    

Today we are going to Install openCV (3.1.0) and Python2.7 . The OpenCV Library needs to be compiled with ffmpeg to support video I/O but to my surpise OpenCV by default has ffmpeg support DISABLED. So I have to download the Opencv source code and compile it again. I had alot of trouble and also wasted several day in doing it. So I don't want anyone to go through the same again.

**DISCLAIMER : These things worked for me and hope that they work for you also. But I can't assure you anything !!**

# Step 1:

`sudo apt-get update`

`sudo apt-get upgrade`

# Step 2:
Now we need to install developer tools

`sudo apt-get install build-essential cmake git pkg-config`

# Step 3:
Lets install ffmpeg

`sudo add-apt-repository ppa:mc3man/trusty-media`

`sudo apt-get update`

`sudo apt-get install ffmpeg`

# Step 4:
we’ll need our image I/O packages

`sudo apt-get install libjpeg8-dev libtiff4-dev libjasper-dev libpng12-dev`

# Step 5:
the GTK development library for Graphical User Interface(GUI)

`sudo apt-get install libgtk2.0-dev`

# Step 6:
Libraries for processing video streams and accessing individual frames

`sudo apt-get install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev`

# Step 7:
libraries that are used to optimize various routines inside of OpenCV

`sudo apt-get install libatlas-base-dev gfortran`

# Step 8:
Install pip, python package manager

`sudo apt-get install python-pip`

# Step 9:
Python developer tools

`sudo apt-get install python2.7-dev`

# Step 10:
Install numpy package

`sudo pip install numpy`

# Step 11:
Clone OpenCV and OpenCV_contrib from github

`cd ~`

`git clone https://github.com/Itseez/opencv.git`

`cd opencv`

`git checkout 3.1.0`


`cd ~`

`git clone https://github.com/Itseez/opencv_contrib.git`

`cd opencv_contrib`

`git checkout 3.1.0`

# Step 12:
Replacing opencv/modules/videoio/src/cap_ffmpeg_impl.hpp with [cap_ffmpeg_impl.hpp](https://github.com/Ankur-singh/openCV-ffmpeg-Installation-steps/blob/master/cap_ffmpeg_impl.hpp) (copy the contents to cap_ffmpeg_impl.hpp and save it)


# Step 13:
Building the package

`cd ~/opencv`

`mkdir build`

`cd build`

`cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D INSTALL_PYTHON_EXAMPLES=ON -D OPENCV_EXTRA_MODULES_PATH=~/opencv_contrib/modules -D BUILD_EXAMPLES=ON -D WITH_FFMPEG=ON -D INSTALL_C_EXAMPLES=OFF -D WITH_LIB4L=ON -D WITH_V4L=OFF ..`


Compile OpenCV with

`make -j4`


Assuming that OpenCV compiled without error, you can now install it on your Ubuntu system

`sudo make install`

`sudo ldconfig`


Finally to confirm the installation, try running 

`python`

>`import cv2`

>`cv.__version__`   # output '3.1.0'


Or Download [open.py](https://github.com/Ankur-singh/openCV-ffmpeg-Installation-steps/blob/master/open.py) and then run

`python open.py`


Congrats, YOU have successfully installed OpenCV along with ffmpeg support. ENJOY !!!
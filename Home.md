Machine Learning Wiki

# References
Python Data Science Handbook [Book](https://jakevdp.github.io/PythonDataScienceHandbook/) [Notebooks](https://github.com/jakevdp/PythonDataScienceHandbook)

CNN introduction [link](https://adeshpande3.github.io/adeshpande3.github.io/A-Beginner%27s-Guide-To-Understanding-Convolutional-Neural-Networks/).


`The use of Python 3 is highly preferred over Python 2. Consider upgrading your applications and infrastructure if you find yourself still using Python 2 in production today. If you are using Python 3, congratulations — you are indeed a person of excellent taste. —Kenneth Reitz`

# Environments
We use Python under Anaconda for Machine Learning R&D
Install Anaconda for Python 3
Install Open CV

## Mac
Install Anaconda 3.x (latest) from here https://www.anaconda.com/download/#macos
Open a terminal window and run the following install command
`conda install -c conda-forge opencv `

Confirm installation was successful by launching Anaconda-Navigator and from there opening the Spyder IDE.
Once Spyder is running, type `import cv2` and then `cv2.__version__` to validate that the openCV library is accessible to the IDE and to confirm what version has been installed. 



# Deployment
with Flask
[https://peteris.rocks/blog/deploy-flask-apps-using-anaconda-on-ubuntu-server/](https://peteris.rocks/blog/deploy-flask-apps-using-anaconda-on-ubuntu-server/)

# Setup of Ubuntu workstation for Machine Learning
## Operating System 
1 - install Ubuntu 16.04 LTS and 

2 - update / upgrade
> sudo apt-get update
>
> sudo apt-get upgrade

## NVIDIA driver and CUDA
0 - Update Ubuntu and install the graphics drivers

1 - download and install latest NVidia Cuda Driver (choose deb local)
See this page  [https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads)
Operating System - Linux
Architecture - x86_64
Distribution - Ubuntu
Version - 16.04
Installer Type - deb (local)
Download the installer (1.2 GB) or copy it from a previously setup machine.

2- install the NVIDIA CUDA package. This will also install the NVidia graphics card driver. Follow the instructions found in the Debian installer of the `CUDA Quick Start Guide for Linux`
Take care when updating the path, pasting in from the PDF causes line breaks which can lead to corrupt $PATH and $LD_LIBRARY_PATH variables

## Anaconda 
1- [Download Anaconda](https://www.anaconda.com/download/#linux) (Python 3.6 Version, 64 bit installer)
This should leave you with a very large (551Mb) .sh file

2- Install Anaconda
From the terminal run the shell script
> bash AnacondaX-Y.A.B-Linux-x86_64.sh
follow the prompts to install to the default location

select YES when asked "prepend the Anaconda3 install location to PATH"

Install VS Code when prompted

Shut down and start the terminal

## Install OpenCV for Conda

Open a new terminal window and type the command
`conda install -c menpo opencv3`
and type y to install

Validate that OpenCV has been correctly installed by opening the Spyder IDE and typing the following commands
`import cv2`
`cv2.__version__`


## Install PyTorch with anaconda
navigate to [Pytorch](pytorch.org) and make selections based on setup.
Currently We're using OS = Linux, Package Manager = conda, Python = 3.6 and CUDA = 9.1
This procuces the command:
`conda install pytorch torchvision cuda91 -c pytorch`

## Setup environment for the GG WP1 over VB
[[environment for the GG WP1 over VB]]

## Setup system for TF
[[setup system for TF]]

## Interesting sources
* [iPython notebooks of the book: Hands-on Machine Learning with Scikit-Learn and TensorFlow](https://github.com/ageron/handson-ml)
* [Cohort of interesting iPython noteboos in different feilds](https://github.com/Carreau/ipython-wiki/blob/master/A-gallery-of-interesting-IPython-Notebooks.md)
* [iPython notebooks of the book: Deep Learning with Python](https://github.com/fchollet/deep-learning-with-python-notebooks)
* [12 lab bootcamps](https://github.com/bayesianio/applied-dl-2018)
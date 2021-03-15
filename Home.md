
# Docker HandsOn - exercise 1


In this wiki we can find the main steps to create an image of a python script and upload it to DockerHub.

The aim of the exercise is to create an image of a script called _seqClass.py_ that let users get information about whether a motif belongs to:
* a DNA sequence
* an RNA sequence
* may belongs to both of them
* may not belongs to anyone of them

Once the image is created, we check that we can run the script within the corresponding container and then we upload it to DockerHub.

We describe the main steps in three different sections where we combine both code and explanation about the different sections. 

Let's start!

## How to create an image of a python script

First, we need to define what do we need to create an image. We must have a **Dockerfile** containing the instructions (symple syntax) of what has to be done. Each instruction in this file creates a layer in the image. Moreover, we need the file from which we want to get an image, in our case a script of python called **seqClass.py**:

![Needed files](https://raw.githubusercontent.com/PatiGenius/docker_HandsOn/master/needed_image.png)



Our DockerFile looks like:
![DockerFile](https://raw.githubusercontent.com/PatiGenius/docker_HandsOn/master/dockerfile.png)




`docker build -t _image_`: where _image_ in our case is **imagepy**

This image is created from the seqClass.py that we copy from the folder teaching to the directory **exercises** within teaching folder.

## Check that the script can be runned within the corresponding container

## Upload the image to DockerHub








For more details about DockerHub and the **teaching** repository that has been created, you can visit [My Docker Profile ](https://hub.docker.com/repository/docker/21604pgs/teaching)
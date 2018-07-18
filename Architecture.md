![](https://i.imgur.com/p1LNKEj.png)

## Components
### 1. Google Vision Kit
### 2. Client for Data Collection
### 3. AWS EC2 Instance for training models

## General Architecture
The Vision Kit collects raw facial data from a subject and send the data to the client machine via an SSH connection. The client machine then processes the data, generating time series and correlated plot data to be viewed by the user. For custom trained model, the client machine collects google image data pertaining to each class and sends the images to an AWS EC2 Instance. These images are used to retrain the last layer of a Convolutional Neural Network (MobileNet) to create the model. The model is then frozen and compiled for the Vision Kit hardware and sent to the Vision Kit to be used for facial data capture.

## Vision Kit
### Hardware Details 
The primary hardware used for data collection is Google's [AIY Vision Kit](https://aiyprojects.withgoogle.com/vision/). This consists of:
* [Raspberry Pi Zero](https://www.raspberrypi.org/products/raspberry-pi-zero/)
* Raspberry Pi Camera v2
* Vision Bonnet

The Vision Bonnet is an image processing accelerator with a [Movidius VP2 Chip](https://www.movidius.com/myriad2). It allows tensorflow model to run natively on the hardware as opposed to via an API as is commonly done for IoT devices

### Joy Detection Code 
For detecting the subject emotion, the Raspberry Pi's camera image is run through a [face detection model](https://github.com/google/aiyprojects-raspbian/blob/aiyprojects/src/aiy/vision/models/face_detection.py). This model generates a bounding box on a detected face and generates a joy score between 0 and 1 (ranging from frown-0 to smile-1). This model was pretrained, compiled, and loaded with the vision kit.
### Custom Models
So far the system supports two custom models for detection gender and demographic based on the camera image. These models were custom trained on the EC2 instance and loaded onto the pi for usage. The process is described in much more detailed in [the EC2 section below](https://github.com/ritwikbiswas/argos/wiki/Architecture#aws-instance).
### Consolidated scripts
blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah

## Client End
### Data collection workflow
blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah
### Custom Models
blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah

## AWS Instance
### EC2 Instance Details
blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah
### Transfer Learning  
blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah blah


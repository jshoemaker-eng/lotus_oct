# LOngitudinal TUmor Spheroid Optimized Cell Tracker (LOTUS OCT)
A deep learning algorithm for multiclass semantic segmentation of tumor spheroids in Optical Coherence Tomography images.

## Table of contents
* [General info](#general-info)
* [Dataset](#dataset)
* [Technologies](#technologies)
* [Architecture](#architecture)
* [Usage](#usage)
* [References](#references)

## General info
This is the deep learning based approach to segment tumor spheroids Optical Coherence Tomogrpahy images. The main aim of project is to the automate segmentation process by using neural networks. 


## Dataset


	
## Technologies
Project is created with:

* Python version: 3.13.9
* Tensorflow version: 2.21.0
* Numpy version: 2.3.5
* Matplotlib version: 3.10.6
* OpenCV version: 4.13.0
* Keras version: 3.13.2
* Big-FISH version: 0.6.2
* Skimage version: 0.25.2
* Scipy version: 1.16.3
* ImageJ version: 1.8.0
* Tifffile version: 2025.10.4

## Architecture
 
UNet is a specially designed architecture of CNN for image segmentation in different cases, but originally, for biomedical images. It is designed to identify not only bold obvious border lines, but also thin barely noticeable lines. Because of this reason originally it was designed for biomedical images. It is a sequence of convolution that decreases image size till some moment and vice versa upsample it again by adding additional info from corresponding previous layer. Because of this reason it is called UNet, this type of processes create U shaped architecture. Below, you can view a detailed UNet architecture which a used in this work.



## Usage
>json_mask_reading.ipynb

This is jupyter-notebook for converting JSON files with coordinates to segmented masks of original OCT images. For segmenting I used [makesense.ai](<https://www.makesense.ai/>) tool. As result it gives in type of VGG JSON. </br>:hammer_and_wrench: Variables that should be changed:
* *json_file* - local path to VGG JSON file
* *original_images* - local path to original OCT images
* *result_save* - local path to store result images -segmented masks
* *class_dict* - your label names in VGG JSON (segmentation classes)

>unet_model.py

It is python file that contain UNet architecture model as class. This class we will use in the main segmentation file. </br>:heavy_check_mark: *Nothing needs to be changed* 

>LOTUS_OCT_Training.ipynb

It is jupyter-notebook file that contain main part of segmentation algorithm.</br> :hammer_and_wrench: Variables that should be changed:
* *TRAIN_PATH_X* - local path to original OCT images (X-label)
* *TRAIN_PATH_Y* - local path to segmeted OCT imaes, maskes (Y-label)
* *n_classe* - number of classes for segmentation
* *SIZE_X* - width of image (optional, default 640 pixels)
* *SIZE_Y* - height of image (optional, default 640 pixels)

>LOTUS_OCT.ipynb

## References

# LOngitudinal TUmor Spheroid Optimized Cell Tracker with Optical Coherence Tomography (LOTUS OCT<sup>2</sup>)
A software application for semantic segmentation and subsequent morphological analysis of tissue engineered tumor spheroids imaged with Optical Coherence Tomography (OCT). This method enables high-speed, batch processed image analysis that eliminates user variability. 

## Table of contents
* [General info](#general-info)
* [Architecture](#architecture)
* [Dataset](#dataset)
* [Model Training](#model-training)
* [Technologies](#technologies)
* [Usage](#usage)
* [References](#references)

## General info
It outputs accurate measurements of tumor spheroid volume, sphericity, global cell count and cell density, and regional cell densities.


<img src="/imgs/Analysis_Workflow.png">


<img src="/imgs/364well_D10_D4_spheroid_plot.png" width=400 height=400>

## Dataset
The dataset is 200 image slices from a representative OCT image of a 3D tumor spheroid construct.

Images were manually segmented using the [makesense.ai](https://www.makesense.ai/) tool. 

## Architecture
[U-Net](https://www.geeksforgeeks.org/machine-learning/u-net-architecture-explained/) is a type of convolutional neural network primarily used for image segmentation. It is commonly used for biomedical images because it performs well with small amounts of labeled data and is able to detect subtle boundaries.

The following figure depicts a detailed schematic of the UNet architecture used for this project. 
<img src="/imgs/U-Net.png">
The algorithm takes a grayscale OCT image slice as the input and outputs the slice segmented into tumor and background components. 

The U-Net model was trained using an 80/20 train/test data split with random splitting. 
<img src="/imgs/training_validation_results.png">


## Technologies
Project is created with:

* <img src="https://s3.dualstack.us-east-2.amazonaws.com/pythondotorg-assets/media/files/python-logo-only.svg" width=16 height=16> Python version: 3.13.9
* <img src="https://avatars.githubusercontent.com/u/15658638?s=280&v=4" width=16 height=16> Tensorflow version: 2.21.0
* <img src="https://avatars.githubusercontent.com/u/34455048?s=200&v=4" width=16 height=16> Keras version: 3.13.2
* <img src="https://raw.githubusercontent.com/scikit-learn/scikit-learn/main/doc/logos/scikit-learn-logo.png" width=16 height=16> Scikit-learn version: 1.7.2
* <img src="https://avatars.githubusercontent.com/u/288276?s=48&v=4" width=16 height=16> Numpy version: 2.3.5
* <img src="https://avatars.githubusercontent.com/u/215947?s=48&v=4" width=16 height=16> Matplotlib version: 3.10.6
* <img src="https://avatars.githubusercontent.com/u/5009934?s=48&v=4" width=16 height=16> OpenCV version: 4.13.0
* <img src="https://avatars.githubusercontent.com/u/897180?s=48&v=4" width=16 height=16> Skimage version: 0.25.2
* <img src="https://avatars.githubusercontent.com/u/288277?s=48&v=4" width=16 height=16> Scipy version: 1.16.3
* JSON version: 2.0.9
* Tifffile version: 2025.10.4
* CSV version: 1.0


## Usage

> ### `json_annotation_conversion.ipynb`

Variables to change: 
* `JSON_FILE_PATH` - file path for VGG JSON annotations
* `ORIGINAL_IMAGES_PATH` - file path for original OCT images
* `IMAGE_MASKS_PATH` - file path to save segmentation masks
* `class_dict` - segmentation labels in JSON annotations 

> ### `unet_model.py`

No variables to change

> ### `LOTUS_OCT_Training.ipynb`

Variables to change: 
* `SIZE_X` - width of image
* `SIZE_Y` - height of image
* `N_CLASSES` - number of classes for segmentation
* `ORIGINAL_IMAGES_PATH` - file path for original OCT images
* `IMAGE_MASKS_PATH` - file path for segmentation masks
* `MODEL_WEIGHTS_FILE_PATH` - file path to save model weights

> ### `LOTUS_OCT.ipynb`

Variables to change: 
* `INPUT_FOLDER_PATHS` - list of folder paths to analyze 
* `REGIONAL_DENSITY_ANALYSIS` - bool to enable regional cell density analysis 
* `ROI_PLUG_RADIUS` - radius of regional plugs 
* `ROI_PLUG_SPACING` - spacing between regional plugs 
* `SPHEROID_PLOTTING` - bool to enable spheroid cell plotting

> ### `analysis_functions.ipynb`

No variables to change


## References
​Roberge, C. L., Kingsley, D. M., Faulkner, D. E., Sloat, C. J., Wang, L., Barroso, M., Intes, X., & Corr, D. T. (2020). Non-Destructive Tumor Aggregate Morphology and Viability Quantification at Cellular Resolution, During Development and in Response to Drug. Acta Biomaterialia, 117, 322–334. https://doi.org/10.1016/j.actbio.2020.09.042 <br>
Roberge, C. L., Wang, L., Barroso, M., & Corr, D. T. (2022). Non-Destructive Evaluation of Regional Cell Density Within Tumor Aggregates Following Drug Treatment. Journal of Visualized Experiments, 2022(184). https://doi.org/10.3791/64030 
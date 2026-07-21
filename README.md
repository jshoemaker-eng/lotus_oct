# LOngitudinal TUmor Spheroid Optimized Cell Tracker (LOTUS OCT)
A deep learning based algorithm for semantic segmentation and subsequent analysis of tumor spheroids in Optical Coherence Tomography (OCT) images.

## Table of contents
* [General info](#general-info)
* [Dataset](#dataset)
* [Technologies](#technologies)
* [Architecture](#architecture)
* [Model Training](#model-training)
* [Model Usage](#model-usage)
* [References](#references)

## General info
This method is intended to segment OCT images of tumor spheroids and calculate their volume, sphericity, cell count, cell density, and regional cell densities. 


## Dataset
The dataset is 105 image slices from a representative 3D OCT image of a tumor spheroid

	
## Technologies
Project is created with:

* Python version: 3.13.9
* Tensorflow version: 2.21.0
* Numpy version: 2.3.5
* Matplotlib version: 3.10.6
* OpenCV version: 4.13.0
* Keras version: 3.13.2
* Skimage version: 0.25.2
* Scipy version: 1.16.3
* Tifffile version: 2025.10.4
* Matplotlib
* OS
* Glob
* CSV

## Architecture
 
#### `unet_model.py`


## Model Training

#### `json_mask_reading.ipynb`



#### `LOTUS_OCT_Training.ipynb`


## Model Usage


#### `LOTUS_OCT.ipynb`

Input variables:
* `INPUT_FOLDER_PATHS`
* `REGIONAL_DENSITY_ANALYSIS`
* `ROI_PLUG_RADIUS`
* `ROI_PLUG_SPACING`
* `SPHEROID_PLOTTING`

Analysis variables:
* `DOWNSAMPLE_FACTOR_Z`
* `EXPOSURE_CUTOFF`
* `EXPOSURE_GAIN`
* `AREA_THRESHOLD`
* `CELL_COUNT_MIN_SPACING`

Model variables:
* `MODEL_WEIGHTS_FILE_PATH`
* `N_CLASSES`
* `MODEL_SIZE`
* `SCALE_FACTOR_X`
* `SCALE_FACTOR_Y`
* `SCALE_FACTOR_Z`

#### `analysis_functions.ipynb`

* `read_image`
* `image_tracing`
* `segmentation`
* `cell_counter`
* `reference_count_density`
* `roi_reference_points`
* `plot_spheroid_spots`
* `save_spheroid_data`
* `save_roi_data`

## References

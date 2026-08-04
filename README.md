# LOngitudinal TUmor Spheroid Optimized Cell Tracker with Optical Coherence Tomography (LOTUS OCT<sup>2</sup>)
A software application for semantic segmentation and subsequent morphological analysis of tissue engineered tumor spheroids imaged with Optical Coherence Tomography.  

## Table of contents
* [General info](#general-info)
* [Dataset](#dataset)
* [Usage Examples](#usage-examples)
* [Technologies](#technologies)
* [Architecture](#architecture)
* [Model Training](#model-training)
* [Model Usage](#model-usage)
* [References](#references)

## General info
This method enables high-speed, batch processed image analysis that eliminates user variability and outputs accurate measurements of tumor spheroid volume, sphericity, global cell count and cell density, and regional cell densities.


## Dataset
The dataset is 200 image slices from a representative OCT image of a 3D tumor spheroid construct.


## Usage examples
<img src="/imgs/364well_D10_D4_spheroid_spots.png" width=400 height=400>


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

## Architecture
 
> ### `unet_model.py`
<img src="/imgs/U-Net.png" width=500 height=200>


## Model Training

> ### `json_mask_reading.ipynb`



> ### `LOTUS_OCT_Training.ipynb`

<img src="/imgs/training_validation_results.png">

## Model Usage


> ### `LOTUS_OCT.ipynb`

Variables to change: <br>
`INPUT_FOLDER_PATHS` - list of folder paths to analyze <br>
`REGIONAL_DENSITY_ANALYSIS` - bool to enable regional cell density analysis <br>
`ROI_PLUG_RADIUS` - radius of regional plugs <br>
`ROI_PLUG_SPACING` - spacing between regional plugs <br>
`SPHEROID_PLOTTING` - bool to enable spheroid cell plotting


> ### `analysis_functions.ipynb`

`read_image` <br>
`image_tracing` <br>
`segmentation` <br>
`cell_counter` <br>
`reference_count_density` <br>
`roi_reference_points` <br>
`plot_spheroid_spots` <br>
`save_spheroid_data` <br>
`save_roi_data` 


## References
​Roberge, C. L., Kingsley, D. M., Faulkner, D. E., Sloat, C. J., Wang, L., Barroso, M., Intes, X., & Corr, D. T. (2020). Non-Destructive Tumor Aggregate Morphology and Viability Quantification at Cellular Resolution, During Development and in Response to Drug. Acta Biomaterialia, 117, 322–334. https://doi.org/10.1016/j.actbio.2020.09.042 <br>
Roberge, C. L., Wang, L., Barroso, M., & Corr, D. T. (2022). Non-Destructive Evaluation of Regional Cell Density Within Tumor Aggregates Following Drug Treatment. Journal of Visualized Experiments, 2022(184). https://doi.org/10.3791/64030 
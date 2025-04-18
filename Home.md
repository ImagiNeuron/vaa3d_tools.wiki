# Machine Intelligence for Neuron Detection 🧠 🚀 

## Introduction
<img src="https://github.com/user-attachments/assets/60c54706-ab5d-4f8b-836f-9152e408e690" width="120" align="right">

Welcome to the Machine Intelligence for Neuron Detection (MIND) Wiki!

MIND is a platform built with the aim of facilitating deep learning pipelines to automatically segment neuron somas in large scale images of the brain. Its capabilities and how to use them are clearly documented in this wiki. They include the following functions, accessible as a Vaa3D plugin. All functions are run on an open Vaa3D image, either loaded directly from a 3D tiff, or from a TeraFly image. Documentation on how to use TerraConverter to setup TeraFly can be found [here](https://github.com/ImagiNeuron/vaa3d_tools/wiki/Setting-Up-TeraFly).

<p align="center">
  <img src="https://github.com/user-attachments/assets/d4b49961-7d0e-4c23-bc40-cdb00b44b167" alt="image">
</p>

A brief summary of each of the functions are described below:

1. `Isotropic Correction` - adjust the 3D view of images for the true dimensions of a voxel based on the microscopy technique.
2. `Soma Segmentation` - automatically segments neuron somas that have been bounded within spheres around their center of mass with Vaa3D markers. Ouputs a visualization of the segmentation, as well as the binary segmentation file, and a probability model of Neuron Soma sphape obtained through Principal Component Analysis (PCA) on the binary segmentation of somas. The PCA results are also output in a csv file.
3. `PC Analysis` - Intensity Weighted Principal Component Analysis on the original image based on the spherical volume captured by the Vaa3D markers. Results are output in a csv file.
4. `Visualize PCA` - Visualize the results of PCA from the `Soma Segmentation` Function in 3D. The longest PC is shown in green, the second longest in red, and the shortest in cyan.
5. `Visualize Probability Model` - Visualize the probability model output by the Soma Segmenation function in 2D or 3D, as a heatmap with a legend.
6. `Probability Model Legend` - View only the legend of the probability model.
7. `Create Background` - Create a synthetic background for somas based on analysing an open image. Gives access to the synthetic background without having to put somas in it.
8. `Simulate Somas` - Must be run after the `Soma Segmentation` function. Generates sythnetic somas in a sythetic background, along with a corresponding binary segmentatoin. Outputs these as images, along with a csv file containing their PCA results, a marker file locating sythetic somas, an a visualization of the simulation results.

## Functions

We can now describe how to run each of the plugin functions in detail, including any necessary preprocessing steps, inputs, and where outputs of each function are saved to. 

### Isotropic Correction

### Soma Segmentation

### PC Analysis

### Visualize PCA

### Visualize Probability Model

### Probability Model Legend

### Create Background 

### Simulate Somas






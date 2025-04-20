# Setting up TeraFly 

This page summarizes how to setup Terafly with a dataset that consists of a series of 2D tiff slices of the brain that advance along the z axis. 

## TeraConverter
TeraConverter is a tool that processes a database into the multi-resolution format used by TeraFly. The conversion needs only to be done once, and does not require heavy computing performance.

You can have a look at the Vaa3D project's documentation on TeraConverter [here](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/TeraConverter).

As is mentioned in the link above, TeraConverter can be found within the TeraStitcher package, or within Vaa3D itself. The latter method has a GUI but lacks some functionalities. For most cases, however, it is sufficient. This documentation will focus on the version included within Vaa3D.

Open TeraConverter by going into Advanced > Big-Image- Data > TeraConverter:
![image](https://github.com/user-attachments/assets/19e78fbb-e4da-46d1-ab9d-cba0c2356e2a)

In the TeraConverter window, first select your input type in the drop down menu, for a TIFF image stack, this would be `TIFF (series, 2D)`. Then, input the directory containing your images.

Once that is done, the "step 2" section should become available. Now, select your output type: we suggest using the Tiff format instead of the Vaa3D raw format. For most cases, you should select `TIFF (tiled, 3D)`. Then, input the output directory for the converted dataset. The directory you select here will contain a set of directories for each resolution.

You can now select which resolutions you want to process. The topmost resolutions are the higher resolutions, meaning small tiles containing a high precision. These require more storage, but less memory for processing. You can see the size requirement of each resolution in the right hand side column, and an estimate of the memory requirement toward the bottom of the window. If you un-check the lowest resolution (containing images of the entire dataset, in low resolution), you should see the RAM requirement go down by about a factor of 2. 

Finally, you can select the downsampling method. This will not affect how the data looks at the highest resolution, but rather at any other resolution. Choosing "max" will yield a mostly-dark image with few highlights, while "mean" will result in a seemingly more neuron-dense image.

You can now press "start" to start the processing. This will take a while, and the estimates only consider each step (resolution) at a time.

![image](https://github.com/user-attachments/assets/cb69a1cd-76d4-45ae-ad16-a11c77b7a91d)

## TeraFly 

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

Once you have your processed data, you can view it in TeraFly. Click on Advanced > Big-Image- Data > TeraFly. This will open up the main TeraFly navigation pane. 

Open your dataset by clicking on File > Open TeraFly Image. Here, navigate to the directory you selected in the TeraConverter step, **and select one of the `RES` directories** (which one does not matter, the lowest resolution image will always be loaded). Once you confirm, the image will load in the 3D viewer.

### Navigation
#### Vaa3D controls tab
- Using left-click, you can rotate the image. You can have finer control on the rotation by going into the TeraFly panel, selecting the "Vaa3D controls" tab, and using the rotation controls at the bottom. 
- Pressing down shift while left-clicking will pan the image. These controls are pretty finicky and seem to only react to mouse movements above a certain speed, so fine controls are difficult. You can, however, have finer controls using the "zoom & shift" tab in the same location as the rotation controls mentioned above.
- You can crop the image along all three axes by going into the "Vaa3D controls" tab, and using the "Volume cut" section. This is mostly useful to crop along the viewing axis, to reduce noise when viewing a thick cut.
- The "Vol colormap" button in the "Vaa3D controls" tab allows you to adjust the color mapping of the different channels of the image.

#### TeraFly controls tab
- At the top, the drop down allows you to quickly select the desired resolution. The resolution will also change dynamically when you zoom in or zoom out of the image using the mouse wheel on the image.
- The "Zoom-in/out" section allows you to change how the resolution changing reacts to zoom. Changing these thresholds will change how quickly the resolutions are loaded when zooming in/out
- The "Volume of interest (VOI)'s coordinates" section allows you to move to neighboring tiles or going to a specific location.

### 2D view
Whenever an image is loaded in the 3D TeraFly viewer, the corresponding 2D view opens in the background. This allows you to view the same data in 2D if desired, as well as using plugins, which only work on the 2D viewers.


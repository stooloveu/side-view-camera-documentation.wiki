# LabView VIs
There are several versions of the main VI that serve different purposes:
1. 'DropletCapture - v3': Capture droplets using fixed delay.
2. 'DropletCapture - v4': Capture droplets using incremental delay. It can be used to determine optimal delay manually
3. 'DropletCapture - v5': Capture droplets using 'AutoDelay' to determine delay first.
4. 'AutoDelay': Print 25 drops with incremental delay, return center-position delay value based on the images captured. 

# VI front panel
On the front VI, there are some adjustable parameter:
1. 'Print Freq': the printing frequency.
2. 'Camera Sampling Rate': X refers to a photo will be taken every X drops are printed.
3. 'Strobe Light Delay': the delay time between when the drop is fired and when the strobe is triggered.
4. 'Strobe Pulse / Printer Pulse / Cam Pulse Width': any value >= 100 should be fine. You could leave them as default (100)
5. '# of samples': how many photos will be taken in total.

# Image saving location
Images are saving in a designated folder. One can find such a folder address in the back diagram of each VI.

# Run experiment
When the hardware is ready. Simply click and run the VI. The experiment will then be ran by the program and the images will be saved as 'image\*\*.jpeg' in the designated folder.
# Printer settings
Printer settings are managed by the program provided by the manufacturer. To run the LabView code and change the printer settings at the same time, a script program will be needed to do this job. Here, a Python script is preferred. For Windows application, VBS script can be called by the higher-level Python script to actually manipulate the GUI of the printer manager program.

## PipeJet
For PipeJet's BioFluidiX software, the scripts are available and we can run our MATLAB code to control both printer controller parameters and LabView VI.

### Run a single experiment with specific settings
```matlab
[ avg_d, var_d, img_folder] = RunExpr(stroke, str_velocity, waiting_time, arch)
```

`avg_d`: average diameter of drops in pixel

`var_d`: variance of diameters of drops in pixel


`stroke`, `str_velocity`: PipeJet settings

`waiting_time`: time awaited in second for the LabView Program to finish the capture. This time is usually constant and could be determined in advance. Please run the LabView Program manually once to find appropriate value for this.

`arch`: whether to archive the images. This is an advanced feature. When it is set to 1, the program will move the images to another archive sub-folder under the designated folder.

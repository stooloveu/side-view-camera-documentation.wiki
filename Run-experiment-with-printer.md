# Printer settings
Printer settings are managed by the program provided by the manufacturer. To run the LabView code and change the printer settings at the same time, a script program will be needed to do this job. Here, a Python script is preferred. For Windows application, VBS script can be called by the higher level Python script to actually manipulate the GUI of the printer manager program.

## PipeJet
For PipeJet's BioFluidiX software, the scripts are available and we can run our MATLAB code to control both printer controller parameters and LabView VI.

### Run a single experiment with specific settings
```matlab
[ avg_d, var_d img_folder] = RunExpr(stroke, str_velocity, waiting_time, arch)
```

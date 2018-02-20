# Programs
As this system requires several parts working collaboratively, the programs need to be designed in a way that allows maximum compatibility.

## LabView program
The LabView program controls the myRIO as well as captures the images from the camera. It can set trigger signals, adjust probe delay, and change image acquisition settings.

## MATLAB program
The MATLAB program mainly does image processing on captured data and returns statistics with the help of its powerful library.

## BioFluidiX program
This program is only needed when the printer is a PipeJet. It sets the printing parameters of PipeJet.

## Linking program
The so-called linking program is written in various script languages to automatically perform a certain task with the above-mentioned programs included (e.g., change printer settings then start capturing a sequence of images and then process them).
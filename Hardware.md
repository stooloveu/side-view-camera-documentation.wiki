# Components
The system contains mainly 3 components: strobe, camera, and controller.

## Strobe
The strobe is used as a light source. When it flashes, the camera records the shade of the drop. The strobe is part of the MicroDrop system. However, it can be externally triggered for the use of this system.

## Camera
The camera is a PointGrey grey scale camera. It has max frame rate of 25 fps. Its resolution is 1280x960. To be available to this system, it driver is provided by the NI Vision Software instead of its traditional driver.

For more information:

PointGrey Flea 3 USB 3.0 FL3-U3-13Y3M: http://www.ptgrey.com/support/downloads/10120


## Lens
Normally we use a 4.0X telecentric lenses. However, there are other lens available. One can replace the lens for its own purpose, including but not limited to higher zoom-in.

## Controller
The controller of this system is a NI myRIO. It main function is to provide trigger signals and synchronize different parts of the system. It has an on-board 40 Mhz clock.

# Connection
The myRIO, the camera, and the controller of the printer are all directly connected to and managed by a PC through USB port. This allows a central PC and related programs to have the access to collected data and set various parameters of hardware.

## Trigger signal conversion board
All the trigger signals goes through the switching circuit PCB. The PCB only inverts and sends the three trigger signals. The switch on the PCB is for switching between the sources of trigger. The source selected for side-view experiment should be the myRIO.

 
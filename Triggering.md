# Triggering
The capturing of ink drop requires a synchronization of the TIPS jetting, strobe light pulse and camera exposure. The jetting of printer is externally triggered by the myRIO FPGA, instead of the X-Y stage signal when functional printing. The exposure of the camera is triggered externally by the myRIO FPGA. The strobe light is triggered by the myRIO FPGA, with customizable pulse length and strobe delay relative to printer trigger.

# Signal
In this system with the selected hardware, the general rule for trigger signal is to trigger at the rising edge and that the trigger signal width should be a default value of 100 ms.
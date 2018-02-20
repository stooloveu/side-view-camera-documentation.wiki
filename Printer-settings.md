# Description
The only printer setting that matters is that it should recognize trigger signal properly. The trigger signal is about 5-V high and 100-us wide.

For example, for the PipeJet system, one need to set the trigger signal threshold below 5 V to get it work with the side-view camera system. This can be done by sending 'Ti {threshold number in mV}' through serial port. For more information, please refer the PipeJet manual.

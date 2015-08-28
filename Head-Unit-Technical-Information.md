#Overview
##Required Data Input
* Live MPG
* "Trip A" Counter (Trip B does not appear anywhere in the menus it seems)
* Fuel Range (is this calculated internally?)
* LCD backlight and button brightness
* VIN

##Required Data Output
* Setting clock in gauge cluster
* Identification?  Not sending back frames from the head unit to the car does not seem to cause problems with operation.

##HDMI Lockout
The HDMI lockout feature is triggered by a logical OR of two inputs:

1. The car being in a gear that is not park
2. The car travelling at any speed >0

In order to disable this feature, two CAN frames must be modified to set these values properly.  Speed from the GPS does not affect the feature lockout.

##Feature Lockout
Other features are locked out by the head unit when the car is travelling at speed.  In order to enable HDMI, the speed value must be set to zero, so by default, all the locked out features are also enabled.

#Diagnostic Menu
The diagnostic menu on the head unit can be access in the following steps:

1. Enter a menu other than the main one
2. Simultaneously hold down "Power", "Home", and "Eject" buttons
3. Diagnostic menu will appear in a couple of seconds

##B-CAN Flags
List of B-CAN Flags and what they mean

##F-CAN Flags
List of F-CAN Flags and what they mean

##Vehicle Status Flags
|Flag Name   |Value Range   |Meaning               |Data Source                            |
|:-----------|:-------------|:---------------------|:--------------------------------------|
|IG          |[0,1]         |Ignition              |Related to VIN?  F-CAN?                |
|PARK        |[0,1]         |Parking Brake         |B-CAN, ID 0x12F85150 and/or Physical Switch|
|PARK-VIDEO  |[0,1]         |HDMI Video Enable     |B-CAN, ID 0x12F85150                       |
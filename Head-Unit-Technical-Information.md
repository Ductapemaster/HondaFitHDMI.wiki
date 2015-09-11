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

1. The car being in a gear that is not park (BCAN 12F85150)
2. The car travelling at any speed >0 (BCAN 12F85050)

In order to disable this feature, two CAN frames must be modified to set these values properly.  Speed from the GPS does not affect the feature lockout.

##Feature Lockout
Other features are locked out by the head unit when the car is travelling at speed.  In order to enable HDMI, the speed value must be set to zero (BCAN 12F85050), so by default, all the locked out features are also enabled.

#Diagnostic Menu
The diagnostic menu on the head unit can be access in the following steps:

1. Enter a menu other than the main one
2. Simultaneously hold down "Power", "Home", and "Eject" buttons
3. Diagnostic menu will appear in a couple of seconds

##B-CAN Flags
| Flag Name    | Origin                | Meaning                 | Related CAN ID                 |
|--------------|-----------------------|-------------------------|--------------------------------|
| VSPNE        | ???                   | Vehicle Speed (PNE?)    | 12F85050                       |
| AT           | Gauge Control?        | Automatic Transmission? | 12F85150                       |
| ILLUMI       | Gauge Control         | Dash illumination value | 12F85450                       |
| VINNO        | MICU                  | VIN Number              | 16F86250                       |
| ACINFO       | AC Unit (if equipped) | AC Unit information     | ??? (I don't have an AC unit!) |
| STRG_ANG     | Gauge Control/FCAN    | Steering wheel angle    | 12F97150                       |
| ODO_TRIP     | Gauge Control         | Trip A counter (more??) | 12F95F50                       |
| TRICOM1      | Gauge Control         | ???                     | ???                            |
| TRICOM2      | Gauge Control         | ???                     | ???                            |
| TRICOM3      | Gauge Control         | ???                     | ???                            |
| TRICOM4      | Gauge Control         | ???                     | ???                            |
| HLSW_ICU/ICD | ???                   | ???                     | ???                            |
| MICU_ICU/ICD | MICU???               | ???                     | ???                            |

##F-CAN Flags
List of F-CAN Flags and what they mean

##Vehicle Status Flags
| Flag Name              | Flag Type | Meaning                            | Data Source                 |
|------------------------|:---------:|------------------------------------|-----------------------------|
| BACK                   |  Boolean  | Reverse gear active                | BCAN or physical switch     |
| IG                     |  Boolean  | Ignition active                    | Possibly FCAN?              |
| ILL                    |  Boolean  | Dash illumination active           | BCAN                        |
| ILL CANCEL             |  Boolean  | Dash illumination off              | BCAN                        |
| ILL STEP               |  Integer  | Brightness setting.  0-22.         | BCAN, knob on gauge cluster |
| Speed                  |  Integer  | Vehicle Speed in km/h              | BCAN                        |
| PARK-VIDEO             |  Boolean  | Vehicle in park gear               | BCAN                        |
| PARK                   |  Boolean  | Parking brake active               | Physical switch             |
| Current Received VIN   |  Integer  | VIN received from BCAN bus         | BCAN                        |
| Initial registered VIN |  Integer  | First VIN unit was registered with | Stored in unit              |
| Last Registered VIN    |  Integer  | ID of last registered VIN          | Stored in unit              |
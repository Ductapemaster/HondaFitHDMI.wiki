# CAN IDs

| Arbitration ID | Bytes | Functions                                                        |
|----------------|:-----:|------------------------------------------------------------------|
| 0AF81110       |   6   | AC Status (on/off).  Something else?                             |
| 0AF87010       |   2   | Left steering column stick                                       |
| 0AF87110       |   3   | Right steering column stick                                      |
| 0AF97950       |   1   | ?                                                                |
| 0EF81490       |   1   | ?                                                                |
| 0EF81510       |   1   | ?                                                                |
| 0EF82010       |   1   | Door lock solenoid status                                        |
| 0EF82390       |   2   | ?                                                                |
| 0EF86350       |   8   | Individual Wheel Speeds.  Up/Down counters?                      |
| 0EF87372       |   2   | ?                                                                |
| 0EF88190       |   1   | ?                                                                |
| 0EF91250       |   1   | ?                                                                |
| 12F81010       |   5   | Brake pedal and ??                                               |
| 12F82290       |   1   | ?                                                                |
| 12F82C10       |   1   | Cabin Fan Speed                                                  |
| 12F83010       |   1   | Driver door open/close state                                     |
| 12F83110       |   1   | Driver door lock state and switch                                |
| 12F83210       |   1   | Passenger door lock state                                        |
| 12F83410       |   1   | Not related to doors?                                            |
| 12F84010       |   1   | Passenger door open/close state                                  |
| 12F84110       |   1   | Driver rear door lock state                                      |
| 12F84210       |   1   | Passenger rear door lock state                                   |
| 12F84310       |   1   | Trunk open/close state                                           |
| 12F85050       |   6   | Speed and Engine RPM                                             |
| 12F85150       |   4   | Gear Shifter Position and Parking Brake Status                   |
| 12F85250       |   4   | Temperatures?                                                    |
| 12F85450       |   8   | Dash illumination value.  Sunlight sensor?                       |
| 12F85C50       |   1   | ?                                                                |
| 12F86150       |   8   | Byte[0:1] increasing.  Not fuel level.  Service indicator maybe? |
| 12F87810       |   1   | ?                                                                |
| 12F88090       |   1   | ?                                                                |
| 12F89090       |   3   | ?                                                                |
| 12F95A50       |   1   | ?                                                                |
| 12F95F50       |   8   | Trip A counter                                                   |
| 12F96050       |   7   | MPG gauge in cluster                                             |
| 12F96150       |   7   | Not fuel used. Service indicator maybe?                          |
| 12F96250       |   7   | ?                                                                |
| 12F96750       |   6   | ?                                                                |
| 12F96B50       |   8   | ?  Has increasing/alternating values?                            |
| 12F96D50       |   4   | ?                                                                |
| 12F97150       |   3   | Sterring Wheel Angle                                             |
| 12F97350       |   1   | ?                                                                |
| 12F97450       |   2   | ?                                                                |
| 12F97650       |   1   | ?                                                                |
| 12F97C50       |   1   | ?                                                                |
| 1610FF10       |   0   | No payload                                                       |
| 1610FF50       |   0   | No payload                                                       |
| 1610FF54       |   0   | No payload                                                       |
| 1610FF72       |   0   | No payload                                                       |
| 1610FF90       |   0   | No payload                                                       |
| 16F86250       |   8   | Complete VIN number, plus some padding at the end of the string  |
| 16F97D54       |   8   | Sets Gauge Cluster Clock                                         |

(Table was generated with http://www.tablesgenerator.com/markdown_tables)
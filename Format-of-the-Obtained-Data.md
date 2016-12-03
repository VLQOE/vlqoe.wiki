Depreciated. Please read [data structure](https://github.com/VLQOE/vlqoe/blob/master/readme/data_description.txt)

==================================================================================================================

The following files will be created within the '/sdcard/vlcplayer/' folder.
All timestamps are in milliseconds resolution. XXXX is the device ID.

### vlc_source_XXXX:
< timestamp > // < name of the video source >

### vlc_application_XXXX:
< VideoPaneStarted, VideoPaneResumed, VideoPaneBackPressed > ,  < timestamp > <br>

### vlc_battery_XXXX:
< remaining % >, < scale >, < plugged>, < battery status >, < tech >, < temperature >, < voltage >, < health >, <timestamp>
plugged : < wireless, ac, usb > <br>
health : < overvoltage, cold, dead, good, overheat, overvoltage, unknown> <br>

### vlc_content_XXXX
rtsp://<IPAddress>/ < name of the video source > , < timestamp > 

### vlc_context_XXXX
< home, office, street, outdoor-other, indoor-other >, < gender >, < age >, < timestamp > 

### vlc_controls_XXXX
< touch, seek, pause, play > , < timestamp > <br>

### vlc_frames_XXXX
DisplayPicture// < timestamp > 

### vlc_freeze_XXXX
0, < timestamp > 

### vlc_location_XXXX
< latitude >, < longitude > , < timestamp > 

### vlc_nettype_XXXX
< operator name > , < network type >, <data state >, < timestamp > <br>
network type : < 1xRTT, CDMA, EDGE, EHRPD, EVDO_0, EVDO_A, EVDO_B, GPRS, HSDPA, HSPA, HSPAP, HSUPA, IDEN, LTE, UMTS, UNKNOWN > <br>
data state : < DATA_DISCONNECTED, DATA_CONNECTING, DATA_CONNECTED, DATA_SUSPENDED > <br>
### vlc_packets_XXXX
< rxpackets>, < txpackets >, < timestamp > 

### vlc_ratings_XXXX
< UR (1, 2, 3, 4, 5) >, < timestamp > <br>

### vlc_rebuffer_XXXX
< timestamp > // Buffering<br>

### vlc_screen_XXXX
brightness,0.03636738, < timestamp > <br>
orientation,1, < timestamp > <br>
orientation,1, < timestamp > <br>

### vlc_wifiRSSI_XXXX
< wifi rssi >, < timestamp > 

### vlc_harware_XXXX
< deviceModel >, < deviceBrand >, < deviceCpu >, < deviceName >, < deviceHardware >, < deviceProduct >, < deviceSerial >, < deviceRadioVersion >, < deviceProperty >, < timestamp >
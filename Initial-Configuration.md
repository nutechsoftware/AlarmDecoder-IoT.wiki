Before the AD2IoT can be used some basic configuration is required.
- The source of the AlarmDecoder protocol stream must be configured. Two options are available. Hard wired TTL device such as an AD2pHat or a remote attached AD2* device connected to the network using the ser2sock service or similar service.
  - ESP32 GPIO TTL Serial connection to AD2pHat board such as with the AD2IoT Appliance that uses GPIO4 and GPIO36.
    - ```ad2source COM 4:36```
  - ser2sock local network attached AD2* device.
    - ```ad2source SOCKET 192.168.0.120```
- Configure partitions and addresses.
  - ```vpart 0 18 2,3,4,5,6,24,25,26```
  - <img src="images/cli-configure-initial.gif" width="480">

    - For DSC PowerSeries Use the partition # from 1-8.
    - For Ademco Vista use the keypad address # 1-31 assigned. The address must not be used by any other keypads and must be enabled in the panel programming menus.
- Configure alarm panel user codes.

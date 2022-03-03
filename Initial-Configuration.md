Before the AD2IoT can be used some basic configuration is required.
- Set the source of the AlarmDecoder protocol stream must be configured. Two options are available. Hard wired TTL device such as an AD2pHat or a remote attached AD2* device connected to the network using the ser2sock service or similar service.
  - ESP32 GPIO TTL Serial connection to AD2pHat board such as with the AD2IoT Appliance that uses GPIO4 and GPIO36.
    - ```ad2source COM 4:36```
  - ser2sock local network attached AD2* device.
    - ```ad2source SOCKET 192.168.0.120```
- Configure partitions and addresses.
  - ```vpart 0 18 2,3,4,5,6,24,25,26```
  - <img src="images/cli-configure-initial.gif" width="480">

    - The address must be enabled on the panel or the virtual partition will not be valid.
    - For DSC the address syntax is PARTITION+SLOT. `11` is Partition #1 Slot #1.
    - For Ademco mode the device address 1-31 is needed.
- Configure alarm panel user codes.

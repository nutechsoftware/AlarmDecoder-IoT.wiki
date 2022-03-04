#### Before the AD2IoT firmware can be used some initial configuration is required.
- Configure communication with an AlarmDecoder device using one one of the following options.
  - Direct connected TTL device such as an AD2pHat.
    - ESP32 GPIO TTL Serial connection to AD2pHat board such as with the AD2IoT Appliance that uses GPIO4 and GPIO36.
      - ```ad2source COM 4:36```
  - Network connected AD2* device using ser2sock similar service.
    - ser2sock local network attached AD2* device.
      - ```ad2source SOCKET 192.168.0.120```
- Configure at least one virtual partition so the AD2IoT firmware can properly decode and talk to the alarm panel.
  - ```vpart 0 18 2,3,4,5,6,24,25,26```
  - <img src="images/cli-configure-initial.gif" width="480">

    - For DSC PowerSeries use the partition number 1-8.
    - For Ademco Vista use the keypad address 1-31.
      - The address must not be used by any other keypads and must be enabled in the panel programming menus.
- Configure alarm panel user codes.

#### MQTT is an OASIS standard messaging protocol for the Internet of Things (IoT). It is designed as an extremely lightweight publish/subscribe messaging transport that is ideal for connecting remote devices with a small code footprint and minimal network bandwidth. MQTT today is used in a wide variety of industries, such as automotive, manufacturing, telecommunications, oil and gas, etc. See: https://mqtt.org/

- Component configuration:
  - Enable and configure the MQTT component using the [[CLI|Terminal Command Line]]
  <img src="images/cli-configure-mqtt.gif" width="480">

  - Example topic tree of a connected AD2IoT device.
  <img src="images/mqtt-explorer-typical.png" width="640">

- Implementation notes:
  - Each client connects under the root topic of ```ad2iot``` with a sub topic level of the devices UUID.
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX```
  - Last Will and Testament (LWT) is used to indicate ```online```/```offline``` ```state``` of client using ```status``` topic below the device root topic.
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/status = online```
  - Device specific info is in the ```info``` topic below the device root topic.
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/info = {"firmware_version":"AD2IOT-1094","cpu_model":1,"cpu_revision":1,"cpu_cores":2,"cpu_features":["WiFi","BLE","BT"],"cpu_flash_size":4194304,"cpu_flash_type":"external","ad2_version_string":"08000002,V2.2a.8.9b-306,TX;RX;SM;VZ;RF;ZX;RE;AU;3X;CG;DD;MF;L2;KE;M2;CB;DS;ER;CR","ad2_config_string":"MODE=A&CONFIGBITS=ff05&ADDRESS=18&LRR=Y&COM=N&EXP=YYNNN&REL=YNNN&MASK=ffffffff&DEDUPLICATE=N"}```
  - Topic prefix when configrued with ```tprefix``` will prefix all publish topics with a specified path.
    - Example: Place ```ad2iot``` topic under the ```homeassistant``` topic.
      - ```tprefix homeassistant```
  - Auto Discovery topic ```dprefix``` will publish the alarm panel device config for each partition, zone, and sensor configured. See https://www.home-assistant.io/docs/mqtt/discovery/
    - Example: Place discovery topic under Home Assistant.
      - ```dprefix homeassistant```
  - Partition state tracking with minimal traffic only when state changes. Each configured partition will be under the ```partitions``` topic below the device root topic.
    - Example: ```ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/partitions/1 =
{"ready":false,"armed_away":false,"armed_stay":false,"backlight_on":false,"programming_mode":false,"zone_bypassed":false,"ac_power":true,"chime_on":false,"alarm_event_occurred":false,"alarm_sounding":false,"battery_low":true,"entry_delay_off":false,"fire_alarm":false,"system_issue":false,"perimeter_only":false,"exit_now":false,"system_specific":3,"beeps":0,"panel_type":"A","last_alpha_messages":"SYSTEM LO BAT                   ","last_numeric_messages":"008","event":"LOW BATTERY"}```
  - Custom virtual switches with user defined topics are under the ```switches``` below the device root topic.
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/switches/RF0123456 = {"state":"ON"}```
  - Zone states by Zone ID(NNN) are under the ```zones``` below the device root topic.
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/zones/003 = {"state":"CLOSE","partition":2,"name":"THIS IS ZONE 3"}```
  - Remote ```commands``` subscription. If enabled the device will subscribe to ```commands``` below the device root topic. Warning! Only enable if on a secure broker as codes will be visible to subscribers.
    - Publish JSON template ```{ "vpart": {number}, "action": "{string}", "code": "{string}", "arg": "{string}"}```
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/commands = {"vpart": 0, "action": "DISARM", "code": "1234"}```
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/commands = {"vpart": 0, "action": "BYPASS", "code": "1234", "arg": "03"}```
    - Example: ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/commands = {"vpart": 0, "action": "FIRE_ALARM"}```
  - Contact ID reporting if found will be published to ```[{tprefix}/]ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/cid```
    - Example: ```{ "event_message": "!LRR:002,1,CID_3441,ff"}```

  - Home Assistant intigration.
    - Configure ```dprefix``` to ```homeassistant``` or the location you have configured HA to look for MQTT discovery topics.
    - Optional configure ```tprefix``` to ```homeassistant``` to force the ```ad2iot``` topic to be under the default HA mqtt topic.
    - MQTT Auto Discovery setup See https://www.home-assistant.io/docs/mqtt/discovery/
####  Configuration for MQTT message notifications
- Publishes the virtual partition state using the following topic pattern.
  - ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/partitions/Y
  - X: The unique id using the ESP32 WiFi mac address.
  - Y: The virtual partition ID 1-9 or a Virtual switch sub topic.
- [enable] Enable / Disable MQTT client
  -  {arg1}: [Y]es [N]o
    - [N] Default state
  - Example: ```mqtt enable Y```
- Sets the URL to the MQTT broker.
  - ```mqtt url {url}```
    - {url}: MQTT broker URL.
  - Example: ```mqtt url mqtt://user@pass:mqtt.example.com```
- Topic prefix. Prefix to be used on publish topics.
  - ```mqtt tprefix {prefix}```
  -  {prefix}: Topic prefix.
  - Example: ```mqtt tprefix somepath```
- Enable/Disable command subscription. Do not enable on public MQTT servers!
  - ```mqtt commands [Y/N]```
  -  {arg1}: [Y]es [N]o
  - Example: ```mqtt commands Y```
- MQTT auto discovery prefix for topic to publish config documents.
  - ```mqtt dprefix {prefix}```
  -  {prefix}: MQTT auto discovery topic root.
  - Example: ```mqtt dprefix homeassistant```
- Define a smart virtual switch that will track and alert alarm panel state changes using user configurable filter and formatting rules.
  - ```mqtt switch {slot} {setting} {arg1} [arg2]```
    - {slot}
      - 1-99 : Supports multiple virtual smart alert switches.
        - full topic will be ```ad2iot/41443245-4d42-4544-4410-XXXXXXXXXXXX/switches/{slot}
    - {setting}
      - [-] Delete switch
      - [N] Notification device name
        -  Example: ```TEST``` - {"name": "TEST"}
      - [D] Default state
        - {arg1}: [0]CLOSE(OFF) [1]OPEN(ON)
      - [R] AUTO Reset.
        - {arg1}:  time in ms 0 to disable
      - [T] Message type filter.
        - {arg1}: Message type list separated by ',' or empty to disables filter.
          - Message Types: [ALPHA,LRR,REL,EXP,RFX,AUI,KPM,KPE,CRC,VER,ERR,EVENT]
            - For EVENT type the message will be generated by the API and not the AD2
      - [P] Pre filter REGEX or empty to disable.
      - [O] Open(ON) state regex search string list management.
        - {arg1}: Index # 1-8
        - {arg2}: Regex string for this slot or empty string  to clear
      - [C] Close(OFF) state regex search string list management.
        - {arg1}: Index # 1-8
        - {arg2}: Regex string for this slot or empty string to clear
      - [F] Trouble state regex search string list management.
        - {arg1}: Index # 1-8
        - {arg2}: Regex string for this slot or empty  string to clear
      - [o] Open output format string.
      - [c] Close output format string.
      - [f] Trouble output format string.

- Examples
  - Publish events to <device root>/switches/RF0180036 when the 5800 RF sensor with serial number 0123456 changes state.
  ```console
  MQTT SmartSwitch #1 report
  # Set MQTT topic [N] to 'RF0123456'.
  mqtt switch 1 N RF1234567
  # Set default virtual switch state [D] to 'CLOSED'(0)
  mqtt switch 1 D 0
  # Set auto reset time in ms [R] to 'DISABLED'
  mqtt switch 1 R 0
  # Set message type list [T]
  mqtt switch 1 T RFX
  # Set pre filter REGEX [P]
  mqtt switch 1 P !RFX:0123456,.*
  # Set 'OPEN' state REGEX Filter [O] #01.
  mqtt switch 1 O 1 !RFX:0123456,1.......
  # Set 'CLOSED' state REGEX Filter [C] #01.
  mqtt switch 1 C 1 !RFX:0123456,0.......
  # Set 'TROUBLE' state REGEX Filter [F] #01.
  mqtt switch 1 F 1 !RFX:0123456,......1.
  # Set output format string for 'OPEN' state [o].
  mqtt switch 1 o ON
  # Set output format string for 'CLOSED' state [c].
  mqtt switch 1 c OFF
  # Set output format string for 'TROUBLE' stat
  mqtt switch 1 f ON
  ```

## Data flow
    - CAN Handler
        - Connect CAN device: receive data (QCanBus & QCanBusDevice)
        - Processing: processFrames → extract relevant RPM data
        - Filtering: kalmanFilter → filter data
        - Signal: *frameReceived* →emits a signal when new CAN frame is processed
        - Signal handle function: *onFrameReceived(frameId, speed)* → update GUI (QML slot)
## Startup on system boot with crontab
    - Script to initialize CAN and start GUI
        - Script (connect CAN, start InstrumentCluster)
        - Make exec:`chmod +x /home/user/scripts/my_script.sh`
    - Add script to system startup with crontab
        - Run `crontab -e`
        - Add `@reboot /path/to/my_script.sh`

## Testing with virtual CAN
    
    ```bash
    sudo apt-get install can-utils
    sudo ip link add dev vcan0 type vcan  
    sudo ip link set up vcan0  
    ip link show vcan0  
    candump vcan0  
    cangen vcan0 -I 0x200 -g 100 -n 1000 
    ```
    
## Gauge created with QML.
    - Key properties
        - gaugeValue (updated by CanHandler)
        - maximumValue
    - Connections
        - used to handle new CAN bus signals
    - Graphical elements
        - Rectangle, Image, Canvas, Text, Glow
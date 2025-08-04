# Drone Startup Instructions

## Prerequisites
- Nvidia Jetson Xavier with Ubuntu/ROS installed
- MAVROS package installed
- Drone connected via serial port `/dev/ttyTHS0`

## Starting the Drone

### Basic Startup
To start the drone with MAVROS communication:

```bash
roslaunch mavros apm.launch fcu_url:=/dev/ttyTHS0:921600
```

### With Ground Control Station (GCS)
If you need GCS connectivity, first check your current IP address:

```bash
ip addr show
```

Then use your actual WiFi IP address in the GCS URL:

```bash
roslaunch mavros apm.launch fcu_url:=/dev/ttyTHS0:921600 gcs_url:=udp-b://YOUR_IP_ADDRESS@
```

Example with IP `10.186.13.8`:
```bash
roslaunch mavros apm.launch fcu_url:=/dev/ttyTHS0:921600 gcs_url:=udp-b://10.186.13.8@
```

## Connection Details
- **Serial Port**: `/dev/ttyTHS0` (Jetson Xavier UART)
- **Baud Rate**: `921600`
- **Protocol**: MAVLink v2.0
- **GCS Port**: `14550` (default)

## Troubleshooting

### Cannot Assign Requested Address Error
If you get a `Cannot assign requested address` error:
1. Check available IP addresses with `ip addr show`
2. Use the correct IP address in the GCS URL
3. Or omit the GCS URL parameter entirely for basic operation

### No GPS Fix Warning
The warning `GP: No GPS fix` is normal during initial startup and will resolve once GPS satellites are acquired.

### Serial Port Permission Issues
If you get permission denied errors:
```bash
sudo chmod 666 /dev/ttyTHS0
```

## QGroundControl Setup

### Installation
QGroundControl v4.4.2 is pre-installed in this directory as `QGroundControl.AppImage`.

### Running QGroundControl
To start QGroundControl:
```bash
./QGroundControl.AppImage
```

### Creating Desktop Shortcut (Optional)
To create a desktop shortcut for easy access:
```bash
echo "[Desktop Entry]
Version=1.0
Name=QGroundControl
Comment=Ground Control Station
Exec=/home/dcs_user/drone_bringup/QGroundControl.AppImage
Icon=qgroundcontrol
Terminal=false
Type=Application
Categories=Science;" > ~/Desktop/QGroundControl.desktop
chmod +x ~/Desktop/QGroundControl.desktop
```

### Connection Setup
1. Start MAVROS first using the commands above
2. Launch QGroundControl
3. QGroundControl will automatically detect and connect to the drone via MAVROS
4. Default connection: TCP localhost:5760 or UDP port 14550

### Network Configuration
The system is configured with static IP: **10.186.13.8** on the RICE network for consistent connectivity.

## Normal Startup Messages
You should see:
- Plugin loading messages
- Serial connection established at 921600 bps
- Various sensor initialization messages
- Some warnings are normal during initial connection
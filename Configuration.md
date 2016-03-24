AirPointr Raspberry offers several configuration options. While some parameters may be changed during runtime using the web frontend others are only accessible through the configuration file.
Below we provide you with an annotated config file with default settings that could be placed in **/etc/airpointr.conf**.

### Config file locations and precedence

The main configuration file is located in **/etc/airpointr.conf**
This file is used as a global settings file that is never modified in normal operation.
Only exception is while setting the license key where the relevant section is added to this file (you must be root to do so).

The runtime modified config file is located in **/var/lib/airpointr.conf**.

The config file in /etc always takes precedence over the file in /var/lib.
Furthermore most of the settings made in /etc/airpointr.conf will get cached in /var/lib/. This means that anything that was changed from default in /etc will persist in /var/lib (and must be removed from both files to restore to defaults).

While most of the settings in the configuration files should be quite self explanatory some may need a bit of a description:

#### Robust Mode
The "robust mode" offers improved tracking and better slow-motion performance a the cost of slightly higher CPU usage. It may also eliminate some issues with false detection of motion.
It can be enabled by adding robust_mode=true to the [airpointr] section of the configuration.

#### Sensitive Swipes
By adding sensitive_swipes=true to the [airpointr] section of the config file you can significantly increase the detection sensitivity for swipes.

#### Smart Circle
The smart circle gesture adds the possibility to distinctly select one of four segments by the way the hand quits the circular movement. See ["Smart Circle"](Gestures#smart) for more details.

### Example config file
```ini
# Basic camera parameters
[camera]
# note: if you set zoom/flip/mirror here it will take precedene over settings you made in the web frontend at next startup
zoom=1
# mirror
mirror=false
# upside down
flip=false
# preview timeout in seconds, -1 means endless preview in the webbrowser, 0 means o preview
# time is counted from system boot (aka uptime)
preview_timeout=3600

# turn smart-circle on or off (overrides config made on the website)
smart_circle=true

# robust mode
robust_mode=false

# more sensitive wipe detection
sensitive_swipes=true


# Embedded web server
[httpserver]
# listen port
port=8080
# bind addr (0.0.0.0 = all interfaces)
host=0.0.0.0
# auth cookie expiration time, 0= browser session 
expirationTime=0
# if you set a password using the web frontend it will be stored here as a hash
password=

# gesture server(s)
[gestureserver]
# UDP server
udp_enable=true
udp_port=8980
udp_bind="0.0.0.0"
# send UDP discovery packets
udp_discovery=true
# if true all pointer events will be sent broadcast
udp_broadcast=false
# websocket interface
websocket_enable=true
websocket_port=8081
websocket_bind="0.0.0.0"
# you can give the server a name (airpointr by default)
websocket_name=airpointr

[license]
# here airpointr will store your license key
```
# Architecture
![](https://github.com/joergsesterhenn/chickenpi/blob/docs/chickenpi.png)

# Technology
## Software
### chickenpi-app
* angular
* angularfire2
* socket-io
* d3 
* webcam-directive

### chickenpi-server
* [firebase](https://console.firebase.google.com/project/chickenpi-server/overview) hosting and datastore

### cickenpi-client (on raspberry pi)
* agenda 
* fivdi/onoff
* socket.io
* firebase-sdk

## Hardware
* raspberry pi 2 + edimax USB Wifi dongle
* temperature and humidity sensor DHT22
* motor controller board L98N + servo motor (for coop door)
* 4 relay module (for lights, ...)
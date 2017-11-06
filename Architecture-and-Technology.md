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
* [agenda](https://github.com/agenda/agenda) 
* [onoff](https://github.com/fivdi/onoff) 
* [socket.io](https://github.com/socketio/socket.io)
* [firebase-sdk](https://firebase.google.com/support/release-notes/js)

## Hardware
* raspberry pi 2 + edimax USB Wifi dongle
* temperature and humidity sensor DHT22
* motor controller board L98N + servo motor (for coop door)
* 4 relay module (for lights, ...)

_Ideas for later_
* [RFID](http://www.sunspot.co.uk/Projects/RFID/Chickens_RFID.html)
# Network

## Ethernet
* DHCP or static (radio choice)
* internet connection sharing (checkbox)

## Wi-Fi dongle (grey if no devices are detected)
wi-fi modes: AP, client (radio choice)

### AP (wpa)
* ssid:pass
* IP address/mask
* DHCP range (if DHCP enabled)

### Client
* ssid:pass
* DHCP or static (radio choice)
* internet connection sharing (checkbox)

> note: only one ICS can be active, checking here should auto-uncheck ICS on the ethernet interface, and vice-versa
 
## 3G data (grey if no devices are detected)
* select device (identified by imei)
* apn name
* number (default #99#)
* username:password

### incoming SMS
* send to app
* send to email:
* ussd? sending sms?

# Interconnection

## GSM voice line (grey if no devices are detected)
* select device (identified by imei)
* name

### SIM (imsi)
*  number (try to find default with ussd)
*  calls: outgoing, incoming, both
*  send sms: any operator, same operator, do not send

## Nexmo/Twillio etc.
# Network

## Ethernet
* DHCP or static (radio choice)

[`/etc/systemd/network/eth0.network`](https://wiki.archlinux.org/index.php/systemd-networkd#Configuration_examples)`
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
* select device (identified by IMEI)
* enable voice (checkbox)
* APN name
* number (default #99#)
* username:password

### incoming SMS
* send to app
* send to email:
* USSD? sending SMS?

# Interconnection

## GSM voice line (grey if no devices are detected)
* select device (identified by IMEI)
* name

### SIM (identified by IMSI)
*  number (try to find default with ussd)
*  calls: outgoing, incoming, both
*  send SMS: any operator, same operator, do not send

> note: SIM configuration should be tied to IMSI, not IMEI.

## Nexmo/Twillio etc.
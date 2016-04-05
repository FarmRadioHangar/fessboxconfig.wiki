Full reference: http://download-c.huawei.com/download/downloadCenter?downloadId=14254

To talk to the modem from terminal, you can use `socat - /dev/ttyUSB0,crnl` where `/dev/ttyUSB0` is the serial port of the modem.

## Relevant commands

* id strings
```
AT+GSN - read IMEI
AT+CIMI - read IMSI
```
* voice feature
```
AT^CVOICE=0 - Enable Voice
AT^CVOICE=1 - Disable Voice
AT^CVOICE=? - Check status
```
On a 3G modem used for data, it may be usefull to disable the voice.

* device mode http://www.3g-modem-wiki.com/page/Huawei+AT-commands
```
AT^U2DIAG=0 – switch the device in modem mode only
AT^U2DIAG=1 – device in modem mode + CD-ROM
AT^U2DIAG=255 – modem mode + CD-ROM + Card Reader
AT^U2DIAG=256 – modem mode + Card Reader
```
* PIN related
```
AT+CPIN? - check PIN settings
AT+CPIN=<PIN-CODE> - enter PIN-code
AT+CLCK="SC",0,"<PIN-CODE>" - disable PIN verification
AT+CLCK="SC",1,"<PIN-CODE>" - add PIN verification
AT+CLCK="SC",2 - check PIN status (return value "1" if PIN is required by the SIM, "0" if it's not)
AT+CPWD="SC","<OLD-PIN>","<NEW_PIN>" - change PIN
```
* misc
``` 
AT+GMI - get manufacturer
AT+GMM - get model
AT+GMR - get revision
AT+CSQ - get signal quality (AT+CSQ=?)
AT+COPS? - get operator info
AT+CFUN=1,1 - reboot modem
```
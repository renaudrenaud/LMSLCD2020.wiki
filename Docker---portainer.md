There is a lot of advantages to use Docker instead of plain code.

This is true even for the Raspberry Pi Zero 2. Best guess is to go with the 64 bits version of the system (yes, I know, it's 512Ko RAM card, but it works better than the 32 bits version).

Check [pi_hosted project](https://github.com/pi-hosted/pi-hosted) and have a look on the videos from nova spirit to know more.

## Some information for those who do not need to read

* docker project is renaudrenaud/lcdtainer
* map device : 
```
/dev/i2c-1:/dev/i2c-1
```
* ENV: define time zone with TZ=Asia/Shanghai
* Command: 'python3' 'testLCD.py' '-i' '1' '-d' 'bitrate' '-s' '192.168.1.120:9000'

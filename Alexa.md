### Alexa
#### Alexa, about voice control
1. If you use Alexa, please refer to https://github.com/homebridge/homebridge and https://github.com/NorthernMan54/homebridge-alexa and the necessary plugins such as "homebridge-cmd" to install it.
2. Add the following to the end of /etc/rc.local, in order to run homebridge in the background with user pi privileges.
```
sudo -u pi homebridge -I >/dev/null
exit 0
```
3. Make a symbolic link as shown below
```
/home/pi/.homebridge -> /www/remote-hand/tmp/.homebridge
```
4. Create the following configuration file /www/remote-hand/tmp/.homebridge/config.json
```
{
    "bridge": {
        "name": "Homebridge",
        "username": "XX:XX:XX:XX:XX:XX",
        "port": 51826,
        "pin": "XXX-XX-XXX"
    },
    "platforms": [
        {
            "platform": "Alexa",
            "name": "Alexa",
            "username": "XXX",
            "password": "XXX"
        }
    ],
    "accessories": [
        {
            "accessory": "CMD",
            "name": "dining electricity",
            "on_cmd": "sudo /usr/local/bin/pepoalexado iot001.local remote hand 3 1",
            "off_cmd": "sudo /usr/local/bin/pepoalexado iot001.local remote hand 3 0"
        },
etc.
```
4. The following setting reference information.<br>
https://osdn.net/projects/pepolinux/wiki/chobit_prog+pepoalexado
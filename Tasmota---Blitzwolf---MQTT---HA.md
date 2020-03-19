### Scenario

Use "BlitzWolf BW-SHP2" without Tuya/SmartLife servers, through Tasmota firmware.

### Environment

- Home Assistant 0.103.6 (python installation / no hassio) on Raspberry Pi 4
- Mosquitto MQTT 1.5.7 on Raspberry Pi 4
- BlitzWolf BW-SHP2 + Tasmota


## Mosquitto

MQTT Broker, to comunicate with Tasmota and Home Assistant

[More info](https://github.com/eclipse/mosquitto)

Installation

    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto.service

Config users/passwords

    pico /etc/mosquitto/users.passwd

Enter one row for each user:password

    blitzwolf:ffYf5hOv

Note: For security reasons, use a different "user:password" for each device in your MQTT network. This way, if a device is compromised, the attacker can only change the MQTT messages of that device. I recomemend you use the same username as MQTT topic (see later) to allow easy security setup with ACLs.


Encrypt file

    mosquitto_passwd -U /etc/mosquitto/users.passwd

Note: If you have previously encrypted users.passwd, re-create it with plain text and encrypt it. Do not encrypt it twice!

If you want to add a new user to encrypted file use the commnad

    mosquitto_passwd -b /etc/mosquitto/users.passwd newuser password


Modify configuration to use users and passwords

    sudo pico /etc/mosquitto/conf.d/user.conf

add to user.conf file

    allow_anonymous false
    password_file /etc/mosquitto/users.passwd

restart services after any configuration change

    sudo systemctl restart mosquitto.service


Access to logs

    sudo tail -f /var/log/mosquitto/mosquitto.log
    
TODO:
- Add ACLs
- Add TSL Certificates
- Control logs:
  * change `log_type all` to `log_type error` and `log_type warning` (mosquitto.conf)
  * send logs to syslog server (Rsyslog?)
- Control persistence


## Tasmota

To bypass TUYA Servers, we need a custom firmware in our devices. There are different methods to overwrite firmware in ESP8266 based devices, some of them require a physical connection (soldering wires), but tuya-convert can use a security bug in some tuya versions to allow a wireless upgrading.

I tried to use this process in my Raspberry Pi 4 without success, may be the installed software (DeConz, HA, ...) could interfere with the process.

You need:
- Raspberry Pi 3
- [Raspian Buster Lite](https://www.raspberrypi.org/downloads/raspbian/)
- [tuya-convert](https://github.com/ct-Open-Source/tuya-convert)
- Android Phone to connect to tuya-convert (any other device must work)
- Tuya based device

Connect to Raspberry Pi by LAN, because Wifi will be used to enable a hotspot in the process.
Use a clean raspbian SD image.

### Install tuya convert

     git clone https://github.com/ct-Open-Source/tuya-convert
     cd tuya-convert
     ./install_prereq.sh

Start process

     ./start_flash.sh
     
Follow on-screen instructions.

The process may ask you to stop a process if it is using the required ports.

The installation process will make a firmware backup



### Tuya configuration

After upgrade, from a PC or mobile connect to wifi's device, and access to ip from browser (http://192.168.4.1)

#### Set Wifi configuration

Information to access your wifi. CHECK CONNECTION DATA SEVERAL TIMES !!!

 
#### Set Moudule/Template

from Configuration > Configure Template

Select "Generic" and Based on "BlitzWolf SHP (45)"

![BlitzWolf SHP Template](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/blitzwolf%20template.png)

After set template, go to Configuration > Configure  Other:

- Set Web Admin Password
- Check MQTT Enable
- Give Friedly name: Blitzwolf

and save.

![BlitzWolf SHP Other](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/blitzwolf-other.png)

Now check device control, and energy reads:

![BlitzWolf SHP Web Control](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/blitzwolf-control.png)

#### Set MQTT configuration

from Configuration > Configure MQTT

Connect device with MQTT Broker

Use user/pass created in MQTT configuration

- Host: IP or HOSTNAME of your MQTT broker
- Port: 1883 (by default)
- User: blitzwolf
- Password: ffYf5hOv
- Topic: blitzwolf
- Full Topic: homeassistant/switch/%topic%/%prefix%

![BlitzWolf SHP MQTT](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/blitzwolf-mqtt.png)

If user and topic are the same, it's easy to set security with ACL.

We modify full topic to allow Home Assistant to discover devices in MQTT. Home Assistant needs an specific order into topics like HA_PREFIX/DOMAIN/ENTITY/%prefix%. 
Topic will be the name of device in Home Assistant, but as this device is a power strip and allow individual control of each switch (+usb) you will find 5 elements to control in Home Assistant.
If HA_PREFIX is different from 'homeassistant' you must specify it in discovery_prefix parameter in configuration.yaml

Check logs in Mosquitto or use a MQTT client:
- In web admin go to Console
- Mosquitto MQTT Client
- [MQTT Explorer](http://mqtt-explorer.com/) (for windows)

You must see MQTT Messages:
- homeassistant/switch/blitzwolf/tele
- homeassistant/switch/blitzwolf/stat

If device control is ok, and MQTT messages are ok, we can configure MQTT in Home Assistant.
But if we want that HA discovers MQTT devices we need an extra step:

In Tasmota device web admin go to Console and execute
`SetOption19 1`

[Tasmota SetOption19](https://tasmota.github.io/docs/#/Commands?id=setoption19)
There are more options to control Tasmota.

If switch is on and it's shown as off in HA after a restart, try with these changes:

In Tasmota device web admin go to Console and execute
`SwitchRetain Off` and `PowerRetain On`

## Home Assistant Configuration

[Integrating Tasmota in Home Assistant](https://tasmota.github.io/docs/#/integrations/Home-Assistant)

Add MQTT to HA in configuration.yaml

    mqtt:
      discovery: true
      discovery_prefix: homeassistant
      broker: IP_OF_YOUR_BROKER
      port: 1883
      client_id: hass
      keepalive: 60
      username: hass
      password: kjG3a123

discovery_prefix must be the same as defined in Full Topic (MQTT configuration in Tasmota) 

You can add devices manually or allow HA to discover them

### Manually

In configuration.yaml:

Modify `discovery: false`

add devices:

	switch:

	  - platform: mqtt
	    name: "Blitzwolf"
	    state_topic: "homeassistant/switch/blitzwolf/stat/POWER"
	    command_topic: "homeassistant/switch/blitzwolf/cmnd/POWER"
	    availability_topic: "homeassistant/switch/blitzwolf/tele/LWT"
	    qos: 1
	    payload_on: "ON"
	    payload_off: "OFF"
	    payload_available: "Online"
	    payload_not_available: "Offline"
	
	sensor:

	  - platform: mqtt
   	    name: "Blitzwolf Energy Today"
   	    state_topic: "homeassistant/switch/blitzwolf/tele/SENSOR"
   	    value_template: '{{ value_json["ENERGY"]["Today"] }}'
   	    unit_of_measurement: "kWh"

 	  - platform: mqtt
   	    name: "Blitzwolf Energy Yesterday"
   	    state_topic: "homeassistant/switch/blitzwolf/tele/SENSOR"
   	    value_template: '{{ value_json["ENERGY"]["Yesterday"] }}'
	    unit_of_measurement: "kWh"

  	  - platform: mqtt
   	    name: "Blitzwolf Energy Total"
   	    state_topic: "homeassistant/switch/blitzwolf/tele/SENSOR"
   	    value_template: '{{ value_json["ENERGY"]["Total"] }}'
   	    unit_of_measurement: "kWh"

  	  - platform: mqtt
   	    name: "Blitzwolf Power"
   	    state_topic: "homeassistant/switch/blitzwolf/tele/SENSOR"
   	    value_template: '{{ value_json["ENERGY"]["Power"] }}'
   	    unit_of_measurement: "W"

  	  - platform: mqtt
   	    name: "Blitzwolf Voltage"
   	    state_topic: "homeassistant/switch/blitzwolf/tele/SENSOR"
   	    value_template: '{{ value_json["ENERGY"]["Voltage"] }}'
   	    unit_of_measurement: "V"

  	  - platform: mqtt
   	    name: "Blitzwolf Power Factor"
   	    state_topic: "homeassistant/switch/blitzwolf/tele/SENSOR"
   	    value_template: '{{ value_json["ENERGY"]["Factor"] }}'



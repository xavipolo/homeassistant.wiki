### Scenario

I want to use "Zeoota Power Strip ZLD-44EU-W" and other Tuya based gadgets without using Tuya Servers

I'm using Home Assistant as a Home Automation Server

### Environment

- Home Assistant 0.103.6 (python installation / no hassio) on Raspberry Pi 4
- Mosquitto MQTT 1.5.7 on Raspberry Pi 4
- Tasmota 8.1.0.2 installed in Zeoota Power Strip ZLD-44EU-W, with tuya-convert


## Mosquitto

We need an MQTT Broker to communicate TASMOTA devices with Home Assistant.
I'm using a Raspberry Pi 4 (with Raspian Buster) as a server for Home Assistant and [Mosquitto](https://mosquitto.org/).

[More info](https://github.com/eclipse/mosquitto)

Installation

    sudo apt install -y mosquitto mosquitto-clients
    sudo systemctl enable mosquitto.service

Config users/passwords

    pico /etc/mosquitto/users.passwd

Enter one row for each user:password

    zeoota:ffYf5hOv
    hass:kjG3a123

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
     
Follow on-screen instructions

The installation process will make a firmware backup

### Tuya configuration

Access with a web browser to device's IP (check on your wifi router)

#### Set Wifi configuration

Information to access your wifi.

 
#### Set Moudule/Template

from Configuration > Configure Module

Select "ZEOOTA-ZLD-44E" Module Type.
Template was submitted to tasmota as [ZEOOTA-ZLD-44E](https://templates.blakadder.com/zeeota_ZLD-33EU-W.html) (14/Feb/2020).

If it's not present, go to Configuration > Configure Template and use these values:

![Zeoota Power Strip ZLD-44EU-W Template](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/zeoota-template.png)

After set template, go to from Configuration > Configure Module, select template and save.

Now check device control (and leds):
- 1 to 4 control switches
- 5 control usb ports.

![Zeoota Web Control](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/zeoota.web-control.png)

#### Enable MQTT & Web Admin Password

from Configuration > Configure Other

- Set Web Admin Password
- Check MQTT Enable
- Give Friedly names: Zeoota1 to Zeoota5

#### Set MQTT configuration

from Configuration > Configure MQTT

Connect device with MQTT Broker

Use user/pass created in MQTT configuration

- Host: IP or HOSTNAME of your MQTT broker
- Port: 1883 (by default)
- User: zeoota
- Password: ffYf5hOv
- Topic: zeoota
- Full Topic: homeassistant/switch/%topic%/%prefix%

If user and topic are the same, it's easy to set security with ACL.

We modify full topic to allow Home Assistant to discover devices in MQTT. Home Assistant needs an specific order into topics like HA_PREFIX/DOMAIN/ENTITY/%prefix%. 
Topic will be the name of device in Home Assistant, but as this device is a power strip and allow individual control of each switch (+usb) you will find 5 elements to control in Home Assistant.
If HA_PREFIX is different from 'homeassistant' you must specify it in discovery_prefix parameter in configuration.yaml

Check logs in Mosquitto or use a MQTT client:
- In web admin go to Console
- Mosquitto MQTT Client
- [MQTT Explorer](http://mqtt-explorer.com/) (for windows)

You must see MQTT Messages:
- homeassistant/switch/zeoota/tele
- homeassistant/switch/zeoota/stat

![Zeoota MQTT Messages](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/zeoota.MQTT-Messages.png)

You can test mqtt sending messages ON and OFF to switches.

![Zeoota MQTT Test Sample](https://github.com/xavipolo/homeassistant/blob/master/mqtt-integration/zeoota-mqtt-test.png)

If device control is ok, and MQTT messages are ok, we can configure MQTT in Home Assistant.
But if we want that HA discovers MQTT devices we need an extra step:

In Tasmota device web admin go to Console and execute
`SetOption19 1`

[Tasmota SetOption19](https://tasmota.github.io/docs/#/Commands?id=setoption19)
There are more options to control Tasmota.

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
	    name: "Zeoota 1"
	    state_topic: "homeassistant/switch/zeoota/stat/POWER1"
	    command_topic: "homeassistant/switch/zeoota/cmnd/POWER1"
	    availability_topic: "homeassistant/switch/zeoota/tele/LWT"
	    qos: 1
	    payload_on: "ON"
	    payload_off: "OFF"
	    payload_available: "Online"
	    payload_not_available: "Offline"
	
	  - platform: mqtt
	    name: "Zeoota 2"
	    state_topic: "homeassistant/switch/zeoota/stat/POWER2"
	    command_topic: "homeassistant/switch/zeoota/cmnd/POWER2"
	    availability_topic: "homeassistant/switch/zeoota/tele/LWT"
	    qos: 1
	    payload_on: "ON"
	    payload_off: "OFF"
	    payload_available: "Online"
	    payload_not_available: "Offline"

	  - platform: mqtt
	    name: "Zeoota 3"
	    state_topic: "homeassistant/switch/zeoota/stat/POWER3"
	    command_topic: "homeassistant/switch/zeoota/cmnd/POWER3"
	    availability_topic: "homeassistant/switch/zeoota/tele/LWT"
	    qos: 1
	    payload_on: "ON"
	    payload_off: "OFF"
	    payload_available: "Online"
	    payload_not_available: "Offline"

	  - platform: mqtt
	    name: "Zeoota 4"
	    state_topic: "homeassistant/switch/zeoota/stat/POWER4"
	    command_topic: "homeassistant/switch/zeoota/cmnd/POWER4"
	    availability_topic: "homeassistant/switch/zeoota/tele/LWT"
	    qos: 1
	    payload_on: "ON"
	    payload_off: "OFF"
	    payload_available: "Online"
	    payload_not_available: "Offline"

	  - platform: mqtt
	    name: "Zeoota USB"
	    state_topic: "homeassistant/switch/zeoota/stat/POWER5"
	    command_topic: "homeassistant/switch/zeoota/cmnd/POWER5"
	    availability_topic: "homeassistant/switch/zeoota/tele/LWT"
	    qos: 1
	    payload_on: "ON"
	    payload_off: "OFF"
	    payload_available: "Online"
	    payload_not_available: "Offline"


TODO:
- After Home Assistant reboots, switches are shown "off" even though they are actually "on"

[Next steps](https://github.com/xavipolo/homeassistant/wiki/Tasmota-(Tuya-device)-&-Home-Assistant-(part-2))
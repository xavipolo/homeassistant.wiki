Once the basic configuration works, we can improve some things like security.

# MQTT Security

## ACLs

ACLs (Access Control List) allow us to control what each user can do.

In MQTT we can control what user can do with MQTT topics

Remember that we use `homeassistant/switch/%topic%/%prefix%` configuring tasmota, so we need to work with this pattern to control them.

[Mosquitto .conf page](https://mosquitto.org/man/mosquitto-conf-5.html)

Create an ACL file `/etc/mosquitto/conf.d/users.acl` with:

    user root
    topic #

    user hass
    topic #

    pattern read homeassistant/+/%u/cmnd
    pattern write homeassistant/+/%u/stat
    pattern write homeassistant/+/%u/tele

This configuration allow full access to root user and hass user, and set a pattern that allow each USER to control own TOPICS. 

After that, add acl file to mosquitto configuration file.

`sudo pico /etc/mosquitto/conf.d/user.conf`

adding to file the line

`acl_file /etc/mosquitte/conf.d/users.acl`


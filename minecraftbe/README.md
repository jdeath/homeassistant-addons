# Home assistant add-on: Minecraft Dedicated Server Bedrock Edition
A quick way to run a Minecraft Dedicated Server Bedrock Edition on Home Assistant.
 
_Thanks to everyone having starred my repo! To star it click on the image below, then it will be on top right. Thanks!_

[![Stargazers repo roster for @jdeath/homeassistant-addons](https://reporoster.com/stars/jdeath/homeassistant-addons)](https://github.com/jdeath/homeassistant-addons/stargazers)

## About

This addon uses the [itzg/docker-minecraft-bedrock-server](https://github.com/itzg/docker-minecraft-bedrock-server/) docker image.

When restarting the addon, it will automatically fetch the latest version of minecraft.

Your world,,settings, and the server executable are stored in /share/minecraftbe

You may want to create a service to restart the addon in the middle of the night so it updates the minecraft version (see below)

If you want to monitor your bedrock server in homeassistant, install this integration as the built-in one only monitors java: https://github.com/jdeath/Bedrock-Homeassistant

## Installation

The installation of this add-on is pretty straightforward and not different in
comparison to installing any other Hass.io add-on.

1. [Add my Hass.io add-ons repository][repository] to your Hass.io instance.
1. Install this add-on.
2. Change the API port if desired (defaults to standard minecraft port)
3. Click the `Save` button to store your configuration.
4. Make the directory /share/minecraftbe
5. Start the add-on.
6. Check the logs of the add-on to see if everything went well.
7. Edit any server/permissions/whitelist properties you want in /share/minecraftbe/ and restart addon . Note you cannot change the port in server.properties as it will get overridden for some reason. However, you can change the port in the addon configuration tab in homeassistant. I only expose the IP4 port. If need IP6, let me know.
8. If you want external access, be sure to forward your external port to your homeassistant IP.

## Transport mode in server.properties

Newer Bedrock server builds need the right `transport` value in `server.properties`, otherwise clients cannot connect. This comes straight from issue #95, where @helroz tested it against a live server and kindly wrote it up:

- In newer versions of Bedrock, make sure `transport=raknet` is set in `server.properties` instead of `transport=nethernet`. Without this change, it is impossible to connect.
- As of 2026-10-27, `nethernet` will, in principle, be mandatory. With `nethernet`, the add-on also needs a TCP connection on 19132 and the UDP range 19140-19155 in `config.json`. This is the exact `config.json` @helroz reported working (the `version`/`upstream` values are from their installed build; the updater bot bumps those over time):

```json
{
  "arch": [
    "amd64",
    "aarch64"
  ],
  "boot": "auto",
  "description": "Minecraft Dedicated Server",
  "environment": {
    "EULA": "TRUE",
    "SERVER_UDP_PORTS": "19140-19155"
  },
  "map": [
    "share:rw"
  ],
  "name": "minecraftbe",
  "options": {},
  "ports": {
    "19132/tcp": 19132,
    "19132/udp": 19132,
    "19140/udp": 19140,
    "19141/udp": 19141,
    "19142/udp": 19142,
    "19143/udp": 19143,
    "19144/udp": 19144,
    "19145/udp": 19145,
    "19146/udp": 19146,
    "19147/udp": 19147,
    "19148/udp": 19148,
    "19149/udp": 19149,
    "19150/udp": 19150,
    "19151/udp": 19151,
    "19152/udp": 19152,
    "19153/udp": 19153,
    "19154/udp": 19154,
    "19155/udp": 19155
  },
  "ports_description": {
    "19132/tcp": "Minecraft TCP Signaling",
    "19132/udp": "Minecraft UDP Port",
    "19140/udp": "NetherNet UDP Range 19140-19155"
  },
  "schema": {},
  "slug": "minecraftbe",
  "startup": "services",
  "upstream": "2026.7.6",
  "url": "https://github.com/jdeath/homeassistant-addons",
  "version": "2026.10.2",
  "ingress": false
}
```

Many thanks to @helroz for the tested setup — see issue #95 for the full report.

## Restart Automation

```
alias: Restart Minecraft Server
description: ""
trigger:
  - platform: time
    at: "02:00:00"
condition:
  - condition: time
    before: "00:00:00"
    weekday:
      - mon
      - wed
      - fri
    after: "00:00:00"
action:
  - service: hassio.addon_restart
    data:
      addon: 2effc9b9-minecraftbe
mode: single
```
[repository]: https://github.com/jdeath/homeassistant-addons

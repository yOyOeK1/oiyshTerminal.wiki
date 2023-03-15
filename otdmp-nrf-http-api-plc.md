## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdmp-nrf-http-api-plc-debcontrol)

- [x] [Dependencies](#Dependencies)

 . - [otdmp-nrf-http-api-plc](#otdmp-nrf-http-api-plc)

 . - [is doing it....](#is-doing-it)

 . - [if q {json}](#if-q-{json})

 . - [status](#status)

 . - [screenshots](#screenshots)

 . - [notes](#notes)






## Automatic information from otdmp-nrf-http-api-plc .deb/control

Package: otdmp-nrf-http-api-plc

Version: 0.0.3

Section: otdm

Priority: optional

Architecture: all

Depends: otdm-tools, otdm-tools-packitso, otdmp-nrf-http-api-db

#Recommends: python3-pip, python3-apt | python-apt

#Pre-Depends: otdm-installer (>=0.1) | otdm-installer-dummy (>=0.1)

Maintainer: B. Ceglik  <yoyoek@wp.pl>

Tag: oiyshTerminal, otdm, packitso

Description: Http api to help with plcs in the system. What there is, get some details, statistics. All over http and json as result. Now passing stuff from packitso ...   *This is a automatic build from packitso.json to .deb Wed 15 Mar 2023 11:50:58 AM EST packitsoSh.sh (0.0.7.17)*



## Dependencies:
    
[otdm-tools](./otdm-tools)
otdm-tools-packitso
otdmp-nrf-http-api-db
#Pre-Depends:
[otdm-installer](./otdm-installer)
(>=0.1)
[otdm-installer-dummy](./otdm-installer-dummy)
(>=0.1)


---


## otdmp-nrf-http-api-plc

   Is for getting information about your plc's in your system. So if you can do http you can have some interaction / information about this system.



## is doing it....

First of all it's working at http://....:1880/plc/ 

Second is that all queries to it need to be send in headers. Example curl to get echo from api...

```bash
curl -H 'q: {"echo": "abc"}' http://192.168.43.220:1880/plc | jq '.'
```

**Returns** {json} 

```json
{
  "msg": "echoBackAPI: abc END ECHO",
  "exitCode": 0
}
```



## if q {json}

"echo" {string} - will echo string back as json

"lsTopics" {string} - any string but key will return topics in system

 "stats" {string:tName} - to get statistics on topic





## status

in progress



## screenshots

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdmp-nrf-http-api-plc/data/data/com.termux/files/home/.otdm/p-nrf-http-api-plc/ss_allGlory.png)

*in all it's glory. On left flow in Node-RED. On right terminal with statistics of one of the topics*

## notes

---
        

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  
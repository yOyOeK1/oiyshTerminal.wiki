## Legend:

- [x] [info from deb package](#Automatic-information-from-otdm-mqtt-installer-debcontrol)

 . - [Depenencies](otdm-mqtt-installer#Depenencies)

- [otdm-mqtt-installer](otdm-mqtt-installer#otdm-mqtt-installer)

 . - [CHANGELOG](otdm-mqtt-installer#CHANGELOG)






## Automatic information from otdm-mqtt-installer .deb/control

Package:otdm-mqtt-installer

Version: 0.1.27

Section: base

Priority: optional

Architecture: all

#Depends: jq

Depends: otdm-tools, mosquitto

Recommends: mosquitto-clients

Maintainer: Bartlomiej Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal

X-Otdm: abc,cba,aaa,cc,{'ala':['kot','papuga']}

Description: It will install if not installed then setup mqtt to work with oiyshTerminal ecosystem

## Depenencies:
    
#Depends:
jq
[otdm-tools](./otdm-tools)
mosquitto
\n\n---\n\n
# otdm-mqtt-installer

It will install if not installed in the system mosquitto and mosquitto-clients.
Then after installation it will try to set it up to machene settings in as in
.otdm/config.json When it's done you will have running mqtt broker.

---
        

## CHANGELOG

dpkg (0.1)
  [ B.Ceglik ]
  * installs on termux
  * installs end setup mosquittos service
  -- B.Ceglik <yoyoek@wp.pl  22-12-25

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [tools](./otdm-tools)  
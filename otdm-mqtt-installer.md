

## Depends:

[otdm-tools](./otdm-tools)
mosquitto

---
        
# otdm-mqtt-installer

It will install if not installed in the system mosquitto and mosquitto-clients.
Then after installation it will try to set it up to machene settings in as in
.otdm/config.json When it's done you will have running mqtt broker.

---
        

### Automatic information from  otdm-mqtt-installer .deb/control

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

## CHANGELOG

dpkg (0.1)
  [ B.Ceglik ]
  * installs on termux
  * installs end setup mosquittos service
  -- B.Ceglik <yoyoek@wp.pl  22-12-25

---
## otdm family:
    
[otdm-cmqtt2mysql](./otdm-cmqtt2mysql)  [otdm-db-init](./otdm-db-init)  [otdm-db-init-dummy](./otdm-db-init-dummy)  [otdm-grafana-ds-MySql](./otdm-grafana-ds-MySql)  [otdm-installer-dummy](./otdm-installer-dummy)  [otdm-intranetrepo-debianish](./otdm-intranetrepo-debianish)  [otdm-intranetrepo-termux](./otdm-intranetrepo-termux)  [otdm-mqtt-installer](./otdm-mqtt-installer)  [otdm-mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [otdm-mrepo](./otdm-mrepo)  [otdm-termux-wake-lock](./otdm-termux-wake-lock)  [otdm-node-red-installer](./otdm-node-red-installer)  [otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)  [otdm-nrf-yss](./otdm-nrf-yss)  [otdm-nrf-ot-test](./otdm-nrf-ot-test)  [otdm-nrf-audio-onhost](./otdm-nrf-audio-onhost)  [otdm-nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [otdm-yss](./otdm-yss)  [otdm-tools](./otdm-tools)  
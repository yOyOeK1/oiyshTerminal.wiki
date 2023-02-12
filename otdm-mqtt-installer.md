
otdm-mqtt-installer

It will install if not installed in the system mosquitto and mosquitto-clients.
Then after installation it will try to set it up to mache settings in
.otdm/config.json

---
          

## Depends:

[otdm-tools](./otdm-tools.md)
mosquitto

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


# otdm-cmqtt2mysql

A bridge from mqtt to mysql for storing. Implemented in C it's fast. Have option to drop topics. Buffer query to db to reduce traffic. So If you have a mqtt broker and you want to refer to data in the past or use it in grafana you need this.







---
          

## Depends:

[otdm-db-init](./otdm-db-init)
[otdm-db-init-dummy](./otdm-db-init-dummy)
libmysqlclient-dev
libmosquitto-dev

---
        

### Automatic information from  otdm-cmqtt2mysql .deb/control

Package:otdm-cmqtt2mysql

Version: 0.1.50

Section: otdm

Priority: optional

Architecture: all

#Depends: jq, otdm-installer (>=0.1) | otdm-installer-dummy

#Recommends: jq, python (>=3.0) | python3

Depends: otdm-db-init | otdm-db-init-dummy, libmysqlclient-dev, libmosquitto-dev

Maintainer: Bartlomiej Ceglik <yoyoek@wp.pl>

Tag: oiyshTerminal, otdm, mysql, mqtt

Homepage: https://github.com/yOyOeK1/oiyshTerminal/otdm-cmqtt2mysql

Description: Connection app to connect data from mqtt 2 mysql.

## CHANGELOG



dpkg (0.1.1) unstable; urgency=low

  [ B.Ceglik ]
  *  first .deb version release...
    [] ubuntu
    [] termux

  -- B.Ceglik <yoyoek@wp.pl  23-02-01

    ---
    ## otdm family:
    
[otdm-cmqtt2mysql](./otdm-cmqtt2mysql)  [otdm-db-init](./otdm-db-init)  [otdm-db-init-dummy](./otdm-db-init-dummy)  [otdm-grafana-ds-MySql](./otdm-grafana-ds-MySql)  [otdm-installer-dummy](./otdm-installer-dummy)  [otdm-intranetrepo-debianish](./otdm-intranetrepo-debianish)  [otdm-intranetrepo-termux](./otdm-intranetrepo-termux)  [otdm-mqtt-installer](./otdm-mqtt-installer)  [otdm-mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [otdm-mrepo](./otdm-mrepo)  [otdm-termux-wake-lock](./otdm-termux-wake-lock)  [otdm-node-red-installer](./otdm-node-red-installer)  [otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)  [otdm-nrf-yss](./otdm-nrf-yss)  [otdm-nrf-ot-test](./otdm-nrf-ot-test)  [otdm-nrf-audio-onhost](./otdm-nrf-audio-onhost)  [otdm-nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [otdm-yss](./otdm-yss)  [otdm-tools](./otdm-tools)  
## Legend:

- [x] [info from deb package](#Automatic-information-from-otdm-db-init-debcontrol)

 . - [Depenencies](otdm-db-init#Depenencies)

 . - [CHANGELOG](otdm-db-init#CHANGELOG)






## Automatic information from otdm-db-init .deb/control

Package:otdm-db-init

Version: 0.1.21

Section: base

Priority: optional

Architecture: all

Depends: otdm-tools, mariadb-static | mariadb-server | mariadb

Recommends: mariadb-client

Maintainer: Bartlomiej Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal

Description: It will install if not installed then setup mariadb or mysql

  ass it's settup in .otdm/config.json in section .mysql

## Depenencies:
    
[otdm-tools](./otdm-tools)
mariadb-static
mariadb-server
mariadb
\n\n---\n\n
otdm-db-init

It will install if not installed in the system mariadb or mysql. Then it will
set it up as it's in .otdm/config.json section mysql

---
        

## CHANGELOG

dpkg (0.1)
  [ B.Ceglik ]
  * installs on termux
  * installs end setup mariadb or mysql service
  -- B.Ceglik <yoyoek@wp.pl  22-12-25

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [tools](./otdm-tools)  
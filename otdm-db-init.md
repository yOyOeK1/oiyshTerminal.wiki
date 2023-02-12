
otdm-db-init

It will install if not installed in the system mariadb or mysql. Then it will
set it up as it's in .otdm/config.json section mysql

---
          

## Depends:

[otdm-tools](./otdm-tools)
mariadb-static
mariadb-server
mariadb

---
        

### Automatic information from  otdm-db-init .deb/control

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

## CHANGELOG

dpkg (0.1)
  [ B.Ceglik ]
  * installs on termux
  * installs end setup mariadb or mysql service
  -- B.Ceglik <yoyoek@wp.pl  22-12-25

    ---
    ## otdm family:
    
[otdm-cmqtt2mysql](./otdm-cmqtt2mysql)  [otdm-db-init](./otdm-db-init)  [otdm-db-init-dummy](./otdm-db-init-dummy)  [otdm-grafana-ds-MySql](./otdm-grafana-ds-MySql)  [otdm-installer-dummy](./otdm-installer-dummy)  [otdm-intranetrepo-debianish](./otdm-intranetrepo-debianish)  [otdm-intranetrepo-termux](./otdm-intranetrepo-termux)  [otdm-mqtt-installer](./otdm-mqtt-installer)  [otdm-mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [otdm-mrepo](./otdm-mrepo)  [otdm-termux-wake-lock](./otdm-termux-wake-lock)  [otdm-node-red-installer](./otdm-node-red-installer)  [otdm-node-red-installer-dummy](./otdm-node-red-installer-dummy)  [otdm-nrf-yss](./otdm-nrf-yss)  [otdm-nrf-ot-test](./otdm-nrf-ot-test)  [otdm-nrf-audio-onhost](./otdm-nrf-audio-onhost)  [otdm-nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [otdm-yss](./otdm-yss)  [otdm-tools](./otdm-tools)  
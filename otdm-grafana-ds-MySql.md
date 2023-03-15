## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-grafana-ds-MySql-debcontrol)

- [x] [Dependencies](#Dependencies)

 . - [CHANGELOG](#CHANGELOG)






## Automatic information from otdm-grafana-ds-MySql .deb/control

Package: otdm-grafana-ds-mysql

Version: 0.22.17

Section: base

Priority: optional

Architecture: all

#Depends: jq

Pre-Depends: otdm-tools (>=0.20)

Maintainer: yoyoek@wp.pl

Description: Grafana datasource injection to have predictable datasource. When It will dpkg will add different otdm-stuffs then it will have fast comon ds to mysql. It's adding mysql datasource in

  to a Grafana. It will be used in rest of otdm stuff.

## Dependencies:
    
#Depends:
jq
Pre-Depends:
[otdm-tools](./otdm-tools)
(>=0.20)


---



## CHANGELOG

dpkg (0.22.1) unstable; urgency=low

  [ B.Ceglik ]
  TODO - conversion from export to injection.
  * checking new path:
  vanilla -> install
  installed -> remove
  installed -> purge
  installed -> upgrade
  installed -> reinstall
  removed -> install not workin ....

  * good deb flow info https://wiki.debian.org/MaintainerScripts
  * good deb flow info https://people.debian.org/~srivasta/MaintainerScripts.html
  * Up version to same as otdmTools.py

  -- B.Ceglik <yoyoek@wp.pl  22-12-30

dpkg (0.6) unstable; urgency=low

  [ B.Ceglik ]
  * Up version analizing stats...
  only preinst and it's full by otdmTools.py

  -- B.Ceglik <yoyoek@wp.pl  22-12-28

dpkg (0.5) unstable; urgency=low

  [ B.Ceglik ]
  * deb_stats. Step one make it! F%#@() drawing in ./

  -- B.Ceglik <yoyoek@wp.pl  22-12-28

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  
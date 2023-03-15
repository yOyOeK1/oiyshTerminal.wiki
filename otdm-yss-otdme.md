## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-yss-otdme-debcontrol)

- [x] [Dependencies](#Dependencies)

- [OTDM in yss](#OTDM-in-yss)

 . - [Status of coding...](#Status-of-coding)

 . - [ScreenShots](#ScreenShots)

 . . - [NOTES](#NOTES)






## Automatic information from otdm-yss-otdme .deb/control

Package: otdm-yss-otdme

Version: 0.2.1

Section: base

Priority: optional

Architecture: all

Maintainer: B.Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sitesTestExtDir/otdm

Depends: otdm-yss, otdm-nrf-otdm

Description: otdm for yss.



## Dependencies:
    
[otdm-yss](./otdm-yss)
otdm-nrf-otdm


---


# OTDM in yss

It need some explanation what is going on!?!@Xe  yss is a web site helping in hosting sites. OTDM is oiyshTerminal Debian Manager. I'm currently trying to fuse them together...

Package control file now use custom field X-Otdm. This field will be used by otdm tool as key binder for, package vs inputs of data what you have in the system. It will simplify step of sorting things if you want help. It will be possible
to find .debs maching your need of your current instance.

## Status of coding...

- [x] is in menu

- [x] list installed sites

- [x] view selected site

- [ ] enable / disable site

- [ ] uninstall site

- [x] list sites from repository

- [ ] install new stuff

- [ ] make one button branche

- [ ] deploy to repo sites

## ScreenShots

---

Otdm in menu. If all is ok you should see it in side menu.

![](https://raw.githubusercontent.com/yOyOeK1/oiyshTerminal/main/ySS_calibration/sitesTestExtDir/otdm/screenshots/01inMenu.png)



List of installed sites on your instance.

![list of installed](https://raw.githubusercontent.com/yOyOeK1/oiyshTerminal/main/ySS_calibration/sitesTestExtDir/otdm/screenshots/02InstalledApps.png)

---

Example of finding key word in sites. Site installed [off] (disabled) and color is saing it's external directory site.

![looking for](https://raw.githubusercontent.com/yOyOeK1/oiyshTerminal/main/ySS_calibration/sitesTestExtDir/otdm/screenshots/03LokingFor.png)

---

Application detail view.

![app details](https://raw.githubusercontent.com/yOyOeK1/oiyshTerminal/main/ySS_calibration/sitesTestExtDir/otdm/screenshots/04AppDetails.png)

---

Connecting web page user expirience with dpkg **.deb** user space. Integration with [otdm-tools](https://github.com/yOyOeK1/oiyshTerminal/blob/main/otdm-tools/).

![from dpkg passing otdmtools](https://raw.githubusercontent.com/yOyOeK1/oiyshTerminal/main/ySS_calibration/sitesTestExtDir/otdm/screenshots/05ListFromDpkgSearchOtdm.png)

---

Details form [otdm-tools](https://github.com/yOyOeK1/oiyshTerminal/blob/main/otdm-tools/DEBIAN/README.md) -> dpkg.

![details of deb](https://raw.githubusercontent.com/yOyOeK1/oiyshTerminal/main/ySS_calibration/sitesTestExtDir/otdm/screenshots/06DebPackageDetails.png)

### NOTES

Fore using diff, patch

* get patch update file
  
  ```bash
  $ diff -u ./oldFile ./newFile > ./patchToUpgrade.patch
  ```

* set patch on file
  
  ```bash
  $ patch ./oldFile ./patchToUpgrade.patch
  ```

* reverse downgrade
  
  ```bash
  $ patch -R ./oldFile ./patchToUpgrade.patch
  ```

* nice two columns view of two files and difference
  
  ```bash
  $ diff -y ./oldFile ./newFile
  ```

* https://www.shellhacks.com/create-patch-diff-command-linux/

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  
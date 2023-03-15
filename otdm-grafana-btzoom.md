## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-grafana-btzoom-debcontrol)

- [x] [Dependencies](#Dependencies)

 . - [otdm-grafana-btzoom](#otdm-grafana-btzoom)

 . - [100% manual installation](#100%-manual-installation)

 . - [from deb installation](#from-deb-installation)

 . - [status](#status)

 . - [screenshots](#screenshots)

 . - [notes](#notes)






## Automatic information from otdm-grafana-btzoom .deb/control

Package: otdm-grafana-btzoom

Version: 0.0.1

Section: base

Priority: optional

Architecture: all

#Depends: jq

#Pre-Depends: otdm-tools (>=0.20)

Maintainer: yoyoek@wp.pl

Description: Grafana plugino / hack to make interface make some custom things.

## Dependencies:
    
#Depends:
jq
#Pre-Depends:
[otdm-tools](./otdm-tools)
(>=0.20)


---


## otdm-grafana-btzoom

   Is a tiny .js file injection to index.html template of grafana. This step allow as to call this status as "Wear in moment". So currently as a first try of making it it have a list of functionality. By requesting url with arguments:

- otgHeaders=**[true:default|false]** - to show or hide page-title's
* otgOnly=**[number]** - number of panel witch maxis it to extreme :)

## 100% manual installation

In your grafana directory

* you have `./grafana/public/lib/` copy `otGrafanaBtZoom.js` to it (can get it from [link...](https://github.com/yOyOeK1/oiyshTerminal/blob/main/otdm-grafana-btzoom/data/data/com.termux/files/home/.otdm/grafana-btzoom/otGrafanaBtZoom.js_file_notLink))

* add at end of `./grafana/public/views/index.html` new line with ...
  
  ```html
  <script src="public/lib/otGrafanaBtZoom.js"></script>
  ```

* reload grafana page and you will get new button in top bar tools
  
  ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-grafana-btzoom/data/data/com.termux/files/home/.otdm/grafana-btzoom/ss_otgBt.png)

## from deb installation

TODO is comming ...

## status

working / usable / not installing correctly only manual installation

## screenshots

* show / hide page-title's

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-grafana-btzoom/data/data/com.termux/files/home/.otdm/grafana-btzoom/ss_otgHeaders_def.png)

*above is default view of a example page. Below is with &otgHeaders=false argument*

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-grafana-btzoom/data/data/com.termux/files/home/.otdm/grafana-btzoom/ss_otgHeaders_false.png)

Maximize it as `otgOnly` argument. First image shows default view

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-grafana-btzoom/data/data/com.termux/files/home/.otdm/grafana-btzoom/ss_otgOnly_def.png)

*lot of element around element with data. And bellow with `otgOnly=1` in this case is this...*

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-grafana-btzoom/data/data/com.termux/files/home/.otdm/grafana-btzoom/ss_otgOnly_1.png) or ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/otdm-grafana-btzoom/data/data/com.termux/files/home/.otdm/grafana-btzoom/ss_otgOnly_2.png)

*absolutely nothing else shown in kiosk mode of browser*

## notes

Nice!

---
        

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  
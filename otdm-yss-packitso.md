## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-yss-packitso-debcontrol)

- [x] [Dependencies](#Dependencies)

- [otdm-yss-packitso](#otdm-yss-packitso)

 . - [Using packitso](#Using-packitso)

 . - [Status of coding](#Status-of-coding)

 . - [Screenshots of the site](#Screenshots-of-the-site)

 . - [Notes](#Notes)






## Automatic information from otdm-yss-packitso .deb/control

Package: otdm-yss-packitso

Version: 0.0.1

Section: base

Priority: optional

Architecture: all

Maintainer: B.Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/packitso

Depends: otdm-yss, otdm-tools-packitso

Description: yss site Front end for otdm-tools-packitso



## Dependencies:
    
[otdm-yss](./otdm-yss)
otdm-tools-packitso


---


# otdm-yss-packitso

It is a yss site otdm-yss-packitso web front end and otdm-tools-packitso. Pack from otdm- family.

Easy way to deploy your stuff to otdmp- family. otdm-tools have build in driver proto layer. This is giving as a way to make a simple work in places. Word "work" in in meaning swap enable actions ( Node-RED flow, Grafana dashboard, yss-site, bash script, .... ) If word "work" in replaceable we have a `combo box` to select from types of available works. Selecting what to do to make a .deb. It adds all marginal scripts. Only to install / remove it as a .deb with stuff you select to put in it. Prepare selection to deployment to .deb

It use it's home directory as a storage for packitso sets. Directory is located in `.otdm/yss-packitso` In it you have folders `./p-*` those are the packitso folders.
In it you have `packitso.json` having all information needed for `otdmTool` to do background work. End result is updated repository with your new .deb file in it. NICE!

## Using packitso

From main yss site select "pack it so"

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_in_yss.png)

*you need to have it in your yss instance*

Then start new by pressing

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_start_new.png)

*click button to start making new ..*

Some minimum information about your upcoming .deb release

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_basic_form.png)

Easy. Select [ProtoDriver](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-tools#idea-of-otdmdriverprotopy) / [ident](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-tools#examples-of-using-it) from where you want to make a work on. Then select type of work. Then select what to take to deployment.

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_selected_driverProto.png)

*selected driverProto as node-red next to do is to set flow to deploy*

Saving

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_toastOnSave.png)

*Toast to let you know on status of saving...*

 Pack it so** ... to get **.deb**

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_clean_save_packitso.png)





## Status of coding

It's important section. This is still in progress project. It's to big to do it all at once :)

So **what we have** what **TODO**:

- [x] Main page

- [x] List of packitso'us
  
  - [x] fast way of backuping

- [x] Start new one

- [x] Save as new

- [x] Overwrite

- [ ] Delete

- [ ] otdm-dev

- [x] otdm-tools handlers ....
  
  - [x] execute `cmd` in `sh` layer and get `exitCode`
  
  - [x] be able to make backups
  
  - [x] init directory as git repository
  
  - [x] ....

- [x] Deploying packitso as .deb

- [ ] Examples, tutorials

- [x] rest..... ( oiyshTerminal - otdm all this repo final version )

## Screenshots of the site

**Main**
![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_mainPage.png)
*Main page of packitso. Super touch friendly using mApp. You can start new packitso or edit on from directory*



![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_toasts1OnIndex.png)

*Information on loading status updat*



**Editing**
![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_editingPackitso.png)
*Editing packitso ./p-nameOfPack/packitso.json This is a gate to have .deb with packitso solution*

## Notes

- [x] Init git repository from javascript in set directory. Makes carusela of directory to have backups option on crash.
  
  ```javascript
  let c = new mDoCmd();
  c.doSh('/data/data/com.termux/files/usr/bin/packitsoSh.sh -setPackGit /tmp/a/p-nrf-hhbell-tts','no',(d,r)=>{cl(d); c.cmdWork = false; });
  //on console on callback
  /*
  .....
  24: "exitCode:0" << -- NICE! more about [exitCode - in packitsoSh.sh](https://github.com/yOyOeK1/oiyshTerminal/blob/main/otdm-tools-packitso/data/data/com.termux/files/usr/bin/packitsoSh.sh)
  25: -1
  length:26
  [[Prototype]]:Array(0)
  */
  ```

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  
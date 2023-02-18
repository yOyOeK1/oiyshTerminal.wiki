## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-yss-packitso-debcontrol)

- [x] [Dependencies](#Dependencies)

- [otdm-yss-packitso](#otdm-yss-packitso)

 . - [Using it pack it so](#Using-it-pack-it-so)

 . - [Status of coding](#Status-of-coding)

 . - [Screenshots of the site](#Screenshots-of-the-site)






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

It is a yss site otdm-yss-packitso web front end. Pack from otdm- family.

Easy way to deploy your stuff to otdm- family. Otdm-tools have build in driver proto layer. This is giving as a way to make a simple work in places. Word "work" in in meaning swap enable actions ( Node-RED flow, Grafana dashboard, yss-site, bash script, .... ) If word "work" in replaceable we have a combo box to select from types of available works. Selecting what to do to make a .deb. It adds all marginal scripts. Only to install / remove it as a .deb. Prepare selection to deployment to .deb

It use it's home directory as a storage for pack it so sets. Directory is located in `.otdm/yss-packitso` In it you have folders `./p-*` those are the pack it so folders.
In it you have `packitso.json` having all information needed for `otdmTool` to do backgroud work. It's created by `otdm-yss-packitso`

## Using it - pack it so

From main select "pack it so".

Easy. Select host / source from where you want to make a work on. Then select type of work. Then select what to take to deployment. Set dir, name, description, author. Deploy...

Clean / Save / Deploy

## Status of coding

It's important section. This is still in progress project. It's to big to do it all at once :)

So **what we have** what **TODO**:

- [x] Main page

- [x] List of pack it so'us

- [x] Start new one

- [x] Save as new

- [ ] Save as overwrite

- [ ] otdm-tools handlers ....

- [ ] Deploying pack it so as .deb 

- [ ] Examples, tutorials

- [ ] rest..... ( oiyshTerminal - otdm all this repo final version )

## Screenshots of the site

|                                                           | whats on the photo                                                                                               |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| <img title="" src="./ss_mainPage.png" alt="" width="225"> | Main page of Pack it so. Super touch friendly using mApp. You can start new pack it so or edit on from directory |
| ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/packitso/ss_editingPackitso.png)                             | Editing pack it so ./p-nameOfPack/packitso.json This is a gate to have .deb with packitso solution               |

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-multisvg](./otdm-yss-multisvg)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-functions](./otdm-yss-test-functions)  [yss-packitso](./otdm-yss-packitso)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [tools](./otdm-tools)  
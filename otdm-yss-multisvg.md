## Legend:

- [x] [Info from deb package](#Automatic-information-from-otdm-yss-multisvg-debcontrol)

- [x] [Dependencies](#Dependencies)

- [multi SVG](#multi-SVG)

 . - [adding your svg to list](#adding-your-svg-to-list)

 . - [supported triks](#supported-triks)

 . . - [Examples](#Examples)

 . . - [TODO](#TODO)






## Automatic information from otdm-yss-multisvg .deb/control

Package: otdm-yss-multisvg

Version: 0.2.1

Section: base

Priority: optional

Architecture: all

Maintainer: B.Ceglik <yoyoek@wp.pl>

Homepage: https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/multiSVG

Depends: otdm-yss

Description: yss Site for starting clean .svg files and fast fast HMI !



## Dependencies:
    
[otdm-yss](./otdm-yss)


---


# multi SVG

You can use any .svg drawing app. I'm using inkscape. It's nice, known, opensource vector editor.

Text if you want to change text in them they need to be as text not paths. Object should be a paths not objects if you whant to do any thing with them different then "onclick".

## adding your svg to list

In ./ySS/sites/multiSVG you have **s_multiSVGPage.js** there is a "**svgsList**" for now you can add your name of a file :)

## supported triks

This is a short explanation what it's suporting:

* **by name of a object** - name of object in .svg is a bind info for binding mechanizm. Upcomming msg from mqtt topic "and/xRot" will be loking for "and_xRot" object name. If it's a text (not object) default option will be to add text to it as it's

* **using description feald**:
  
  * basic overwrite of setting function use sentence in descriptio:

```javascript
{
"use":"putText( this,  degToHdg( val )+'`' )"
}
```

This in a example of a discription in object properties from "inkscape". It will use function "**putText**" value will be run pass "**deToHdg**".

* **this** - is a object where is description.

* **val** - is a upcomming value

* **valRaw** - as alternative if you whant it will use value without brackets.

So you can see it's a wrapper for all possible action to use with .svg :)

* you can define **onclick** from drawing app :) In inkscape it's possible to set "onclick" function :) So adding:
  
  ```javastacktrace
  mulSvgOnClick('mqtt=1,topic=and/bt0,payload=click')
  ```

    It will send to mqtt, topic "and/bt0" with value "click".

### Examples

[yss and Faaast site! (youtube) ](https://www.youtube.com/watch?v=7A5ByLkzaOA)  [yss Faaast Attack - as chrome extension (youtube)](https://www.youtube.com/watch?v=ySlGNTGg7iQ)

|                                   | what is on the picture                                                                                                |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/multiSVG/ss_mainMenu.png)            | Main menu of posible .svg to select from. Read section how to add one or fill free to update it! TODO - auto reindex? |
| ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/multiSVG/ss_oneOfSvgs.png)           | Direct load of .svg and it's updating our text from image NICE!                                                       |
| ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main//ySS_calibration/sites/multiSVG/ss_workingGlobalShader.png) | Last check of shaders if we can invert it globally ? YES! So Screens Manager is fine with multi-svg !                 |

### TODO

- [ ] now on on ws message callback parser do only one object.

- [ ] for update index a Node-red flow? there is a http API

- [ ] interactivity do it need a name of a function? I'm all ready parsing .svg

- [ ] more examples

- [ ] shader don't work good it can be yss-bug

---
## otdm family:


[index](./otdm-index)  [cmqtt2mysql](./otdm-cmqtt2mysql)  [db-init](./otdm-db-init)  [db-init-dummy](./otdm-db-init-dummy)  [grafana-btzoom](./otdm-grafana-btzoom)  [grafana-ds-MySql](./otdm-grafana-ds-MySql)  [installer-dummy](./otdm-installer-dummy)  [intranetrepo-debianish](./otdm-intranetrepo-debianish)  [intranetrepo-termux](./otdm-intranetrepo-termux)  [mqtt-installer](./otdm-mqtt-installer)  [mqtt-installer-dummy](./otdm-mqtt-installer-dummy)  [mrepo](./otdm-mrepo)  [termux-wake-lock](./otdm-termux-wake-lock)  [node-red-installer](./otdm-node-red-installer)  [node-red-installer-dummy](./otdm-node-red-installer-dummy)  [nrf-yss](./otdm-nrf-yss)  [nrf-ot-test](./otdm-nrf-ot-test)  [nrf-audio-onhost](./otdm-nrf-audio-onhost)  [nrf-hhbell-binary](./otdm-nrf-hhbell-binary)  [yss](./otdm-yss)  [yss-project-manager](./otdm-yss-project-manager)  [yss-packitso](./otdm-yss-packitso)  [yss-shareitso](./otdm-yss-shareitso)  [yss-calibration](./otdm-yss-calibration)  [yss-autopilot-v3-svg](./otdm-yss-autopilot-v3-svg)  [yss-remote-camera](./otdm-yss-remote-camera)  [yss-basic-sail](./otdm-yss-basic-sail)  [yss-iloo-nav](./otdm-yss-iloo-nav)  [yss-multisvg](./otdm-yss-multisvg)  [yss-music-sync](./otdm-yss-music-sync)  [yss-iloo-nav-3d](./otdm-yss-iloo-nav-3d)  [yss-3d-compass1](./otdm-yss-3d-compass1)  [yss-test-functions](./otdm-yss-test-functions)  [yss-test-three-js](./otdm-yss-test-three-js)  [yss-test-maedv](./otdm-yss-test-maedv)  [yss-test-mdynoform](./otdm-yss-test-mdynoform)  [yss-imagehistorye](./otdm-yss-imagehistorye)  [yss-test-functionse](./otdm-yss-test-functionse)  [yss-otdme](./otdm-yss-otdme)  [otdmp-nrf-http-api-plc](./otdmp-nrf-http-api-plc)  [tools](./otdm-tools)  
# ySS_calibration

At the beginning simple web interface to calibrate accelerometers orientation. Phone running ySensorServer can be attach to boat in any orientation. But it's for me difficult to automatically calibrate the orientation. So I starter making ySS branche. Now it's a web orientated interface. You can not only calibrate accelerometers but also have instruments. 
All directory can be put in any place on oiyshTerminal where you can prow aid file over http for example grafana have public directory. From there you can use it on any device with web browser. If you don't want to use grafana it can be open at spot in browser by using file:// and then navigate to files.
It's connected with data coming from oiyshTerminal provider by node-red. It serves as a user interface.
As it is you can find many examples and pages with instruments. 
Creating new page is easy. It's a meter of drawing it in svg and use functions found in testFunc page. Binding events comming from node-red to svg element is a meter of one line of code.



link for to more in depth description: [Developers / programers / hackers version.](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/README.md)



### Screenshots

![](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/screenShots/autopilotAndOpencpnRMB.png?raw=true)

![](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/screenShots/basicSailing.png?raw=true)

![](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/screenShots/calibrateScreen.png?raw=true)

![](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/screenShots/shader_invert_redBlack.png?raw=true)

![](https://github.com/yOyOeK1/oiyshTerminal/blob/main/ySS_calibration/screenShots/ilooNav_withJQMobile.png?raw=true)
now coming with jquery mobile. So finger size of all buttons :) yeeee :)

More fun coming soon .... 
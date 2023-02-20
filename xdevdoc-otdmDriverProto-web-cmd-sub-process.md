# otdmDriverWebCmdSubProcess.py indepth explenation / documentation - coder edition
### otdmDriverProto
 [To index](./yss-js-functions#index)
# Table of Contents

* [otdmDriverWebCmdSubProcess](#otdmDriverWebCmdSubProcess)
  * [otdmDriverWebCmdSubProcess](#otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess)
    * [keyWord](#otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess.keyWord)

<a id="otdmDriverWebCmdSubProcess"></a>

# otdmDriverWebCmdSubProcess

<a id="otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess"></a>

## otdmDriverWebCmdSubProcess Objects

```python
class otdmDriverWebCmdSubProcess(otdmSubProc, otdmDriverProto)
```

to access it use:
`$ otdmTools.py -webCmdSubProcess ......`

Web cmd sub precess driverProto brings bash and pips to a game of oiyshTerminal and otdm-tools.
It's to run somethin externaly on different instance of otdm-tools or localy but event starting it
can be a web page javascript funcion invoque. Or as a element in any of your dayly tasks.

Brings bash layer to web page or Node-red.

For me updating system repository

## Example

```bash
$ otdmTools.py -pH "pH84946_91997" -oFile "/tmp/ee.json" -webCmdSubProcess \
'[cat,/data/data/com.termux/files/home/.otdm/config.json,|,jq,"keys in conf: "+keys[],-r]'
```
Return on mqtt subP/pH84946_91997/line
```bash
0:Node-RED/flow: grafana
1:Node-RED/flow: mqtt
2:Node-RED/flow: mysql
3:Node-RED/flow: node-red
4:Node-RED/flow: otdm
```
*This will `can` file in `bash pipe` it to `jq` parse it in `jq` add prefix. Result is send to mqtt at subP/pH84946_91997*

```bash
$ otdmTools.py -webCmdSubProcess "[mplayer,/myMusic.mp3]" -pH "pH93419_" -oFile "--"
```
This will start mqtt topic
- subP/pH93419_/status - will public starting or done
- subP/pH93419_/line - will give line by line from command
- subP/pH93419_/in - it's a stdin of command so in this example sending p will pause :)

**Check:** helper on javascript site [mDoCmd - documentation](./yss-js-functions-mDoCmd)

<a id="otdmDriverWebCmdSubProcess.otdmDriverWebCmdSubProcess.keyWord"></a>

#### keyWord

**keyWord**  **webCmdSubProcess**


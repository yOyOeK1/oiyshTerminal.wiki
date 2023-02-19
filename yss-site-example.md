# example ( Make your site ) - yss site .svg base data from mqtt
### yssPageExample
 [To index](./yss-js-functions#index)
<a name="s_basicSailPage"></a>

## s\_basicSailPage
It is init on start by pager.
Example yss site with description how to do it your self.
This class need to be in directory of your project.

This is minimum of overwriting to set up your page. or grab blank :)

**Kind**: global class  
**See**: [this code on - GitHub](https://github.com/yOyOeK1/oiyshTerminal/tree/main/ySS_calibration/sites/basic_sail)  

* [s_basicSailPage](#s_basicSailPage)
    * [new s_basicSailPage()](#new_s_basicSailPage_new)
    * [.getName](#s_basicSailPage+getName) ⇒
    * [.getDefaultBackgroundColor](#s_basicSailPage+getDefaultBackgroundColor) ⇒
    * [.getHtml](#s_basicSailPage+getHtml) ⇒
    * [.svgDyno](#s_basicSailPage+svgDyno) ⇒
    * [.looperIter()](#s_basicSailPage+looperIter)
    * [.getHtmlAfterLoad()](#s_basicSailPage+getHtmlAfterLoad)
    * [.svgDynoAfterLoad()](#s_basicSailPage+svgDynoAfterLoad)
    * [.onMessageCallBack(r)](#s_basicSailPage+onMessageCallBack)

<a name="new_s_basicSailPage_new"></a>

### new s\_basicSailPage()
overtire with your constructions...

<a name="s_basicSailPage+getName"></a>

### s_basicSailPage.getName ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [string] - name of your site

overtire function and set your site title  
<a name="s_basicSailPage+getDefaultBackgroundColor"></a>

### s_basicSailPage.getDefaultBackgroundColor ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [string] - html hex color definition of your background

overtire function and set default background color of your site  
<a name="s_basicSailPage+getHtml"></a>

### s_basicSailPage.getHtml ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [string] - to put in htmlDyno

overtire function
need to return html of your site  
<a name="s_basicSailPage+svgDyno"></a>

### s_basicSailPage.svgDyno ⇒
**Kind**: instance property of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
**Returns**: [xmlObject] - xml object

overtire functon and set
need to return xml object of .svg or nothing  
<a name="s_basicSailPage+looperIter"></a>

### s_basicSailPage.looperIter()
overtire methode and set
looper if you need one

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
<a name="s_basicSailPage+getHtmlAfterLoad"></a>

### s_basicSailPage.getHtmlAfterLoad()
overtire methode and set
will be called after .getHtml

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
<a name="s_basicSailPage+svgDynoAfterLoad"></a>

### s_basicSailPage.svgDynoAfterLoad()
overtire methode and set
invoke after .svgDyno()

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  
<a name="s_basicSailPage+onMessageCallBack"></a>

### s_basicSailPage.onMessageCallBack(r)
overtire function / methode
call on every msg comming from webSocket /ws/yss
it's a place to put your callbacks

**Kind**: instance method of [<code>s\_basicSailPage</code>](#s_basicSailPage)  

| Param | Type | Description |
| --- | --- | --- |
| r | <code>json</code> | incomming msg to process.  this is a place to put your callbacks.  expocting incomming message to be r = { "topic": "abc/cd", "payload": "11.3" } |


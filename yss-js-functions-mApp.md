# mApp. for fast touche GUI - jQuery Mobile in yss
### mApp
 [To index](./yss-js-functions#index)
<a name="mApp"></a>

## mApp
mApp is a helper from oiyshTerminal family - Main class

This one is helping with holding mobile look of your site. Powerd by jQuery Mobile is nice for fingers gui. Fast Big Buttons is what I need when I'm writing. I don't wast to do back button! This class is doing all for you. In area of simple gui for mobile.
**use in**: [yss-otdm](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss-otdme), [yss-packitso](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss-packitso), [yss-multisvg](https://github.com/yOyOeK1/oiyshTerminal/wiki/otdm-yss-multisvg)

**Kind**: global class  

* [mApp](#mApp)
    * [.appFrame](#mApp+appFrame) ⇒ <code>string</code>
    * [.makeNiceList](#mApp+makeNiceList) ⇒ <code>string</code>
    * [.lvElement](#mApp+lvElement) ⇒ <code>string</code>
    * [.lvBuild](#mApp+lvBuild) ⇒ <code>string</code>

<a name="mApp+appFrame"></a>

### mApp.appFrame ⇒ <code>string</code>
function returns Basic Frame of a page. if needed back or goTo button is there to use

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - to put it for example as `$('#htmlDyno').html( returnStr )`;  

| Param | Type | Description |
| --- | --- | --- |
| args | <code>json</code> | to set up thinks in frame. |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| args | <code>json</code> | The default values for frame arguments |
| args.goTo | <code>string</code> | if set then past to `pager.goToByHash(goTo)` to move without reloading |
| args.backButton | <code>string</code> | if set then past to `onclick="backButton"` |
| args.title | <code>string</code> | to put page header title |
| args.content | <code>string</code> | to put your content in frame |

**Example**  
```javascript
 $("#htmlDyno").html( mApp2.appFrame({
   "content":"Hello world",
   "goTo": "pager.goToByHash('pageByName=test functions')"
 }) );
 ```
*will put in htmlDymo div html element App Frame with Hello world in it.
 bonus go to button to go to test functions page.*

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/ySS_calibration/screenShots/ss_mApp_frame.png)
<a name="mApp+makeNiceList"></a>

### mApp.makeNiceList ⇒ <code>string</code>
wraps data with rule `key: <b>val</b></br>` fast !!

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - ready to put in your div or other place  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>dict</code> | expect dict of keys: vals |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| data | <code>dict</code> |  |
| data['key' | <code>string</code> | key is a name to use as description of a value |
| data.key | <code>string</code> | value to display strong |

<a name="mApp+lvElement"></a>

### mApp.lvElement ⇒ <code>string</code>
to make your stuff in lightning speed wrap your data to nice stuff.

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - to put it for example as `$('#htmlDyno').html( returnStr )`;  

| Param | Type | Description |
| --- | --- | --- |
| head | <code>string</code> | set head of list view item |
| content | <code>string</code> \| <code>json</code> | if {string} then put as content of item |
| link | <code>string</code> | [''=DefultValue] - not set link at all or if set put `<a href="#" noclick="link"...` over all item |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| content | <code>object</code> | set more custome things like |
| content.img | <code>string</code> | url for image to put on left of item |
| content.content | <code>string</code> \| <code>dict</code> | put it as content or if {dict} set do automaticly a list of parameters in item. it will make `key: <strong>value</strong>` |
| content.tip | <code>string</code> \| <code>dict</code> | set head  tip cloud in right top corner of item |
| content.class | <code>string</code> | set extra class at `<h2 class="..` try `ui-body-b` |
| content.content | <code>object</code> | if is dict then do expect that is a {"key":1,"index":23} |
| content.content | <code>dict</code> | if dictionary then use rule `key: <strong>val</strong><br>` |
| content.tip | <code>dict</code> | if dictionary then use rule `key: <strong>val</strong><br>` |

**Example**  
```javascript
 tr+= this.app.lvBuild({
  "header": "files in directory:",
  "headerTip": items.length,
  "items": items
 });
```
A fast way to get consistance look

![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/ySS_calibration/screenShots/ss_mAppLvBuilderImages.png)
 ![](https://github.com/yOyOeK1/oiyshTerminal/raw/main/ySS_calibration/screenShots/ss_mAppLvBuilderData.png)
<a name="mApp+lvBuild"></a>

### mApp.lvBuild ⇒ <code>string</code>
Build in easy way list view customizable and fast touch freandly!

**Kind**: instance namespace of [<code>mApp</code>](#mApp)  
**Returns**: <code>string</code> - to put it for example as `$('#htmlDyno').html( returnStr )`;  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> \| <code>json</code> | if {string} directly element in frame of list view |

**Properties**

| Name | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | if {json} set up thinks in list view to build |
| data.header | <code>string</code> | sets header of list view |
| data.headerTip | <code>string</code> | sets header tip / noti info |
| data.items | <code>string</code> \| <code>array</code> \| <code>json</code> | array of Objects `mApp.lvElement` to list view |
| data.searchOn | <code>bool</code> | [true=DefaultValue] |


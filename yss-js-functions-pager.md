# pager. for doing some magic.. with your yss
### sPager
 [To index](./yss-js-functions#index)
<a name="sPager"></a>

## sPager
Class sPager is a helper from oiyshTerminal family - Main class
But we should refer to instance `pager` Nice!

This one is helping managing sites. Having menu shaders and work with Screens manager. This is only a documentation to help you how to use it to do somethin you want!

**Kind**: global class  

* [sPager](#sPager)
    * [.setPage(pageNo)](#sPager+setPage)
    * [.goToByHash(url)](#sPager+goToByHash) ⇒ <code>string</code>

<a name="sPager+setPage"></a>

### sPager.setPage(pageNo)
Methode - **not recomendet** shortest way to set now a different site but not the best. Check `.goToByHash()`

**Kind**: instance method of [<code>sPager</code>](#sPager)  

| Param | Type | Description |
| --- | --- | --- |
| pageNo | <code>integer</code> | will sec curent site from `this.pages[pageNo]` to set now |

<a name="sPager+goToByHash"></a>

### sPager.goToByHash(url) ⇒ <code>string</code>
**Kind**: instance method of [<code>sPager</code>](#sPager)  
**Returns**: <code>string</code> - correct string to use in `onclick="returnValue"` to sustain back in browser. Passing arguments and not reload ish  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | in zone of yss |

**Example**  
```javascript
// clean way to change a page and ads timestamp
// at end as updater to reduce chaching
pager.goToByHash('pageByName=pack it so');
```

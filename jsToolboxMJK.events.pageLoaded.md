# $jsTB.events.pageLoaded(sender, e) event

Is fired when page was completely loaded.

## Syntax

```javascript
$jsTB.funcs.pageLoaded(sender, e);
```


## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| sender  | Object  | The sending object.  |
| e  | Object  | The event arguments.  |

## Examples

```javascript
var oldEvent = $jsTB.funcs.pageLoaded;

$jsTB.funcs.pageLoaded = function(sender, e) {
    oldEvent(sender, e);

    //TODO
};
```
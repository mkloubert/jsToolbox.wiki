# $jsTB.events.pageLoaded(sender, e) event

Is fired when page was completely loaded.

## Syntax

```javascript
$jsTB.events.pageLoaded(sender, e);
```

## Parameters

| Name  | Type  | Description  |
| ------------- | ------------- | ------------- |
| sender  | Object  | The sending object.  |
| e  | Object  | The event argument.  |

### e

The event argument has the following structure:

#### Methods

##### invokeDefault()

Invokes the default action.

```javascript
$jsTB.events.pageLoaded = function(sender, e) {
    e.invokeDefault();

    //TODO
};
```

## Examples

```javascript
var oldEvent = $jsTB.funcs.pageLoaded;

$jsTB.events.pageLoaded = function(sender, e) {
    // better way is to call 'e.invokeDefault()'
    oldEvent(sender, e);

    //TODO
};
```
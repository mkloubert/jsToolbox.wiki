# $jsTB.page.vars property

Stores page specific variables / getter properties.

## Syntax

```javascript
$jsTB.page.vars;
```

## Examples

```javascript
$jsTB.page.addVar('myVar1', 'TM')
          .addVar('myVar2', function() {
                                return new Date();
                            });

// 'TM'
var a = $jsTB.page.vars.myVar1;
// current time
var b = $jsTB.page.vars.myVar2;
```

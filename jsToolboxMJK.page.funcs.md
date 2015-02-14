# $jsTB.page.funcs property

Stores page specific functions.

## Syntax

```javascript
$jsTB.page.funcs;
```

## Examples

```javascript
$jsTB.page.funcs.calSum = function(a, b) {
    return a + b;
};

// 29958
var a = $jsTB.page.funcs.calSum(5979, 23979);
```

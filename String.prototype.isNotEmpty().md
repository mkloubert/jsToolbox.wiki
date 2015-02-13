# String.prototype.isNotEmpty() method

Checks if the string is empty or not.

## Syntax

```javascript
String.prototype.isNotEmpty();
```

## Result

Is empty `FALSE` or not `TRUE`.

## Examples

```javascript
var s1 = '';
var s2 = ' ';
var s3 = 'TM';

// (false)
var res1 = s1.isNotEmpty();
// (true)
var res2 = s2.isNotEmpty();
// (true)
var res3 = s3.isNotEmpty();
```
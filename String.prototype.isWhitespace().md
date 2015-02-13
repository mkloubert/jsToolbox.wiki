# String.prototype.isWhitespace() method

Checks if the string is empty or contains whitespaces only.

## Syntax

```javascript
String.prototype.isWhitespace();
```

## Result

String is empty / contains whitespaces only or not.

## Examples

```javascript
// (true)
var res1 = '     '.isWhitespace();
// (true)
var res2 = ''.isWhitespace();
// (false)
var res3 = ' TM '.isWhitespace();
```
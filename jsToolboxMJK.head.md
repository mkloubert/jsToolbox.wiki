# $jsTB.head property

Gets the jQuery selector for the `HEAD` tag of the current document.

## Syntax

```javascript
$jsTB.head;
```

## Examples

### Example 1

```html
<html>
  <head></head>

  <body></body>
</html>
```

```javascript
var newTitle = $('<title></title>');
newTitle.text('TM');

$jsTB.head.append(newTitle);
```

#### Output

```html
<html>
  <head>
    <title>TM</title>
  </head>

  <body></body>
</html>
```

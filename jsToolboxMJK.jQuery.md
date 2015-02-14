# $jsTB.jQuery property

Gets the [jQuery function](http://api.jquery.com/).

## Syntax

```javascript
$jsTB.jQuery;
```

or

```javascript
$jsTB.$;
```

## Examples

### Example 1

```html
<ul id="TM">
  <li class="MK"></li>
  <li class="YS"></li>
  <li class="MK"></li>
</ul>
```

```javascript
$jsTB.jQuery('#TM .MK').text(23979);

// shorter way
$jsTB.$('#TM .YS').text('---');
```

#### Output

```html
<ul id="TM">
  <li class="MK">23979</li>
  <li class="YS">---</li>
  <li class="MK">23979</li>
</ul>
```

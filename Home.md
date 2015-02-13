# jsToolbox Wiki

## Extensions

### Array

| Name  | Description  |
| ------------- | ------------- |
| [[isEmpty()|Array.prototype.isEmpty()]]  | Checks if that array is empty or not.  |
| [[isNotEmpty()|Array.prototype.isNotEmpty()]]  | Checks if that array is NOT empty.  |

### Number

| Name  | Description  |
| ------------- | ------------- |
| [[padLeft()|Number.prototype.padLeft()]]  | Returns the number as string with a minimum length with padding chars at the beginning.  |

### String

| Name  | Description  |
| ------------- | ------------- |
| [[endsWith()|String.prototype.endsWith()]]  | Checks if that string ends with a specific expression.  |
| [[format()|String.prototype.format()]]  | Handles that string as formatted string.  |
| [[formatArray()|String.prototype.formatArray()]]  | Handles that string as formatted string.  |
| [[isEmpty()|String.prototype.isEmpty()]]  | Checks if that string is empty or not.  |
| [[isNotEmpty()|String.prototype.isNotEmpty()]]  | Checks if that string is NOT empty.  |
| [[isNullOrWhitespace()|String.isNullOrWhitespace()]]  | Checks if a string is (null) or contains whitespaces only.  |
| [[isWhitespace()|String.prototype.isWhitespace()]]  | Checks if that string contains whitespaces only.  |
| [[padLeft()|String.prototype.padLeft()]]  | Returns that string as string with a minimum length with padding chars at the beginning.  |
| [[startsWith()|String.prototype.startsWith()]]  | Checks if that string starts with a specific expression.  |
| [[trim()|String.prototype.trim()]]  | Trims the whitespaces from that string.  |
| [[trimLeft()|String.prototype.trimLeft()]]  | Trims the whitespaces from that string on the left side.  |
| [[trimRight()|String.prototype.trimRight()]]  | Trims the whitespaces from that string on the right side.  |
| [[ucwords()|String.prototype.ucwords()]]  | Uppercase the first character of each word in that string.  |

## Globals

### events

| Name  | Description  |
| ------------- | ------------- |
| [[pageLoaded|jsToolboxMJK.events.pageLoaded]]  | Is fired when page was completely loaded.  |

### Functions

| Name  | Description  |
| ------------- | ------------- |
| [[asFunc()|jsToolboxMJK.funcs.asFunc()]]  | Keeps sure to return an object as (getter) function.  |
| [[asJQuery()|jsToolboxMJK.funcs.asJQuery()]]  | Keeps sure to return an object as jQuery (wrapped) object.  |
| [[buildBatch()|jsToolboxMJK.funcs.buildBatch()]]  | Creates an object that builds and handles a batch invokation.  |
| [[eval()|jsToolboxMJK.funcs.eval()]]  | Executes JavaScript code globally.  |
| [[invoke()|jsToolboxMJK.funcs.invoke()]]  | Invokes a function inside a try-catch block and returns the result as object.  |
| [[invokeArray()|jsToolboxMJK.funcs.invokeArray()]]  | Invokes a function inside a try-catch block and returns the result as object. The arguments for the function are submitted as array.  |
| [[isArray()|jsToolboxMJK.funcs.isArray()]]  | Checks if an object is an array or not.  |
| [[isFunc()|jsToolboxMJK.funcs.isFunc()]]  | Checks if an object is a function or not.  |
| [[isJQuery()|jsToolboxMJK.funcs.isJQuery()]]  | Checks if an object is a jQuery object or not.  |
| [[isString()|jsToolboxMJK.funcs.isString()]]  | Checks if an object is a string or not.  |
| [[openPopup()|jsToolboxMJK.funcs.openPopup()]]  | Opens a popup window.  |
| [[registerForFileUpload()|jsToolboxMJK.funcs.registerForFileUpload()]]  | Registers a HTML form for custom file upload handling.  |
| [[toStringSafe()|jsToolboxMJK.funcs.toStringSafe()]]  | Converts/casts an object to a non-(null) string.  |
| [[trim()|jsToolboxMJK.funcs.trim()]]  | Trims the whitespaces of a string.  |
| [[trimLeft()|jsToolboxMJK.funcs.trimLeft()]]  | Trims the whitespaces of a string on the left side.  |
| [[trimRight()|jsToolboxMJK.funcs.trimRight()]]  | Trims the whitespaces of a string on the right side.  |
| [[waitForPage()|jsToolboxMJK.funcs.waitForPage()]]  | Waits until the page has been loaded and initialized and invokes an action after that.  |

### Properties

| Name  | Description  |
| ------------- | ------------- |
| [[$|jsToolboxMJK.jQuery]]  | Gets the jQuery object / function.  |
| [[body|jsToolboxMJK.body]]  | Gets the jQuery selector for the BODY-tag of the current HTML document.  |
| [[head|jsToolboxMJK.head]]  | Gets the jQuery selector for the HEAD-tag of the current HTML document.  |
| [[jQuery|jsToolboxMJK.jQuery]]  | Gets the jQuery object / function.  |
| [[noop|jsToolboxMJK.noop]]  | Gets a dummy function.  |
| [[now|jsToolboxMJK.now]]  | Gets the current time.  |
| [[nowUTC|jsToolboxMJK.nowUTC]]  | Gets the current time in UTC.  |

## Page

### Functions

| Name  | Description  |
| ------------- | ------------- |
| [[addElement()|jsToolboxMJK.page.addElement()]]  | Adds an element selector to jsToolboxMJK.page.elements by default.  |
| [[addOnLoaded()|jsToolboxMJK.page.addOnLoaded()]]  | Adds an action for pageLoaded event.  |
| [[addVar()|jsToolboxMJK.page.addVar()]]  | Adds a variable / property to jsToolboxMJK.page.vars by default.  |

### Properties

| Name  | Description  |
| ------------- | ------------- |
| [[elements|jsToolboxMJK.page.elements]]  | Stores page specific elements / jQuery selectors.  |
| [[funcs|jsToolboxMJK.page.funcs]]  | Stores page specific functions.  |
| [[lang|jsToolboxMJK.page.lang]]  | Handles language specific operations.  |
| [[vars|jsToolboxMJK.page.vars]]  | Stores page specific variables.  |

### Request context

#### Properties

| Name  | Description  |
| ------------- | ------------- |
| [[GET|jsToolboxMJK.page.request.GET]]  | Storage for GET / query variables.  |

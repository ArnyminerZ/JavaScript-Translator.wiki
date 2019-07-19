# setElementText
**Returns:** Nothing
## Description
This is used for setting the content text of a DOM element. Obtaining it directly from the translation databases, from the key specified. And also, you have the possibility to use placeholders to replace fields.
## Arguments
### element
The DOM element to set the content to. This can be obtained, for example. From `document.getElementById("element")`.
### key
The translation key to use.
### replace
A dictionary for replacing the placeholders specified in the translation, for example, if your have this language file:
```json
{
  ...
  "concat-key": "The user %user% has been blocked by %buser%"
  ...
}
```
You can use
```javascript
setElementText(elem, "concat-key", { 
    "%user%": "Michael",
    "%buser%": "John"
});
```
To replace the marked placeholders.
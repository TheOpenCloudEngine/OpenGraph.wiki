# Overriding getMessage() function
Opengraph queries the localized message by calling the getMessage(key) method. If you want to customize the messages, you can override it.

```
var messages = {
    select: '선택',
    copy  : '복사',
    ...
}

OG.prototypes.getMessage = function(key){
    return messages[key];
}
  
```
## JSON Style Configuration
### Renderer Definition
```javascript
{
    "type": "<stretched|classified|unique>",
    "colors": [
        [<value>, "#<hex color>"],
        ...
    ],
    "options": {
        "<key>": "<value>",
        ...
    }
}
```

### Options for All Renderers
```javascript
{
    "fill_value": <value>
}
```


#### Stretched Renderer Options
```javascript
{
    "color_space": "<rgb|hsv>"
}
```

#### Unique Renderer Options
```javascript
{
    "labels": ["<label 1>", "<label 2>", ...]
}
```

### Styles Definition
```javascript
{
    "<variable name>": <renderer definition>,
    ...
}
```
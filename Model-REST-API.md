Schema of the REST-API response for the parsed Style-, Shape- and Diagram-DSL.

## Root
```json
{
  "styles": [ "Style" ],
  "shapes": [ "Shape" ],
  "connections": [ "Connection" ],
  "diagram": "Diagram",
}
```

## Style
```json
{
  "allowedHighlighting": {
    "color": "String",
    "gradient": {
      "horizontal": "Boolean",
      "area": [
        {
          "offset": "Integer",
          "color": "String",
        }
      ],
    }
  },
  "background": {
    "color": "String",
    "gradient": {
      "horizontal": "Boolean",
      "area": [
        {
          "offset": "Integer",
          "color": "String",
        }
      ],
    }
  },
  "fontBold": "Boolean",
  "fontColor": {
    "transparent": "Boolean",
    "color": "String",
    "gradient": {
      "horizontal": "Boolean",
      "area": [
        {
          "offset": "Integer",
          "color": "String",
        }
      ],
    }
  },
  "fontItalic": "Boolean",
  "fontName": "String",
  "fontSize": "Integer",
  "lineColor": {
    "transparent": "Boolean",
    "color": "String",
  },
  "lineStyle": "String",
  "lineWidth": "Integer",
  "name": "String",
  "multiselectedHighlighting": {
    "color": "String",
    "gradient": {
      "horizontal": "Boolean",
      "area": [
        {
          "offset": "Integer",
          "color": "String",
        }
      ],
    }
  },
  "selectedHighlighting": {
    "color": "String",
    "gradient": {
      "horizontal": "Boolean",
      "area": [
        {
          "offset": "Integer",
          "color": "String",
        }
      ],
    }
  },
  "transparency": "Double",
  "unallowedHighlighting": {
    "color": "String",
    "gradient": {
      "horizontal": "Boolean",
      "area": [
        {
          "offset": "Integer",
          "color": "String",
        }
      ],
    }
  },
}
```

## Shape
```json
{
  "elements": [
    {
      "curveHeight": "Integer",
      "curveWidth": "Integer",
      "endPoint": {
        "x": "Integer",
        "y": "Integer",
      },
      "id": "String",
      "points": [
        {
          "x": "Integer",
          "y": "Integer",
        }
      ],
      "position": {
        "x": "Integer",
        "y": "Integer",
      },
      "sizeHeight": "Integer",
      "sizeWidth": "Integer",
      "startPoint": {
        "x": "Integer",
        "y": "Integer",
      },
      "style": "Style",
      "type": "String",
    }
  ],
  "name": "String",
  "proportional": "Boolean",
  "sizeHeightMax": "Integer",
  "sizeHeightMin": "Integer",
  "sizeWidthMax": "Integer",
  "sizeWidthMin": "Integer",
  "stretchingHorizontal": "Boolean",
  "stretchingVertical": "Boolean",
  "style": "Style",
  "svg": "String",
}
```

## Connection
```json
{
  "name": "String",
  "placings": [
    {
      "positionDistance": "Integer",
      "positionOffset": "Double",
      "shape": {
        "curveHeight": "Integer",
        "curveWidth": "Integer",
        "endPoint": {
          "x": "Integer",
          "y": "Integer",
        },
        "id": "String",
        "points": [
          {
            "x": "Integer",
            "y": "Integer",
          }
        ],
        "position": {
          "x": "Integer",
          "y": "Integer",
        },
        "sizeHeight": "Integer",
        "sizeWidth": "Integer",
        "startPoint": {
          "x": "Integer",
          "y": "Integer",
        },
        "style": "Style",
        "type": "String",
      }
    }
  ],
  "style": "Style",
}
```

## Diagram
```json
{
  "edges": [
    {
      "connection": {
        "name": "String",
        "vals": [
          {
            "key": "String",
            "value": "String",
          }
        ],
        "vars": [
          {
            "key": "String",
            "value": "String",
          }
        ],
      },
      "from": "MClass",
      "mReference": "MReference",
      "name": "String",
      "to": "MClass",
    }
  ],
  "nodes": [
    {
      "mClass": "MClass",
      "name": "String",
      "palette": "String",
      "shape": {
        "name": "String",
        "vals": [
          {
            "key": "String",
            "value": "String",
          }
        ],
        "vars": [
          {
            "key": "String",
            "value": "String",
          }
        ],
      },
    }
  ],
}
```
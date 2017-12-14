* [GET: /rest/v1/meta-models/:metaModelId/style](#get-restv1meta-modelsmetamodelidstyle)
* [GET: /rest/v1/meta-models/:metaModelId/shape](#get-restv1meta-modelsmetamodelidshape)
* [GET: /rest/v1/meta-models/:metaModelId/diagram](#get-restv1meta-modelsmetamodeliddiagram)

## GET: /rest/v1/meta-models/:metaModelId/style

Schema of the REST-API response for the parsed Style-DSL.

<details>
<summary>Definition:</summary>

```json
{
  "code": "String",
  "styles": [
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
      "font": {
        "bold": "Boolean",
        "color": "String",
        "gradient": {
          "horizontal": "Boolean",
          "area": [
            {
              "offset": "Integer",
              "color": "String",
            }
          ],
        },
        "italic": "Boolean",
        "name": "String",
        "size": "Integer",
        "transparent": "Boolean",
      },
      "line": {
        "color": "String",
        "style": "String",
        "transparent": "Boolean",
        "width": "Integer",
      },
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
  ]
}
```
</details>

## GET: /rest/v1/meta-models/:metaModelId/shape

Schema of the REST-API response for the parsed Shape-DSL.

<details>
<summary>Definition:</summary>

```json
{
  "code": "String",
  "shapes": [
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
  ],
  "connections": [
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
  ]
}
```
</details>

## GET: /rest/v1/meta-models/:metaModelId/diagram

Schema of the REST-API response for the parsed Diagram-DSL.

<details>
<summary>Definition:</summary>

```json
{
  "code": "String",
  "model": {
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
}
```
</details>
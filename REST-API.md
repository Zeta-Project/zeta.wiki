* [GET: /rest/v1/meta-models/:metaModelId/style](#get-metamodel-style)
* [GET: /rest/v1/meta-models/:metaModelId/shape](#get-metamodel-shape)
* [GET: /rest/v1/meta-models/:metaModelId/diagram](#get-metamodel-diagram)

## GET Metamodel Style

Schema of the REST API response for the parsed Style DSL.

<details>
<summary>Definition:</summary>

```json
{
  "styles": [
    {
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
        "size": "Integer"
      },
      "line": {
        "color": "String",
        "style": "String",
        "width": "Integer"
      },
      "name": "String"
    }
  ]
}
```
</details>

<details>
<summary>Example:</summary>

```json
{
  "styles": [
     {
      "background": {
        "color": "rgba(255, 255, 255, 1)"
      },
      "font": {
        "size":20
      },
      "line": {
        "color": "rgba(0, 0, 0, 1)",
        "style": "DASH",
        "width": 1
      },
      "name": "Y"
    }
  ]
}
```
</details>

Color strings are represented as RGBA:
```
color: "rgba(255, 255, 255, 0.5)"
```

## GET Metamodel Shape

Schema of the REST API response for the parsed Shape DSL.

<details>
<summary>Definition:</summary>

```json
{
  "shapes": {
    "nodes": [
      {
        "name": "String",
        "conceptElement": "String",
        "edges": [
          "String",
          "String"
        ],
        "size": {
          "width": "Integer",
          "height": "Integer",
          "widthMax": "Integer",
          "widthMin": "Integer",
          "heightMax": "Integer",
          "heightMin": "Integer"
        },
        // svg --> Not implemented
        "svg": "String",
        "style": "Style",
        "resizing": {
          "horizontal": "Boolean",
          "vertical": "Boolean",
          "proportional": "Boolean"
        },
        "geoElements": [
          //Geo-Elements (rectangle)
          {
            "curve": {
              "width": "Integer",
              "height": "Integer"
            },
            "endPoint": {
              "x": "Integer",
              "y": "Integer"
            },
            "identifier": "String",
            "points": [
              {
                "x": "Integer",
                "y": "Integer"
              }
            ],
            "position": {
              "x": "Integer",
              "y": "Integer"
            },
            "size": {
              "width": "Integer",
              "height": "Integer"
            },
            "startPoint": {
              "x": "Integer",
              "y": "Integer"
            },
            "text": "StaticString",
            "multiline": "Boolean",
            "align": {
              "horizontal": "String",
              "vertical": "String"
            },
            "editable": "Boolean",
            "for": {
              "each": "String",
              "as": "String"
            },
            "childGeoElements": [
              {
                //example: rectangle --> textfield
              }
            ],
            "style": "Style",
            "type": "String",
            "id": "UniqueID"
          }
        ]
      }
    ],
    "edges": [
      {
        "name": "String",
        "style": "Style",
        "conceptElement": "String",
        "target": "String",
        "placings": [
          {
            "style": "String",
            "position": {
              "distance": "Integer",
              "offset": "Double"
            },
            "geoElement": {
              //Geo-Element (polygon)
              "curve": {
                "width": "Integer",
                "height": "Integer"
              },
              "endPoint": {
                "x": "Integer",
                "y": "Integer"
              },
              "identifier": "String",
              "points": [
                {
                  "x": "Integer",
                  "y": "Integer"
                }
              ],
              "position": {
                "x": "Integer",
                "y": "Integer"
              },
              "size": {
                "width": "Integer",
                "height": "Integer"
              },
              "startPoint": {
                "x": "Integer",
                "y": "Integer"
              },
              "text": "StaticString",
              "multiline": "Boolean",
              "align": {
                "horizontal": "String",
                "vertical": "String"
              },
              "editable": "Boolean",
              "for": {
                "each": "String",
                "as": "String"
              },
              "style": "Style",
              "type": "String",
              "id": "UniqueID"
            }
          }
        ]
      }
    ]
  }
}
```
</details>

<details>
<summary>Example:</summary>

```json
{
  "shapes": {
    "nodes": [
      {
        "name": "KnotenNode",
        "conceptElement": "Knoten",
        "edges": [
          "hatKindEdge"
        ],
        "size": {
          "width": 10,
          "height": 15,
          "widthMax": 20,
          "widthMin": 10,
          "heightMax": 25,
          "heightMin": 15
        },
        "svg": "SVG",
        "style": "Style",
        "resizing": {
          "horizontal": false,
          "vertical": false,
          "proportional": true
        },
        "geoElements": [
          {
            "size": {
              "width": 10,
              "height": 15
            },
            "position": {
              "x": 3,
              "y": 4
            },
            "childGeoElements": [
              {
                "identifier": "überschrift",
                "size": {
                  "width": 10,
                  "height": 15
                },
                "position": {
                  "x": 3,
                  "y": 4
                },
                "multiline": false,
                "align": {
                  "horizontal": "middle",
                  "vertical": "middle"
                },
                "style": "Style",
                "type": "textfield",
                "id": "UniqueID"
              },
              {
                "identifier": "compartment",
                "size": {
                  "width": 10,
                  "height": 15
                },
                "position": {
                  "x": 3,
                  "y": 4
                },
                "childGeoElements": [
                  {
                    "text": "kennNummer = ",
                    "size": {
                      "width": 10,
                      "height": 15
                    },
                    "position": {
                      "x": 3,
                      "y": 4
                    },
                    "style": "Style",
                    "type": "statictext",
                    "id": "UniqueID"
                  },
                  {
                    "identifier": "kennNummerWert",
                    "size": {
                      "width": 10,
                      "height": 15
                    },
                    "position": {
                      "x": 3,
                      "y": 4
                    },
                    "multiline": false,
                    "align": {
                      "horizontal": "middle",
                      "vertical": "middle"
                    },
                    "style": "Style",
                    "type": "textField",
                    "id": "UniqueID"
                  }
                ],
                "style": "Style",
                "type": "compartement",
                "id": "UniqueID"
              }
            ],
            "style": "BlackWhiteStyle",
            "type": "ellipse",
            "id": "UniqueID"
          },
          {
            "size": {
              "width": 10,
              "height": 15
            },
            "position": {
              "x": 3,
              "y": 4
            },
            "editable": true,
            "for": {
              "each": "hatAttribut",
              "as": "attribut"
            },
            "childGeoElements": [
              {
                // textfield...
              }
            ],
            "style": "Style",
            "type": "repeating",
            "id": "UniqueID"
          }
        ]
      },
      {
        "name": "MatroschkaNode",
        "conceptElement": "Knoten",
        "edges": [],
        "size": {
          "width": 10,
          "height": 15,
          "widthMax": 20,
          "widthMin": 10,
          "heightMax": 25,
          "heightMin": 15
        },
        "svg": "SVG",
        "style": "Style",
        "resizing": {
          "horizontal": false,
          "vertical": false,
          "proportional": true
        },
        "geoElements": [
          // rectangle...
          // repeating...
        ]
      }
    ],
    "edges": [
      {
        "name": "hatKindEdge",
        "conceptElement": "Knoten.hatKind",
        "target": "Knoten",
        "placings": [
          {
            "style": "PfeilStyle",
            "position": {
              "distance": 1,
              "offset": 1.0
            },
            "geoElement": {
            "geoElement": {
              "points": [
                {
                  "x": 0,
                  "y": 0
                },
                {
                  "x": 20,
                  "y": 10
                },
                {
                  "x": 40,
                  "y": 0
                },
                {
                  "x": 20,
                  "y": -10
                }
              ],
              "type": "polygon",
              "id": "UniqueID"
            }
          }
        ]
      }
    ]
  }
}
```
</details>

### Geo Elements

Definition for single geo elements in REST API. Each element contains a unique ID.

<details>
<summary>Line:</summary>

```json
{
  "startPoint": {
    "x": "Integer",
    "y": "Integer"
  },
  "endPoint": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "line",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>Polyline:</summary>

```json
{
  "points": [
    {
      "x": "Integer",
      "y": "Integer"
    }
  ],
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "polyline",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>Polygon:</summary>

```json
{
  "points": [
    {
      "x": "Integer",
      "y": "Integer"
    }
  ],
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "polygon",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>Rectangle:</summary>

```json
{
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "rectangle",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>RoundedRectangle:</summary>

```json
{
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "curve": {
    "width": "Integer",
    "height": "Integer"
  },
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "roundedRectangle",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>Ellipse:</summary>

```json
{
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "ellipse",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>Statictext:</summary>

```json
{
  "text": "StaticString",
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "statictext",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>Textfield:</summary>

```json
{
  "identifier": "String",
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  // editable --> false = display textfield as label 
  "editable": "Boolean",
  "multiline": "Boolean",
  "align": {
    "horizontal": "String",
    "vertical": "String"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "textfield",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>Compartement:</summary>

```json
// Not implemented
{
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "compartement",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>RepeatingBox:</summary>

```json
{
  "editable": "Boolean",
  "for": {
    "each": "String",
    "as": "String"
  },
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "type": "repeatingBox",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>HorizontalLayout:</summary>

```json
{
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "horizontalLayout",
  "id": "UniqueID"
}
```
</details>

<details>
<summary>VerticalLayout:</summary>

```json
{
  "childGeoElements": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "verticalLayout",
  "id": "UniqueID"
}
```
</details>

## GET Metamodel Diagram

Schema of the REST API response for the parsed Diagram DSL.

<details>
<summary>Definition:</summary>

```json
{
  "diagrams": [
    {
      "name": "String",
      "palettes": [
        {
          "name": "String",
          "nodes": [
            "String",
            "String"
          ]
        }
      ]
    },
    {
      "name": "String",
      "palettes": [
        {
          "name": "String",
          "nodes": [
            "String",
            "String"
          ]
        }
      ]
    }
  ]
}
```
</details>

<details>
<summary>Example:</summary>

```json
{
  "diagrams": [
    {
      "name": "BaumDiagramm",
      "palettes": [
        {
          "name": "BaumElemente",
          "nodes": [
            "KnotenNode"
          ]
        }
      ]
    },
    {
      "name": "MatroschkaDiagramm",
      "palettes": [
        {
          "name": "MatroschkaElemente",
          "nodes": [
            "MatroschkaNode"
          ]
        }
      ]
    }
  ]
}
```
</details>

### Definitions for frontend development

**Structure**

* Editor
```
- all JointJS (editor) specific JS-Files
```

* Style
```
- StyleGenerator.js
- StyleGenerator.test.js
```

* Diagram
```
- DiagramGenerator.js
- DiagramGenerator.test.js
```

* Shape
```
- ShapeGenerator.js
- ShapeGenerator.test.js
- NodeGenerator.js
- NodeGenerator.test.js
- EdgeGenerator.js
- EdgeGenerator.test.js
- GeoModelGenerator.js
- GeoModelGenerator.test.js
```

Note: Move the tests in a separate directory after a new implementation.
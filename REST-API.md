* [GET: /rest/v1/meta-models/:metaModelId/style](#get-restv1meta-modelsmetamodelidstyle)
* [GET: /rest/v1/meta-models/:metaModelId/shape](#get-restv1meta-modelsmetamodelidshape)
* [GET: /rest/v1/meta-models/:metaModelId/diagram](#get-restv1meta-modelsmetamodeliddiagram)

## GET: /rest/v1/meta-models/:metaModelId/style

Schema of the REST-API response for the parsed Style-DSL.

<details>
<summary>Definition:</summary>

```json
{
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

<details>
<summary>Example:</summary>

```json
{
  "styles": [
    {
      "background": {
        "color": "#FFFFFF",
      },
      "font": {
        "bold": true,
        "color": "#000000",
        "italic": true,
        "name": "Helvetica",
        "size": 20,
        "transparent": "Boolean",
      },
      "line": {
        "color": "#000000",
        "style": "DASH",
        "transparent": false,
        "width": 1,
      },
      "name": "Y",
      "transparency": 1.0,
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
  "shapes": {
    "nodes": [
      {
        "name": "String",
        "ConceptElement": "String",
        "edgesForNode": [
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
        "svg": "String",
        "style": "Style",
        "resizing": {
          "horizontal": "Boolean",
          "vertical": "Boolean",
          "proportional": "Boolean"
        },
        "geoModels": [
          //Geo-Models (rectangle)
          {
            "curveHeight": "Integer",
            "curveWidth": "Integer",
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
            "childGeoModels": [
              {
                //example: rectangle --> textfield
              }
            ],
            "style": "Style",
            "type": "String"
          }
        ]
      }
    ],
    "edges": [
      {
        "name": "String",
        "ConceptElement": "String",
        "target": "String",
        "placings": [
          {
            "style": "String",
            "positionDistance": "Integer",
            "positionOffset": "Double",
            "geoModel": {
              //Geo-Model (polygon)
              "curveHeight": "Integer",
              "curveWidth": "Integer",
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
              "type": "String"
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
        "ConceptElement": "Knoten",
        "edgesForNode": [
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
        "geoModels": [
          {
            "identifier": "ellipse",
            "size": {
              "width": 10,
              "height": 15
            },
            "position": {
              "x": 3,
              "y": 4
            },
            "childGeoModels": [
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
                "type": "textfield"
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
                "childGeoModels": [
                  {
                    "identifier": "StaticTextForKennNummer",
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
                    "type": "statictext"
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
                    "type": "textfield"
                  }
                ],
                "style": "Style",
                "type": "compartement"
              }
            ],
            "style": "BlackWhiteStyle",
            "type": "ellipse"
          },
          {
            "identifier": "String",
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
            "childGeoModels": [
              {
                // textfield...
              }
            ],
            "style": "Style",
            "type": "repeating"
          }
        ]
      },
      {
        "name": "MatroschkaNode",
        "ConceptElement": "Knoten",
        "edgesForNode": [],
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
        "geoModels": [
          // rectangle...
          // repeating...
        ]
      }
    ],
    "edges": [
      {
        "name": "hatKindEdge",
        "ConceptElement": "Knoten.hatKind",
        "target": "Knoten",
        "placings": [
          {
            "style": "PfeilStyle",
            "positionDistance": 1,
            "positionOffset": 1.0,
            "geoModel": {
              "identifier": "polygonForEdge",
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
              "style": "Style",
              "type": "polygon"
            }
          }
        ]
      }
    ]
  }
}

```

</details>

### Geo-Models

Definition for single Geo-Models as Element in REST-API (GeoModels)

<details>
<summary>Line:</summary>

```json
{
  "identifier": "String",
  "startPoint": {
    "x": "Integer",
    "y": "Integer"
  },
  "endPoint": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "line"
}
```

</details>

<details>
<summary>Polyline:</summary>

```json
{
  "identifier": "String",
  "points": [
    {
      "x": "Integer",
      "y": "Integer"
    }
  ],
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "polyline"
}
```

</details>

<details>
<summary>Polygon:</summary>

```json
{
  "identifier": "String",
  "points": [
    {
      "x": "Integer",
      "y": "Integer"
    }
  ],
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "polygon"
}
```

</details>

<details>
<summary>Rectangle:</summary>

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
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "rectangle"
}
```

</details>

<details>
<summary>RoundedRectangle:</summary>

```json
{
  "identifier": "String",
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "curveHeight": "Integer",
  "curveWidth": "Integer",
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "roundedRectangle"
}
```

</details>

<details>
<summary>Ellipse:</summary>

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
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "ellipse"
}
```

</details>

<details>
<summary>Statictext:</summary>

```json
{
  "identifier": "String",
  "text": "StaticString",
  "size": {
    "width": "Integer",
    "height": "Integer"
  },
  "position": {
    "x": "Integer",
    "y": "Integer"
  },
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "statictext"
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
  "multiline": "Boolean",
  "align": {
    "horizontal": "String",
    "vertical": "String"
  },
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "textfield"
}
```

</details>

<details>
<summary>Compartement:</summary>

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
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "compartement"
}
```

</details>

<details>
<summary>Repeating:</summary>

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
  "editable": "Boolean",
  "for": {
    "each": "String",
    "as": "String"
  },
  "childGeoModels": [
    {
      //example: rectangle --> textfield
    }
  ],
  "style": "Style",
  "type": "repeating"
}
```

</details>


## GET: /rest/v1/meta-models/:metaModelId/diagram

Schema of the REST-API response for the parsed Diagram-DSL.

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
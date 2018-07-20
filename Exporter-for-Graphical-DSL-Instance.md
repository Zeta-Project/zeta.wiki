## General
The data schema described here is expected for the transfer of an instance of the GraphicalDSL instance from the frontend to the backend. <br>

## Graphical DSL Instance
The model used for the generation is then filled from this predefined data structure in the backend. The data to be transported is read from the UI state of the JointJs framework used in the frontend. <br>

## Exporter structure
Basically, the data is transmitted in a JSON format, which has the in Basic structure defined entities at the top level.

### Basic structure

Definition of the top level of the GraphicalDSL instance.

```json
{
  "name": "String",
  "graphicalDslId": "String",
  "nodes": [],
  "edges": [], 
  "attributes": [],
  "attributeValues": {},
  "methods": []
}
```

<details>
<summary>Definition:</summary>

| Key | Type | Description |
| ------------- |:-------------:|:-------------:|
| name | String | Name of the graphical DSL instance |
| graphicalDslId| String | Identifier of the graphical DSL instance |
| nodes | List of Nodes | List of all in the graphical DSL instance modeled nodes |
| edges | List of Edges | List of all in the graphical DSL instance modeled edges |
| attributes | Empty list | Deprecated data structures |
| attributeValues | empty object | Deprecated data structures |
| methods | empty list | Deprecated data structures |

</details>

#### Deprecated data structures

At the highest level, the definition of attributes is no longer supported by the back end, making the transfer of possible attributes unnecessary. However, since the model in the backend still expects the entities, an empty placeholder must also be passed.<br>

The definition of methods is generally no longer supported by the backend, so that a meaningful specification of methods is not possible in the lower levels of the GraphicalDslInstance.

### Nodes

Nodes represent the instances of entities defined in the concept. 

```json
"nodes": [
   {
      "name": "String",
      "className": "String",
      "outputEdgeNames": ["String"],
      "inputEdgeNames": ["String"],
      "attributes": [],
      "attributeValues": {},
      "methods": []
   }
]
```

<details>
<summary>Definition of a Node:</summary>

| Key | Type | Description |
| ------------- |:-------------:|:-------------:|
| name | String | Name of the node |
| className | String | Name of the concept entity that is instantiated by the node |
| outputEdgeNames | Strings | List of all edges starting from the node |
| inputEdgeNames | Strings | List of all edges that go into the node |
| attributes | List of Attributes | List of definitions of the properties of the attributes that are used |
| attributeValues | Object | Values of the attributes |
| methods | empty list | Deprecated data structures |
</details>

### Edges

Edges represent the instances of references defined in the concept for specific entities.

```json
"edges": [
   {
      "name": "String",
      "referenceName": "String",
      "sourceNodeName": "String",
      "targetNodeName": "String",
      "attributes": [],
      "attributeValues": {},
      "methods": []
   }
]
```

<details>
<summary>Definition of an Edge:</summary>

| Key | Type | Description |
| ------------- |:-------------:|:-------------:|
| name | String | Name of the Edge |
| referenceName | String | Name of the concept reference that is instantiated by the Edge |
| sourceNodeName | Strings | ID of the source node |
| targetNodeName | Strings | ID of the target node |
| attributes | List of Attributes | List of definitions of the properties of the attributes that are used |
| attributeValues | Object | Values of the attributes |
| methods | empty list | Deprecated data structures |
</details>

### Attributes

The definition of an attribute is divided into two areas. On the one hand, attributes defines the properties of an attribute, while attributeValues stores the values belonging to the respective attributes.

The connection between the two areas is made using the name of the attribute. The name is defined in attributes and used as a key in attributeValues. These must match.

#### attributes

Attributes defines the properties required for the specific attribute. These can differ from the properties defined in the concept and must therefore be specified individually for each attribute.

```json
"attributes": [
   {
      "name": "AttributName",
      "globalUnique": "Boolean",
      "localUnique": "Boolean",
      "type": "String",
      "default": {
         "value": "String",
         "type": "String"
      },
      "constant": "Boolean",
      "singleAssignment": "Boolean",
      "expression": "String",
      "ordered": "Boolean",
      "transient": "Boolean"
   }
]
```


<details>
<summary>Definition on an Attribute:</summary>

| Key | Type | Description |
| ------------- |:-------------:|:-------------:|
| name | String | Name of the Attribute |
| globalUnique | Boolean | Deprecated propertie <br> Defines whether the attribute should be globally unique |
| localUnique | Boolean | Deprecated propertie <br> Defines whether the attribute should be locally unique. |
| type | Strings | Type of the Attribute |
| default | Object | Default value for the attribute. <br> Corresponds to the structure of an attributeValue  |
| constant | Boolean | Deprecated propertie |
| singleAssignment | Boolean | Deprecated propertie |
| expression | String | Deprecated propertie |
| ordered | Boolean | Deprecated propertie |
| transient | Boolean | Deprecated propertie |
</details>


#### attributeValues

An attributeVvalue is defined by the name of the attribute that contains an list of values. Each value must define the type of the attribute again in addition to the actual value. Regardless of whether the 'Mulitline' property of the attribute is set or not, a list of attributes is always expected.

```json
"attributeValues": {
   "anAttributeValueName": [
      {
         "value": "String",
         "type": "String"
      }
   ]
}
```

A value consists of the following two entries:

<details>
<summary>Definition of an attributeValue:</summary>

| Key | Type | Description |
| ------------- |:-------------:|:-------------:|
| value | String | Value of the Attribute |
| type | String | Type of the Attribute |
</details>

An attribute always returns a list of values, regardless of whether mulitline is set in the properties or not.

The type information is defined both in attributes and in AttributeValue, which leads to redundancy. Therefore, care should be taken to always use the same type. Or it is recommended to resolve this redundancy in the future.

## Example


<details>
<summary>Example</summary>

```json
{
  "name": "exampleGrapicalDslInstance",
  "graphicalDslId": "543efc93-6501-4bcf-8fa1-15ea2444fc53",
  "nodes": [
    {
      "name": "0b82ac75-5255-4c1a-a4a4-5c0d14036e28",
      "className": "Klasse",
      "outputEdgeNames": [],
      "inputEdgeNames": ["2c4a2b20-b816-471a-9d5c-901a2088c4d0"],
      "attributes": [
        {
          "name": "anAttibute",
          "globalUnique": false,
          "localUnique": false,
          "type": "String",
          "default": {
            "value": "",
            "type": "String"
          },
          "constant": false,
          "singleAssignment": false,
          "expression": "",
          "ordered": false,
          "transient": false
        }, {
          "name": "anotherAttribute",
          "globalUnique": false,
          "localUnique": false,
          "type": "String",
          "default": {
            "value": "",
            "type": "String"
          },
          "constant": false,
          "singleAssignment": false,
          "expression": "",
          "ordered": false,
          "transient": false
        }
      ],
      "attributeValues": {
        "anAttibute": [
          {
            "value": "anExampleValue",
            "type": "String"
          }
        ],
        "anotherAttribute": [
          {
            "value": "anotherExampleValue",
            "type": "String"
          }
        ]
      },
      "methods": []
    },
    {
      "name": "d3af3baa-0567-476f-b1a6-7fb2b3625aab",
      "className": "Klasse",
      "outputEdgeNames": ["2c4a2b20-b816-471a-9d5c-901a2088c4d0"],
      "inputEdgeNames": [],
      "attributes": [],
      "attributeValues": {},
      "methods": []
    }
  ],
  "edges": [
    {
      "name": "2c4a2b20-b816-471a-9d5c-901a2088c4d0",
      "referenceName": "hasReference",
      "sourceNodeName": "d3af3baa-0567-476f-b1a6-7fb2b3625aab",
      "targetNodeName": "0b82ac75-5255-4c1a-a4a4-5c0d14036e28",
      "attributes": [
        {
          "name": "edgeAttribute",
          "globalUnique": false,
          "localUnique": false,
          "type": "String",
          "default": {
            "value": "",
            "type": "String"
          },
          "constant": false,
          "singleAssignment": false,
          "expression": "",
          "ordered": false,
          "transient": false
        }
      ],
      "attributeValues": {
        "edgeAttribute": [
          {
            "value": "ExampleValueInEdges",
            "type": "String"
          }
        ]
      },
      "methods": []
    }
  ],
  "attributes": [],
  "attributeValues": {},
  "methods": []
}
```

</details>

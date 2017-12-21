## General
Zeta defines three different textual DSLs to enable a graphical modeling language.

## Diagram
The diagram DSL is the link between the textual DSL's and the graphical editor (meta-model).<br>
It includes nodes and edges that link the meta-model to its graphical components (shape & style).

A diagram is described with:
```
diagram <identifier> for <identifier> { [<node>] | [<edge>] }
```
***

Example with all attributes: (all attributes are described later)
```
diagram MetamodelDiagram for Metamodel {
 node classNode for MetaClass {
  shape: classShape
  palette: Class;
 }
 node inClassNode for MetaInterface {
  shape: interfaceShape
  palette: Interface;
 }
 edge BaseClassRealization for BaseClassRealization {
  connection : realization
  from : MetaClass
  to : MetaInterface
  palette : realizationConnection;
 }
}
```

### Node
The Node is one element in diagram DSL and is described with:
```
node <identifier> for <identifier> { [<nodeAttributes>] }
```
### Attributes
**shape**

`shape:<identifier>`

**palette**

`palette:<String>`

***

### Edge
The Edge is one element in diagram DSL and is described with:
```
edge <identifier> for <identifier> { [<edgeAttributes>] }
```
### Attributes
**connection**

`connection:<identifier>`

**from**

`from:<identifier>`

**to**

`to:<identifier>`

**palette**

`palette:<String>`
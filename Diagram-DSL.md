## General
Zeta defines three different [textual DSLs](https://github.com/Zeta-Project/zeta/wiki/Textual-DSLs) to enable a graphical modeling language.

## Diagram
The diagram DSL is the link between the textual DSL's and the graphical editor (meta model).<br>
It includes nodes in separated palettes to configure the graphical editor.

**Note:** You can define multiple diagram to support several diagram types within in th graphical editors.

**_Multiple diagrams are currently not implemented in the frontend!_**

A diagram is described with:
```
diagram <identifier>{ palette <identifier> {<NoteNames>} }
```
***
Example with all attributes: (all attributes are described later)
```
diagram MyDiagram {
  palette Anchors {    
    TeamAnchorNode    
    PeriodAnchorNode 
  }  
  palette Entities {    
    EntityNode  
  }
}
```
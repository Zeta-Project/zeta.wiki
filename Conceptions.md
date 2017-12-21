# New Diagram - DSL
```
diagram <ClassDiagram> {
  palette <Classes>{
    <class>,
    <enum>
  }
  palette <Abstract>{
    <interface_standard>,
    <abstractClass>
  }
}

diagram <ComponentDiagram>{
  palette <Components>{
    <package>,
    <component>
  }
  palette <Abstract>{
    <interface_lolipop>
  }
}
```
# New Shape - DSL
```
node <Class_For_ClassDiagram> for <ConceptElement-Klasse> {
  edges{
    <ToKlasse>,
    <xxx>
  }
  
  sizeMin(width=10, height=15)
  sizeMax(width=20, height=25)
  resizing(horizontal= true, vertical= false, proportional= true)
  
  rectangle {
    style = A
    position(x=3, y=4)
    size(width=10, height=15)
    textlabel {
       identifier= <name>
       position(x=3, y=4)
             size(width=10, height=15)
       align(horizontal= right, vertical= middle)
    }
  }
  rectangle {
    style = B
    position(x=3, y=4)
    size(width=10, height=15)
    textfield{
       identifier= <hasAttrib>.<name>
       multiline = true
       position(x=3, y=4)
             size(width=10, height=15)
       align(horizontal= right, vertical= middle)
    }
  }
}

edge <ToKlasse> for <ConceptElement-Klasse>.<has> {
    target = <ConceptElement-Klasse>
  placing {
    style = B
    position (offset=1.0)
    polygon {
      point(x=0,y=0)
      point(x=-20,y=10)
      point(x=-40,y=0)
      point(x=-20,y=-10)
    }
  }
}


edge <xxx> for <xxx> {
  ??? // secondary example to show that we have multiple edges per node. This is obviously not implemented
}


node <Component> for <ConceptElement-Komponente> {
  edges {}
  
  sizeMin(width=10, height=15)
  sizeMax(width=20, height=25)
  resizing(horizontal= true, vertical= false, proportional= true)
  
  rectangle {
    style = B
    position(x=3, y=4)
    size(width=10, height=15)
    textfield{
      identifier= <name>
      multiline = false
      position(x=3, y=4)
      size(width=10, height=15)
      align(horizontal= right, vertical= middle)
    }
  }
  repeating {
                editable = true
    for <klasse> in <hasKlasse>
    ellipse {
      style = A
      position(x=3, y=4)
      size(width=10, height=15)
      textfield{
        identifier= <klasse>.<name>
        multiline = false
        position(x=3, y=4)
        size(width=10, height=15)
        align(horizontal= right, vertical= middle)
      }
    }
    rectangle { // spacer
      style = Invisible
      size(width= 10, height= 4)
    }
  }
  
}
```
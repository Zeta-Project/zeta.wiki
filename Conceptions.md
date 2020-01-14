# Concept for Example

![ConceptV1](https://github.com/Zeta-Project/zeta/blob/master/wiki/ConceptV1.png)

# Class Diagram

![KlassenDiagramV1](https://github.com/Zeta-Project/zeta/blob/master/wiki/KlassenDiagramV1.png)

# Component Diagram

![KomponentenV1](https://github.com/Zeta-Project/zeta/blob/master/wiki/KomponentenV1.png)


# New Diagram - DSL
```
diagram <ClassDiagram> {
  palette <Classes>{
    <Class>,
    <enum>  // this is not part of the example
  }
  palette <Abstract>{
    <interface_standard>,  // this is not part of the example
    <abstractClass>  // this is not part of the example
  }
}

diagram <ComponentDiagram>{
  palette <Components>{
    <package>,  // this is not part of the example
    <component> 
  }
  palette <Abstract>{
    <interface_lolipop>  // this is not part of the example
  }
}
```
# New Shape - DSL
```
node <Class> for <Klasse> {  // 'Class' is for diagram ClassDiagram; 'Klasse' is a Concept element (see Cocept)
  edges{
    <ToKlasse>,
    <NamedReference>
  }
  
  sizeMin(width=10, height=15)
  sizeMax(width=20, height=25)
  resizing(horizontal= true, vertical= false, proportional= true)
  style = X  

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

// <Klasse> extends <KlassenElemente> and <has> is inherited from <KlassenElemente>
edge <ToKlasse> for <Klasse>.<has> { // has is an association in Concept between Klasse and Klasse
  target = <Klasse>
  placing {
    style = B
    offset=1.0
    polygon {
      point(x=0,y=0)
      point(x=-20,y=10)
      point(x=-40,y=0)
      point(x=-20,y=-10)
    }
  }
}


edge <NamedReference> for <KlassenElemente>.<ref>.<namedReference> { // 'KlassenElemente', 'namedReference' are Concept elements
  target = /*<NamedReference>.*/<has>.<KlassenElemente>
  placing {
    style = B
    offset=0.5
    rectangle {
      style = B
      position(x=3, y=4)
      size(width=10, height=15)
      textfield{
        identifier = <name> // this is the name attribute in Concept element 'namedReference'
        multiline = false
        position(x=3, y=4)
        size(width=10, height=15)
        align(horizontal= right, vertical= middle)
      }
    }
  }
}


node <Component> for <Komponente> { // 'Komponente' is a Concept element
  edges {}
  
  sizeMin(width=10, height=15)
  sizeMax(width=20, height=25)
  resizing(horizontal= true, vertical= false, proportional= true)
  
  rectangle {
    style = B
    position(x=3, y=4)
    size(width=10, height=15)
    textfield{
      identifier = <name>
      multiline = false
      position(x=3, y=4)
      size(width=10, height=15)
      align(horizontal= right, vertical= middle)
    }
  }
  repeating {
    editable = true
    for(each=hasKlasse, as=klasse) // klasse is a variable name defined here. this has nothing to do with the element Klasse in Concept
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
 Use Case 1
Diagramm Bearbeiten
Hauptakteur
User
Auslöser
Klick auf Concept Model Button
Vorbedingungen
Ein Projekt wurde angelegt
Eine Definition wurde geladen
Die drei DSL wurden geladen
Nachbedingungen im Erfolgsfall
Die angepasste definition.js kann lokal gespeichert werden
Die angepasste definition.js kann auf dem Server gespeichert werden.
Hauptszenario (Normallfall) 
Das Bearbeiten des Concept Models verändert die definition.js in echtzeit. Speichern ist nicht nötig.
Erweiterungen (Fehler, Ausnahmen, …) 
Der User muss im Ausnahmefall manuell Speichern.

```
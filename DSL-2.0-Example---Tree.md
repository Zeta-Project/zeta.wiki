## Example
### Tree
![](https://github.com/Zeta-Project/zeta/blob/master/wiki/examples/treeExample_tree.PNG)
### Matroschka
![](https://github.com/Zeta-Project/zeta/blob/master/wiki/examples/treeExample_matroschka.PNG)

## Concept
![](https://github.com/Zeta-Project/zeta/blob/master/wiki/examples/treeExample_concept.PNG)
## Diagram-DSL 2.0
```
diagram BaumDiagramm {
  palette BaumElemente {
    KnotenNode
  }
}
diagram MatroschkaDiagramm {
  palette MatroschkaElemente {
    MatroschkaNode
  }
}
```

## Shape-DSL 2.0
```
node KnotenNode for Knoten {
  edges { 
    hatKindEdge
  }

  // Node-Attributes
  style: KnotenStyle
  sizeMin(width: 10, height: 15)
  sizeMax(width: 20, height: 25)
  resizing(horizontal: false, vertical: false, proportional: true)
  
  // Geo-Models
  ellipse { 
    style: BlackWhiteStyle
    position(x: 3, y: 4)
    size(width: 10, height: 15)
	
    textfield {
      identifier: überschrift
      multiline: false
      position(x: 3, y: 4)
      size(width: 10, height: 15)
      align(horizontal: middle, vertical: middle)
    }

    compartement {
      // ...
      statictext {
        text: "kennNummer = "
        // ...
      }
      textfield {
	identifier: kennNummerWert
        // ...
      }
    }

    repeating {
      editable: true
      for(each: hatAttribut, as: attribut)

      compartement {
        textfield {
          identifier: attribut.name
          // ...
        }
        statictext {
          text: " = "
          // ...
        }
        textfield {
          identifier: attribut.wert
          // ...
        }
      }
    }
  } 
}

edge hatKindEdge for Knoten.hatKind {
  target: Knoten
  placing {
    style: PfeilStyle
    // ...
  }
}

node MatroschkaNode for Knoten {
  // no edges
 
  // Node-Attributes
  style: MatroschkaStyle
  sizeMin(width: 10, height: 15)
  sizeMax(width: 20, height: 25)
  resizing(horizontal: false, vertical: false, proportional: true)
  
  // Geo-Models
  rectangle {
    style: abgerundeteEckenStyle
    
    textlabel {
      identifier: überschrift
      // ...
    }
    repeating {
      editable: true
      for(each: hatAttribut, as: attribut)
	
      rectangle {
	style: abgerundeteEckenStyle
	
        textfield {
          identifier: attribut.name
	}
        // ...
      }        
    }
  }
}
```
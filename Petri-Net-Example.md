This is an example project of a petri net.

## Concept Editor

![Petri Net Example Concept Editor](https://github.com/Zeta-Project/zeta/blob/dev/api/wiki/petri-net-example-concept-editor.png)

## Shape DSL

```
node placeNode for Place {
    edges { 
        arcPlaceTransition
    }
    style: placeStyle
    sizeMin(width: 200, height: 400)
    sizeMax(width: 200, height: 400)
    resizing(horizontal: false, vertical: false, proportional: false)
    ellipse {
        size(width: 50, height: 50)
        position(x: 0, y: 50)
    }
}

node tokenNode for Token {
    edges {}
    style: tokenStyle
    sizeMin(width: 200, height: 400)
    sizeMax(width: 200, height: 400)
    resizing(horizontal: false, vertical: false, proportional: false)
    ellipse {
        size(width: 10, height: 10)
        position(x: 0, y: 50)
    }
}

node transitionNode for Transition {
    edges {
        arcTransitionPlace
    }
    style: transitionStyle
    sizeMin(width: 200, height: 400)
    sizeMax(width: 200, height: 400)
    resizing(horizontal: false, vertical: false, proportional: false)
    rectangle {
        size(width: 20, height: 50)
        position(x: 0, y: 50)
    }
}

edge arcPlaceTransition for Place.Arc {
    target: Transition
    style: defaultEdge
    placing {
        offset: 20.0
        polygon {
            style: arrow
            point(x: 0, y: 0)
            point(x: 10, y: 5)
            point(x: 7, y: 0)
            point(x: 10, y: -5)
        }
    }
}

edge arcTransitionPlace for Transition.Arc2 {
    target: Place
    style: defaultEdge
    placing {
        offset: 20.0
        polygon {
            style: arrow
            point(x: 0, y: 0)
            point(x: 10, y: 5)
            point(x: 7, y: 0)
            point(x: 10, y: -5)
        }
    }
}
```

## Style DSL

```
style placeStyle {
    description = "Style for place"
    line-color = black
    line-style = dashed
    line-width = 3
    background-color = white
}

style tokenStyle {
    description = "Style for token"
    line-color = black
    line-style = dashed
    line-width = 3
    background-color = black
}

style transitionStyle {
    description = "Style for transition"
    line-color = black
    line-style = dashed
    line-width = 3
    background-color = black
}

style defaultEdge {
    description = "Style for default edge"
    line-width = 1
    line-color = black
}

style arrow {
    description = "Style for arrow"
    line-width = 3
    background-color = black
}
```

## Diagram DSL

```
diagram petriNet {
    palette node {
        placeNode
        transitionNode
        tokenNode
    }
}
```

## Model Instance Editor Examples

### Example 1

![Petri Net Model Instance Editor Example 1](https://github.com/Zeta-Project/zeta/blob/dev/api/wiki/petri-net-example-model-editor-1.png)

### Example 2

![Petri Net Model Instance Editor Example 2](https://github.com/Zeta-Project/zeta/blob/dev/api/wiki/petri-net-example-model-editor-2.png)

### Example 3

![Petri Net Model Instance Editor Example 3](https://github.com/Zeta-Project/zeta/blob/dev/api/wiki/petri-net-example-model-editor-3.png)
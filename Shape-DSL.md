## General
Zeta defines three different textual DSLs to enable a graphical modeling language.

## Shape

The shape is one element in shape DSL and is described with:

`shape <identifier> [style <style>] { [<sizeMin>] [<sizeMax>] [<resizing>] [<geometricFigure>] [<anchors>] }`

The identifier is a string without a whitespace.

Example with all attributes:
(all attributes are described later)
```
shape SimpleLine {
  sizeMin(width:10, height:15)
  sizeMax(width:20, height:25)
  resizing(horizontal: true, vertical: false, proportional: true)
  line {
    point(x:1, y:4)
    point(x:3, y:5)
  }
  anchors {
    position(x:3, y:4)
    position(xoffset:3, y: 10)
    position(predefined:(corner))
  }
}
```

### Attributes

#### point

`point(x: <integer>, y: <integer>)`

`point(x: <integer>, y: <integer>, curveBefore: <integer>, curveAfter: <integer>)`

#### size

`sizeMin(width: <integer>, height: <integer>)`

`sizeMax(width: <integer>, height: <integer>)`

`size(width: <integer>, height: <integer>)`

#### position

Absolute:
`position(x: <integer>, y: <integer>)`

Relative:
`position(xoffset: <integer>, y: <integer>)`

???:
`position(offset: <double>)`

Predefined:
`position(predefined: corner|center|edges)`

#### anchors

`anchors { <position> [...<position>] }`

The position element could be absolute, relative or predefined in this context.

Example with all attributes:
```
anchors {
  position(x:3, y:4)
  position(xoffset:3, y: 10)
  position(predefined:(corner))
}
```

#### resizing

`resizing(horizontal: <boolean>, vertical: <boolean>, proportional: <boolean>)`

#### curve

`curve(width: <integer>, height: <integer>)`

#### align

`align(horizontal: <right|center|left>, vertical: <top|middle|bottom>)`


## Geometric Figures

### Line

A line has two points.

`line [(style: <style>)] { <point> <point> }`

Example with all attributes:
```
line (style: A) {
  point(x:1, y:4)
  point(x:3, y:5)
}
```

### Polyline

A polyline has two or more points.

`polyline [(style: <style>)] { <point> <point> [...<point>] }`

Example with all attributes:
```
polyline (style: A) {
  point(x:1, y:4, curveBefore:1, curveAfter:1)
  point(x:2, y:4, curveBefore:1, curveAfter:1)
  point(x:1, y:6, curveBefore:1, curveAfter:1)
}
```

### Polygon

A polygon must have two or more points (and can contain other elements??).

`polygon [(style: <style>)] { <point> <point> [...<point>] }`

Example with all attributes:
```
polygon (style: A) {
  point(x:1, y:4, curveBefore:1, curveAfter:1)
  point(x:4, y:3, curveBefore:1, curveAfter:1)
  point(x:1, y:2, curveBefore:1, curveAfter:1)
}
```


### Rectangle

The curve attribute gives rounded corners to this rectangle. All corners has the same curve (see curve attribute).

`rectangle [(style: <style>)] { [<position>] <size> [<curve>] [<compartment>] [<geometricFigure>] }`

Example with all attributes:
```
rectangle (style: A) {
  position(x:3, y:4)
  size(width:10, height:15)
  curve(width:3, height:10)
  compartment {
    identifier: id
    layout(fixed)
    spacing: 2
    margin: 4
    stretching(horizontal: true, vertical: false)
    resizing: true
  }
  line {
    point(x:1, y:4)
    point(x:3, y:5)
  }
}
```

### Ellipse

`ellipse [(style: <style>)] { [<position>] <size> [<compartment>] [<geometricFigure>] }`

Example with all attributes:
```
ellipse (style: A) {
  position(x:3, y:4)
  size(width:10, height:15)
  compartment {
    identifier: id
    layout(fixed)
    spacing: 2
    margin: 4
    stretching(horizontal: true, vertical: false)
    resizing: true
  }
  line {
    point(x:1, y:4)
    point(x:3, y:5)
  }
}
```

### Textfield

`textfield [(style: <style>)] { identifier: <string> [<position>] <size> [<align>] }`

Example with all attributes:
```
textfield (style: A) {
  identifier: id
  position(x:3, y:4)
  size(width:10, height:15)
  editable: true
  align(horizontal: right, vertical: middle)
}
```
A non "editable" textfield does not look like a text input but like a label.

## Compartment

`compartment { identifier: <string> [<layout>] [<spacing>] [<margin>] [<stretching>] [<resizing>] }`

Example with all attributes:
```
compartment {
  identifier: id
  layout(fixed)
  spacing: 2
  margin: 4
  stretching(horizontal: true, vertical: false)
  resizing: true
}
```


## Connections
A connection is the second element in shape DSL and is described with:

`connection <identifier> [style <style>] { <connectionType> [...<placing>] }`

The identifier is a string without a whitespace.

The connection type is described with:
`connection-type: freeform|manhattan`

The placing has a position attribute (see attributes) and a geometric figure or a shape element:
`{ <position> <geometricFigure>|<shape> }`

Example with all attributes:
```
connection Aggregation style X {
  placing style A {
    position (offset=1.0)
    polygon {
      point(x=0,y=0)
      point(x=-20,y=10)
      point(x=-40,y=0)
      point(x=-20,y=-10)
    }
  }
}
```
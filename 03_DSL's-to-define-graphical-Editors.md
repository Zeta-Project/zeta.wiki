## General
Zeta defines three different textual DSL to enable a graphical modeling language.
## Style DSL
The Style DSL is used for to present and design elements like CSS.
* A defined Style can inherit from one or more other Styles.
* The attribute "description" is required (can also be an empty string). 
* Colors can be defined as hex-code (#ff0000) or as color-name (red).
### Example with Image
![Style_DSL_Example](https://github.com/Zeta-Project/zeta/blob/master/api/style_dsl_example_wiki.png)
```
style corperateStyle {
  background-color = red
  line-color = blue
  line-width = 4
  line-style = dash
  font-name = Arial
  font-color = white
  font-size = 16
  font-italic = false
  font-bold = false
}
```
### Example with all defined Elements
```
style X extends Y {
  description = "Style for a connection between an interface and its implementing class"
  transparency = 1.0
  background-color = #ffffff
  line-color = black
  line-style = dash
  line-width = 1
  font-color = black
  font-name = Helvetica
  font-size = 20
  font-bold = true
  font-italic = true
  gradient-orientation = vertical
  gradient-area-color = black
  gradient-area-offset = 2.0
}
```
## Shape DSL
## Diagram DSL
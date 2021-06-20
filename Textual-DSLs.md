The basic structure is given by the DSLs which were defined specifically for the creation of graphical DSLs.

1. **[Style](https://github.com/Zeta-Project/zeta/wiki/Style-DSL)** - The style language provides the functionality for defining different representations (layouts or design features) for elements. This could be seen similar to cascading style sheets (CSS).
2. **[Shape](https://github.com/Zeta-Project/zeta/wiki/Shape-DSL)** - The Shape language is needed for the definition of forms of any complexity. This DSL offers different basic forms such as for example, rectangles, ellipses and polygons in any width and depth. An element can be biuld from any number and combination from the existing basic forms.
3. **[Diagram](https://github.com/Zeta-Project/zeta/wiki/Diagram-DSL)** - The Diagram language is the base DSL, which is sufficient for very simple domain-specific graphical editors. It defines the mapping of simple shapes, styles, and the behavior of elements to meta-model classes.

Graphical DSL:  
**[Concept](https://github.com/Zeta-Project/zeta/wiki/Concept-DSL)** - The graphical DSL is also called Meta Model. With this DSL the underlying data structure for the later model instance can be defined.

![DSL](https://github.com/Zeta-Project/zeta/blob/dev/api/wiki/dsls.PNG)
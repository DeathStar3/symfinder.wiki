symfinder outputs two JSON files that are used for the visualization:
- one is used to build the D3.js graph,
- one is used to display metrics about the analyzed project.

## Graph description file

This JSON file has the following structure:

```json
{
  "nodes": [
    {
      "name": "org.argouml.uml.diagram.ui.FigNodeModelElement",
      "types": [
        "CLASS", "ABSTRACT", "STRATEGY", "DECORATOR", "VP", "METHOD_LEVEL_VP", "VARIANT"
      ],
      "methodVPs": 2,
      "methodVariants": 5,
      "constructorVPs": 1,
      "constructorVariants": 3,
      "classVariants": 18
    },...
  ],
  "links": [
    {
      "type": "EXTENDS",
      "source": "org.argouml.uml.diagram.ui.FigNodeModelElement",
      "target": "org.argouml.uml.diagram.use_case.ui.FigActor"
    },...
  ]
}
```
Each node in the `nodes`  list corresponds to a node of the graph and represents a class of the analyzed project. Nodes have several properties:
- `name`: the full name of the class represented by the node
- `types`: a list of labels defining properties of the node
	- `CLASS`: the node represents a class
	- `INTERFACE`:  the node represents an interface
	- `ABSTRACT`: the node is represents an abstract class. If `ABSTRACT` is present, `CLASS` is present too.
	- `VP`: the class/interface is a variation point (_vp_)
	- `VARIANT`:the class/interface is a variant
	- `METHOD_LEVEL_VP`: the class/interface contains method level _vp_-s
	- `DECORATOR`, `FACTORY`, `STRATEGY`, `TEMPLATE`: the class/interface is used in one of these design patterns
- `methodVPs`: number of overloaded methods
- `methodVariants`: number of method overloads
- `constructorVPs`: number of overloaded constructors (can be `0` or `1`)
- `constructorVariants`: number of constructor overloads
- `classVariants`: number of variants at class level, being:
	- the number of subclasses if the node is a class, 
	- the number of implementations if the node is an interface.


Each link in the `links` list corresponds to a vertex of the graph and represents an inheritance or interface/implementation relationship. Links have several properties:
- `type`: nature of the relationship
	- `EXTENDS`: inheritance relationship
	- `IMPLEMENTS`: interface/implementation relationship
- `source`: superclass or interface
- `target`: subclass or implementation

## Metrics description file

This JSON file has the following structure:

```json
{
	"methodsVPs": 361,
	"constructorsVPs": 270,
	"methodLevelVPs": 631,
	"classLevelVPs": 458,
	"VPs": 1089,
	"methodsVariants": 829,
	"constructorsVariants": 722,
	"methodLevelVariants": 1551,
	"classLevelVariants": 1253,
	"variants": 2804
}
```

- `methodsVPs`: total number of overloaded methods.
- `constructorsVPs`: total number of overloaded constructors.
- `methodLevelVPs`: total number of _vp_-s at method level, corresponds to the sum of `methodsVPs` and `constructorsVPs` metrics.
- `classLevelVPs`: total number of _vp_-s at class level. Each interface, abstract class or extended class is considered as a class level _vp_.
- `VPs`: total number of _vp_-s, corresponds to the sum of the `methodLevelVPs` and `classLevelVPs` metrics.
- `methodsVariants`: total number of methods overloads.
- `constructorsVariants`: total number of constructors overloads.
- `methodLevelVariants`: total number of variants at method level, corresponds to the sum of `methodsVariants` and `constructorsVariants` metrics.
- `classLevelVariants`: total number of variants at class level. Each class extending another class or implementing an interface is considered as a class level variant.
- `variants`: total number of variants, corresponds to the sum of the `methodLevelVariants` and `classLevelVariants` metrics.

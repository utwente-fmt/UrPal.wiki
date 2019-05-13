UrPal is is a Gradle project. It consists of two subprojects: a parser and a plugin. The parser project resides in a different repository: [uppaal-ecore-parser](https://github.com/ramononis/uppaal-ecore-parser) which consists of the parser itself, and the UppaalEMF project containing the Uppaal meta-model:

```
UrPal/  
├── parser/  
│   ├── nl.utwente.ewi.fmt.uppaalsmc.parser/ (Eclipse EMF project)  
│   └── UppaalEMF/ (collection of EMF projects)  
└── plugin/ (Uppaal plugin  
```


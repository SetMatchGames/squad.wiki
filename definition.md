# definition
Version: ***Pre-alpha***

Datatype in the Javascript implementation of the Squad SDK.
Representation of a Rust `enum` used in the metastore:
```
{ 
  Game: {
    name: "STRING",
    type_: "STRING",
    data: "STRING"
  }
}
```
OR
```
{
  Component: {
    name: "STRING",
    type_: "STRING",
    data: "STRING"
  }
}
```
OR
```
{
  Format: {
    name: "STRING",
    components: array of valid component addresses
  }
}
```
See the [[address]] type.
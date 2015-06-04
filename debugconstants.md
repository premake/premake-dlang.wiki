Adds [debug identifier](http://dlang.org/version.html#debug) declarations to a project.

```lua
debugconstants { "identifiers" }
```

### Parameters ###

`identifiers` specifies a list of debug identifiers to be defined.

### Applies To ###

Solutions, projects, and configurations.

### Examples ###

Define two new debug identifiers in the current project.

```lua
debugconstants { "DebugOptimised", "StrictErrorChecks" }
```

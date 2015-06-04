Adds [version](http://dlang.org/version.html#version) declarations to a project.

```lua
versionconstants { "versions" }
```

### Parameters ###

`versions` specifies a list of versions to be defined.

### Applies To ###

Solutions, projects, and configurations.

### Examples ###

Define two new versions in the current project.

```lua
versionconstants { "UseFeature", "DisableSomething" }
```

These are just random notes

### todo
remember to : move custom images from core to opendatarise extension
remember about the bundle = false I set in core controller.js

### Project metadata

_theProject_ variable holds everything about the project.

_theProject.id_ : number
_theProject.overlayModels_ = todo
_metadata.customMetadata_ = Created by java, never used in the program

from [here](https://github.com/OpenRefine/OpenRefine/wiki/Server-Side-Architecture#changes-history-processes-and-operations) 
> Changes to a project's metadata (e.g., name) are not tracked. Only changes to the project's data are tracked. 

Hope this is the same for Java and Javascript object.

in project.js:

```
Refine.reinitializeProjectData = function(f, fError) {
  $.getJSON(
    "command/core/get-project-metadata?" + $.param({ project: theProject.id }), null,
    function(data) {
      if (data.status == 'error') {
        alert(data.message);
        if (fError) {
          fError();
        }
      } else {
        theProject.metadata = data;
        $.getJSON(
          "command/core/get-models?" + $.param({ project: theProject.id }), null,
          function(data) {
            for (var n in data) {
              if (data.hasOwnProperty(n)) {
                theProject[n] = data[n];
              }
            }
            f();
          },
          'json'
        );
      }
    },
    'json'
  );
};

```

### Action areas
Action areas are the zones for the labels when importing a project

```
Refine.actionAreas.push({
  id: "import-project",
  label: "Import Project",
  uiClass: Refine.ImportProjectUI
});
```

### Events in Refine.postProcess

Asterisks are events, minuses are refine functions

there are also: onPending, onError 

```
* onDone
- reinitializeProjectData
- DataTableView.update
- BrowsingEngine.update
* onFinallyDone
```

when history changes everything gets updated
OpenRefine Technical Notes
================

[XML Import](Refine Tech Notes#xml-import)

[Encoding detection](Refine Tech Notes#xml-import)

[GUI](Refine Tech Notes#gui)

[Debugging and Patching](Refine Tech Notes#debugging-and-patching)

___


Refine architecture is described in its own [Refine Architecture](Refine Architecture) page.

XML Import
--------------
We will take as reference the file

[Bollettino meteorologico locale (di Valle)/Bollettino meteorologico locale per l'Alta Valsugana in formato XML](http://www.meteotrentino.it/bollettini/today/locali/Locali_T0409_it.xml)

because it contains tag attributes.

Loading this file into OpenRefine we note fields are parsed into the following table:

<pre>


<previsione>
	<luogo quota="458">Pergine Valsugana (Convento)</luogo>
	<giorno iddata="21/04/2013">
		<porzionegiorno>Pomeriggio</porzionegiorno>
		<ventovel>Moderato</ventovel>
		<ventodir>variabile</ventodir>
		<temperaturaminima unit="gC"/>
		<temperaturamassima unit="gC">13</temperaturamassima>
<icona>http://www.meteotrentino.it/bollettini/today/icometeo/ico2_0_0.png</icona>
		<probprec>media</probprec>
		<quotaneve>2000</quotaneve>
	</giorno>

</pre>


is parsed as (first columns)

| previsione    | previsione - giorno |  previsione - giorno - iddata | previsione - giorno - icona |

When selecting the global previsione node in the preprocess step, "previsione" columns and "previsione - giorno" columns remain empty. There are also many empty rows.


Encoding detection
----------------------

2.6, d1ce123:  According to [Avian's Blog](http://www.tablix.org/~avian/blog/archives/2011/04/google_refine_tips/), when loading data from a CSV file 
>Refine autodetects its encoding. However it seems to only look at the first few rows. So in the common case 
>where the majority of rows are ASCII it is quite likely all the detection code sees is 7 bit ASCII. In that 
>case it falls back to ISO 8859-1 and will garble, say UTF-8 encoded, strings further down. Right now it is 
>impossible to force an encoding, but by inserting a properly encoded non-ASCII character in the header row 
>you can give the detection logic something to work on. I usually just prepend "ČŽŠ" to a file and it worked 
>so far.

I wonder if this is just for CSVs or also XMLs.

GUI
------------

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

Debugging and Patching
--------------------------------------

Each patch to refine lives in its own branch. OpenDataRise has a 'view' of Refine consisting of all patches to Refine in [[odr-buffer branch| https://github.com/opendatatrentino/OpenDataRise/tree/odr-buffer]]

Some useful commands while debugging original Refine:

```
"%ANT_HOME%\bin\ant.bat" -f build.xml server_test

dav.bat /x refine.context_path=/bla
```
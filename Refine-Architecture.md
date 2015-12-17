![Refine diagrams](https://github.com/opendatatrentino/OpenDataRise/wiki/images/refine-diagrams.png)

[Servlet](Refine Architecture#servlet)

[Multithreading](Refine Architecture#multithreading)

[Commands](Refine Architecture#commands)


[Faceted browsing](Refine Architecture#faceted-browsing)

[Project creation](Refine Architecture#project-creation)

[Extensions](Refine Architecture#extensions)

[Logging](Refine Architecture#logging)

[Data types](Refine Architecture#data-types)

[Data model](Refine Architecture#data-model)

[Other](Refine Architecture#other)

_______

### Servlet
* The servlet com.google.refine.RefineServlet manages the interaction between the client-side of the application (web interface) and the server-side
* The RefineServlet is not actually a simple servlet because it extends the Butterfly servlet main class (source in src of libraries)
* Each action performed by the UI corresponds to a specific URL and the URL is mapped to a command
* The mapping between URL actions and commands is contained into the commands  Map<String, Command> inside the RefineServlet class. This map is filled by the main\webapp\modules\core\MOD-INF\controller.js  ( where ??  when ??)
* Each command is a normal class which looks like a servlet, without actually being a servlet. It has some methods: doGet, doPost that process the input from the servlet and write the output directly in an HttpResponse
* The RefineServlet passes HttpServletRequest and HttpServletResponse to the respective command methods (doGet for a GET request, doPost for a POST request)


### Multithreading

* Multiple tabs of OpenRefine can be opened simultaneously. Each tab can show a different project
* Each project is opened in a page with an url address indicating the project id, like http://localhost:3333/project?project=1383769503667
* Running a long operation like reconciling shows a yellow progress message in the upper part of the screen. When many tabs show the same project and an operation is in progress the progress message appears and is updated in both tabs 
* While a long running operation is in progress, it is still possible to use the UI but operations that modify the project are scheduled and shown as such in the progress message
    * still it is possible to use facets and updates are realtime

#### Processes

* Both LongRunningProcess and QuickHistoryEntryProcess are in package com.google.refine.process and extend the abstract class com.google.refine.process.Process
* Processes are managed by the com.google.refine.process.ProcessManager. An instance of ProcessManager is present in each project. projectInstance.ProcessManager.queueProcess is called by the method Command.performProcessAndRespond which is used in most of the command classes. This method is responsible to queue processes and run them when the current running process have finished
* Operations are directly connected with Processes. Operations which requires a long time to be performed are “incapsulated” into a LongRunningProcess. We've found only two operations which require LongRunningProcess: ColumnAdditionByFetchingURLsOperation, ReconOperation. ExtendDataOperation (used by Freebase extension)
* short operations are executed into QuickHistoryEntryProcess 

### Commands
* The basic Command class is the abstract class com.google.refine.commands.Command.  Commands are stateless and use only static methods
*  There are few methods in class  com.google.refine.commands.Command used to write the Response: performProcessAndRespond, respond (with a string as input and with or without a specific HTTP status code), respondJSON (to write a JSon as output), respondException and respondWithErrorPage
* The Command abstract class provides a method called getProject which retrieves a project from an HTTPRequest, this method parses the request searching the “project” parameter, parses it as a long and then tries to retrieve the project object by calling: ProjectManager.singleton.getProject(id)
* Each command extends the abstract class com.google.refine.commands.Command and many commands implement their own way to write the response (without using the standard ways provided by the com.google.refine.commands.Command abstract class)
* A lot of commands parse the request and then call Operation objects. These operations extends the abstract class com.google.refine.model.AbstractOperation

### Faceted browsing
* the reconciliation progress bar in the column header is relative to all rows, not only the ones selected by the facets
* Export is done only with the rows currently selected by the facets
* Facets are updated when other facets change (that is, when the db view is changed), but they are not changed when cells are edited (!)
* Counts in _ListFacet_ are made putting strings of objects to count as keys in a map with  _StringUtils.toString()_. Unfortunately, filtering of rows done in _ExpressionEqualRowFilter_ uses standard Java _.equals_ method instead, except for Number instances which are casted to Double before comparison. This can cause mismatches in counts and actual filtered rows. To add to the confusion GREL equality with _==_ uses only Java _.equals_.

#### Precomputes

They are set in:

|Where                          |   key                                     |
|-------------------------------|-------------------------------------------|
|ScatterPlotFacet               |   numeric-bin:                            |
|TimeRangeFacet                 |   time-bin:row-based:, time-bin:row-based:|
|GetColumnsInfoCommand.java     |   numeric-bin:                            |
|expr\functions\FacetCount.java |   nominal-bin:                            |

Many references to precompute stuff are in Column.java

CellChange, MassCellChange, ReconChange all call column.clearPrecomputes(); in apply(...) and revert(...) methods. Calls in MassCellChange, ReconChange are synchronized, while calls in CellChange are not. 


### Project creation

* To create a new project there are two ways. One is a “legacy way” and uses the com.google.refine.commands.project.CreateProjectCommand class. The GUI uses instead another command class called com.google.refine.commands.importing.ImportingControllerCommand

* To create a new project in the new manner a specific request to com.google.refine.commands.importing.CreateImportingJobCommand is sent in order to get a JobId. The JobId is a sort of “token” to pass to the next com.google.refine.commands.importing.ImportingControllerCommand.

* For all the next operations the ImportingControllerCommand is called. In the POST body the options and the content are passed. For each call in URL some parameters are passed:
	* The JobID;
	* The controller you want to call, in order to identify what Importing class to use. These classes should implement com.google.refine.importing.ImportingController. I saw DefaultImportingController only;
	* The subCommand you want to call. This parameter is specific of DefaultImportingController and is parsed internally from it.

* The request is passed to the DefaultImportingController and the “subcommand” http parameter is analyzed. 
	* The first subcommand used is “load-raw-data”. In the BODY a form-data content is required. This could be a file stream or the URL (or the position) of the importing file.
	* When the user select (or changes) the importing format (or check some options) the ImportingControllerCommand is called passing the “update-format-and-options” subcommand and the proper jobId in URL. Format and options are passed in POST body as a JSON object. This step is optional, since you can specify format and option at the next step.
	* Finally the "create-project" subCommand is passed to the ImportingControllerCommand in order to create the project. In the request you must send confirmation about format and options. If the operation ends correctly you will receive the ProjectID as output.

* In order to monitor the status from a call to another you can call the com.google.refine.commands.importing.GetImportingJobStatusCommand.

The mapping between command names to call from URL and command class names and mapping between controller names and controller class name is registered from the controller.js and so can be found into the \main\webapp\modules\core\MOD-INF\controller.js. Also take a look into the controller.js of the extensions to see if there are other commands or controller defined.

Extensions
----------

The operation of creating and deploying an extension is well documented on the OpenRefine Wiki both for server-side and client-side extensions.
An useful read is the description of the Sample Extension, the extension that should be used as basis for all the other extensions. You can find it [here](https://github.com/OpenRefine/OpenRefine/wiki/Sample-Extension) . 

An important note about extensions is that they could be automatically deployed on Refine but they must be compiled. To create extensions which compile with the Refine project you must create a build.xml inside that with both the "build" and the "clean" Ant target. In addition you have to add your extension on the build.xml which is present in the "extensions" folder.

To understand better how to register a command or an importer or an operation into the controller.js you could see the [this page (server side)](https://github.com/OpenRefine/OpenRefine/wiki/Extension-Points).

Finally a quick look on how to write an extension could be found [here](https://github.com/OpenRefine/OpenRefine/wiki/Write-An-Extension)


History
---------------

There is timer Refineservlet for autosaving, todo check better

```
// timer for periodically saving projects
static private Timer _timer = new Timer("autosave");

```

Logging
---------------

There are 2 log4j.properties files in _main_ and _server_ _src_. During build they are copied to _classes_ folder. If I remove the file in server Refine doesn't complete initiliaziation, while if I remove only the file in main Refine runs fine (but it doesn't build). Probably the file in main is not even loaded at runtime. 

Data types
----------------

According to class [ExpressionUtils](https://github.com/opendatatrentino/OpenDataRise/blob/master/main/src/com/google/refine/expr/ExpressionUtils.java), there are 
* null - in Refine null is equivalent to "", which is bad. See https://github.com/OpenRefine/OpenRefine/issues/820
* text - internally a String
* boolean - internally a Boolean
* number - generally a Double. According to the function ExpressionUtils.isStorable, any descendant of Number can be put in a Cell. Mostly you will find Double and Long, I.e. Function subclasses like Round can return Long in _call_ method. In Cell.write Double and Float are written with the normal JSONwriter and serialized with a toString() whn they are NaN or infinite
* date - internally a Date, but Calendar is also supported
* array - in Refine you cannot store an array in a cell, yet functions can return arrays. If arrays are put in a cell an error can be optionally displayed. Notice by default on error cell is not changed and you see the previous value.

Data model
--------------------

* Cells are contained in _Project.rows_, which is a _public final List<Row>_ . It's actually an _ArrayList<Row>_
* Each _Row_ contains a _public final List<Cell> cells_ field. It's actually an _ArrayList<Cell>_

#### nulls

* Cells themselves can be set to null, not the value they contain. Cells _may_ be set to null 
    * during CSV import by checking "store blank cells as nulls" option for CSV
    * during XML import because they are supposed to belong to the same node group. If we have a null cell, the user should suppose its value is the same of the first cell above which contains a non-null value. But this is just a visual aid, because this does not influence the way Refine deals with data. For Refine nulls are just nulls except when passing to the [record model](https://github.com/opendatatrentino/OpenDataRise/wiki/Refine%20Architecture#wiki-record-model)
    * by clicking Edit cells -> Common transformations -> Blank out cells.    

* Column headers are stored in the ColumnModel. When a column is deleted, usually the header is deleted first and then corresponding cells in the column are set to _null_. In some tests column headers are not created at all. Cells are never actually removed, just set to null.

There are some problems related to null cells, see [this issue](https://github.com/OpenRefine/OpenRefine/issues/820).

#### Columns

* Column names in Refine must be unique
* Refine has originalName field to keep track of original CSV name. If there are 2 columns with the same name (say foo) in the input dataset they get renamed  foo and foo2.

#### Column Groups

From [the mailing list](https://groups.google.com/forum/#!topic/openrefine/Puezvtlx_90), Tom morris answers: 

>The structured column groups that are created during a JSON or XML import aren't really used for anything other than visual decoration and they're pretty fragile.  Pretty much any type of column operation will cause them to disappear.

Jeez...

#### Record model

There are two views of data, the row model and the record model. [Record model](http://googlerefine.blogspot.it/2012/03/difference-between-record-and-row.html) takes rows that have a null value in the first column and visually make them share the same id of the first row that has a value different than null. Exporting does not fill null values with upper rows values, though.

#### Serialization

Serialization is done with JSON.org library plus sometimes Jackson (see i.e. [Cell.loadStreaming(JsonParser jp, Pool pool](https://github.com/OpenRefine/OpenRefine/blob/master/main/src/com/google/refine/model/Cell.java) ).

Other
----------
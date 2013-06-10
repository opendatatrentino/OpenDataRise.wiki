OpenRefine Technical Notes
================

[Client/Server Architecture](RefineTechNotes#clientserver-architecture)

[Importing / Create project process](RefineTechNotes#importing--create-project-process)

[Possibly useful commands](RefineTechNotes#possibly-useful-commands)

[Interesting plugins](RefineTechNotes#interesting-plugins)

[OpenRefine Shortcomings](RefineTechNotes#openrefine-shortcomings)

[XML Import](RefineTechNotes#xml-import)

[Extensions](RefineTechNotes#extensions)
___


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


Possibly useful commands
--------------------------
POST /command/core/guess-types-of-column 


Interesting plugins 
-------------------------

**Digitaliser**: Google Refine [extension](https://github.com/OpenRefine/Digitaliser-Google-Refine-extension) for publishing Digitaliser.dk metadata in ADMS format, last updated in 2012:

**Helmut**: [simplified reconciliation service](https://github.com/OpenRefine/helmut). Probably useless for us, still can help to understand how to perform reconciliation. Last changed in 2012.


OpenRefine Shortcomings
--------------------------

todo put affected refine versions

* It's not possible to resize columns
* creating project from Ricette trentine, column names are misaligned with column bodies
* Tried exporting in various formats a file semantified with Named-entity recognition plugin by FreeYourMetaData and using Zemanta service, in all the exported files links of found named entites were not preserved, they were only strings. RDF tutrle format didn't have anything except prefixes, but I didn't set the skeleton before 

##### Reconciliation

In general, I think we should remove QA and "By judgement" stuff now. 

In column header->Reconcile:

* Start reconciling... panel
  * allows to delete services. We should disable this "feature"
  * Clicking on a service opens a 'Working...' panel that hangs UI. Not good.
  * In the same panel there are also buttons to "Add standard service" and "Add named sevice". Maybe we should remove them and put them in a separate config panel, or group them under something like "Add service.."
* Facets: better to delete "By judgement"
* QA Facets: delete 
* Actions
  * turn _topic_ to _entity_
  * remove "Discard reconciliation judgement"
* Copy reconciliation data...
  * seems to be just for judgments stuff, better to delete item for now

#### Encoding detection
2.6, d1ce123:  According to [Avian's Blog](http://www.tablix.org/~avian/blog/archives/2011/04/google_refine_tips/), when loading data from a CSV file 
>Refine autodetects its encoding. However it seems to only look at the first few rows. So in the common case 
>where the majority of rows are ASCII it is quite likely all the detection code sees is 7 bit ASCII. In that 
>case it falls back to ISO 8859-1 and will garble, say UTF-8 encoded, strings further down. Right now it is 
>impossible to force an encoding, but by inserting a properly encoded non-ASCII character in the header row 
>you can give the detection logic something to work on. I usually just prepend "ČŽŠ" to a file and it worked 
>so far.

I wonder if this is just for CSVs or also XMLs.

Client/Server Architecture
--------------------------
* Multiple tabs of OpenRefine can be opened simultaneously. Each tab can show a different project.
* Each project is opened in a page with an url address indicating the project id, like http://localhost:3333/project?project=1383769503667
* Running a long operation like reconciling shows a yellow progress message in the upper part of the screen. When many tabs show the same project and an operation is in progress the progress message appears and is updated in both tabs 
* While a long running operation is in progress, it is still possible to use the UI but operations that modify the project are scheduled and shown as such in the progress message.
    * still it is possible to use facets and updates are realtime
* The servlet com.google.refine.RefineServlet manages the interaction between the client-side of the application (web interface) and the server-side;
* The RefineServlet is not actually a simple servlet because it extends the Butterfly servlet main class (source in src of libraries);
* Each action performed by the UI corresponds to a specific URL and the URL is mapped to a command. 
* The mapping between URL actions and commands is contained into the Map<String, Command> commands into the RefineServlet class. This map is filled by the main\webapp\modules\core\MOD-INF\controller.js  ( where ??  when ??)
* Each command is a “masquerade” servlet. It is not actually a servlet, it’s a normal class whit some methods: doGet, doPost which processes the input from the servlet and write the output directly on HttpResponse;
* The RefineServlet passes HttpServletRequest and HttpServletResponse to the respective command methods (doGet for a GET request, doPost for a POST request);
* The basic Command class is the abstract class com.google.refine.commands.Command.  Commands are stateless and use only static methods
*  There are few methods in class  com.google.refine.commands.Command used to write the Response: performProcessAndRespond, respond (with a string as input and with or without a specific HTTP status code), respondJSON (to write a JSon as output), respondException and respondWithErrorPage;
* The Command abstract class provide a method called getProject which retrieves a project from an HTTPRequest, this method parse the request searching the “project” parameter, parse it as a long and then try to retrieve the project object by calling: ProjectManager.singleton.getProject(id).
* Each command extends the abstract class com.google.refine.commands.Command and many commands implement their own way to write the response (without using standard ways provided by the com.google.refine.commands.Command abstract class);
* A lot of commands parse the request and then calls Operation objects. These objects extends the abstract class com.google.refine.model.AbstractOperation.
* Operations are directly connected with Processes. Operations which requires a long time to be performed are “incapsulated” into LongRunningProcess. I've found only two operations which requires LongRunningProcess: ColumnAdditionByFetchingURLsOperation and ReconOperation. 
* short operations are executed into QuickHistoryEntryProcess;
* Both LongRunningProcess and QuickHistoryEntryProcess are in package com.google.refine.process) and extend the abstract class com.google.refine.process.Process;
* Processes are managed by the com.google.refine.process.ProcessManager. An instance of ProcessManager is present in each project. projectInstance.ProcessManager.queueProcess is called by the method Command.performProcessAndRespond which is used in most of the command classes. This method is responsible to queue processes and run them when the current running process have finished.
* To create a new project there are two ways used. One is a “legacy way” and uses the com.google.refine.commands.project.CreateProjectCommand class. The way used by the GUI uses another command class called com.google.refine.commands.importing.ImportingControllerCommand


Importing / Create project process
----------

* First of all to create a new project in the new manner a specific request to com.google.refine.commands.importing.CreateImportingJobCommand is sent in order to get a JobId. The JobId is a sort of “token” to pass to the next com.google.refine.commands.importing.ImportingControllerCommand.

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

The operation of create and deploy an extension is well documented on the OpenRefine Wiki both for server-side and client-side extensions.
An useful read is the description of the Sample Exsention, the extension that should be used as basis for all the other extension. You can find it [here](https://github.com/OpenRefine/OpenRefine/wiki/Sample-Extension) . 

An important note about extensions is that they could be automatically deployed on Refine but they must be compiled. To create extensions which compile with the Refine project you must create a build.xml inside that with both the "build" and the "clean" Ant target. In addition you have to add your extension on the build.xml which is present in the "extensions" folder.

To understand better how to register a command or an importer or an operation into the controller.js you could see the [this page (server side)](https://github.com/OpenRefine/OpenRefine/wiki/Extension-Points).

Finally a quick look on how to write an extension could be found [here](https://github.com/OpenRefine/OpenRefine/wiki/Write-An-Extension)

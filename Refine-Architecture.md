![Refine diagrams](https://github.com/opendatatrentino/OpenDataRise/wiki/images/refine-diagrams.png)

[Servlet](Refine Architecture#servlet)

[Multithreading](Refine Architecture#multithreading)

[Commands](Refine Architecture#commands)

[Faceted browsing](Refine Architecture#faceted-browsing)

[Project creation](Refine Architecture#project-creation)

[Various](Refine Architecture#various)



_______

### Servlet
* The servlet com.google.refine.RefineServlet manages the interaction between the client-side of the application (web interface) and the server-side;
* The RefineServlet is not actually a simple servlet because it extends the Butterfly servlet main class (source in src of libraries);
* Each action performed by the UI corresponds to a specific URL and the URL is mapped to a command. 
* The mapping between URL actions and commands is contained into the Map<String, Command> commands into the RefineServlet class. This map is filled by the main\webapp\modules\core\MOD-INF\controller.js  ( where ??  when ??)
* Each command is a “masquerade” servlet. It is not actually a servlet, it’s a normal class with some methods: doGet, doPost which processes the input from the servlet and write the output directly on HttpResponse;
* The RefineServlet passes HttpServletRequest and HttpServletResponse to the respective command methods (doGet for a GET request, doPost for a POST request);


### Multithreading

* Multiple tabs of OpenRefine can be opened simultaneously. Each tab can show a different project.
* Each project is opened in a page with an url address indicating the project id, like http://localhost:3333/project?project=1383769503667
* Running a long operation like reconciling shows a yellow progress message in the upper part of the screen. When many tabs show the same project and an operation is in progress the progress message appears and is updated in both tabs 
* While a long running operation is in progress, it is still possible to use the UI but operations that modify the project are scheduled and shown as such in the progress message.
    * still it is possible to use facets and updates are realtime

#### Processes

* Both LongRunningProcess and QuickHistoryEntryProcess are in package com.google.refine.process and extend the abstract class com.google.refine.process.Process;
* Processes are managed by the com.google.refine.process.ProcessManager. An instance of ProcessManager is present in each project. projectInstance.ProcessManager.queueProcess is called by the method Command.performProcessAndRespond which is used in most of the command classes. This method is responsible to queue processes and run them when the current running process have finished.
* Operations are directly connected with Processes. Operations which requires a long time to be performed are “incapsulated” into LongRunningProcess. I've found only two operations which require LongRunningProcess: ColumnAdditionByFetchingURLsOperation, ReconOperation. ExtendDataOperation (used by Freebase extension). 
* short operations are executed into QuickHistoryEntryProcess 

### Commands
* The basic Command class is the abstract class com.google.refine.commands.Command.  Commands are stateless and use only static methods
*  There are few methods in class  com.google.refine.commands.Command used to write the Response: performProcessAndRespond, respond (with a string as input and with or without a specific HTTP status code), respondJSON (to write a JSon as output), respondException and respondWithErrorPage;
* The Command abstract class provide a method called getProject which retrieves a project from an HTTPRequest, this method parse the request searching the “project” parameter, parse it as a long and then try to retrieve the project object by calling: ProjectManager.singleton.getProject(id).
* Each command extends the abstract class com.google.refine.commands.Command and many commands implement their own way to write the response (without using standard ways provided by the com.google.refine.commands.Command abstract class);
* A lot of commands parse the request and then calls Operation objects. These objects extends the abstract class com.google.refine.model.AbstractOperation.

### Faceted browsing
* Reconciliation bar is relative to all datasets, not only the ones selected by the facets
* Export is done only with rows currently selected by the facets

### Project creation

* To create a new project there are two ways. One is a “legacy way” and uses the com.google.refine.commands.project.CreateProjectCommand class. The GUI uses instead another command class called com.google.refine.commands.importing.ImportingControllerCommand

### Various

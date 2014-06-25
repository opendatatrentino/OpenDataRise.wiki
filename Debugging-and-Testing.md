[Debugging](Debugging and Testing#debugging)

[Testing the server](Debugging and Testing#testing-the-server)

[Testing the UI](Debugging and Testing#testing-the-ui)

[Datasets](Debugging and Testing#datasets)

### Debugging

For fast iterative development, a jetty server maven plugin is provided (to be used instead of the tomcat plugin). To run jetty, from _/odrweb_ directory, type:

```
mvnDebug jetty:run
```

Console should show something like

```
Preparing to Execute Maven in Debug Mode
Listening for transport dt_socket at address: 8000
```

In order for the server to really start, it is necessary to attach a debugger to it. This can be done in Netbeans 8.0 with _Debug -> Attach Debugger_ configured as in the picture:

[[images/netbeans-debugger.png|width=400px |align=center]]

Once the debugger gets attached, jetty will run an instance of ODR available at _http://localhost:4444/odrweb_

NOTE: Some Netbeans bug prevents Netbeans _Debug project_ action from working, so attaching the debugger is the only option for now.

Since Jetty directly uses files and classes present in their original location, no rebuild is necessary upon Javascript or Java file changes. With the debugger attached it is even possible to modify code in Java methods and hit _Apply code changes_ button (see picture) to recompile and hot reload class without need to restart the server. Only existing methods can be modified though, so it is not possible to add new ones.

[[images/netbeans-apply-code-changes.png|width=400px |align=center]]

TODO find way to set runmode during build

### Testing the server

OpenDataRise tests are in _/odrweb_ module. They are divided in regular tests and integration tests which end with "ITCase.java".

Tests are written with the TestNG testing framework, which is fully compatible with Maven. To run regular tests:

```

mvn test

```

Integration tests are run with 

```

mvn integration-test

```

or in Netbeans by right clicking on _odrweb_ module-> Custom-> Test integration


### Testing the UI

To quickly reach a step for _Impianti di risalita_ dataset, run server in _debug_ mode (not _debug integration_ mode!) and type in javascript console: 

```
Odr.debug.reachImpiantiDiRisalitaStep(X)
```
putting a number from 2 to 7 for X.

Then go to Open project-> select the first project you see. Project in the status at the beginning of the desired step X should appear.


  
### Datasets

For testing we will concentrate on the following datasets:


* Synthetic dataset of 4 rows like the one used in the mockups
* Dataset of [certified products](http://dati.trentino.it/dataset/prodotti-certificati/resource/fe507a10-4c49-4b18-8bf6-6705198cfd42)
* Dataset of [Impianti di risalita](http://dati.trentino.it/dataset/impianti-di-risalita-vivifiemme-2013)

##### Other interesting datasets:

[Organizzazioni certificate family audit](http://dati.trentino.it/dataset/organizzazioni-certificate-family-audit)

Has many column types, including geographical coordinates




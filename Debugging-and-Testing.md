[Testing the server](Debugging and Testing#testing-the-server)

[Debugging](Debugging and Testing#debugging)

[Configuration](Debugging and Testing#configuration)

[Datasets](Debugging and Testing#datasets)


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

#### Debugging test datasets

##### Running Java operations for Impianti di risalita

To quickly reach a step for _Impianti di risalita_ dataset, run server in _debug_ mode (not _debug integration_ mode!) and type in the browser javascript console: 

```
Odr.debug.reachImpiantiDiRisalitaStep(X)

```

putting a number from 2 to 6 for X. You will be then automatically redirected to a new project page at desired step.

#### Mass disambiguation

During testing, for long text user might be required to manually disambiguate lots of tags. This handy command, to be typed in the browser javascript console, disambiguates everything at once: 

```
Odr.debug.massDisambiguate()
```

##### Running operations extracted from history

This function in the browser allows to access history as JSON object:

```
ui.historyPanel._data
```

TODO write how to call apply history with json object

### Configuration 

ODR should work out of the box (or out of git), provided you first copy all files from _/conf-template_ to _/conf_. So there should be no necessity of configuration for testing, debugging or running in any mode. todo put here mention to public services we offer. However, to develop ODR or configure the deployed WAR you will need to be aware of/tweak the following files:

```
odrapp/
  - conf
  - conf-template
      |- debug
           |- jetty-override-web.xml 
      |- test
           |- jetty-override-web.xml 
      |- deploy      
      |- logback.xml
            
  - odrweb
       |- src
           |- main
               |- resources
                      |- META-INF
                            |- sweb-webapi-model.properties
           |- java
                |- webapp
                     |-META-INF
                          |- context.xml
                     |- WEB-INF
                           |- web.xml
```

#### Webapp parameters

Most of the parameters of ODR along with their description and default values can be found in _web.xml_, which is versioned and should not be changed when debugging/testing. Both jetty when debugging and Tomcat on deployment will read this file. Overrides to web.xml can be found in _conf-template/_ folder, divided by category _debug_, _test_ and _deploy_. This folder is versioned and should not be changed. Further overrides can be placed in the folder _conf/_: all of its content is not versioned and can thus contain passwords.

**Debugging**: parameters should be changed by acting on file _conf/debug/jetty-override-web.xml_ . You can find a template version of this file in _/conf-template/debug_ folder. To use the template, copy it to the private _/conf/debug_ folder and edit as you please.

**Testing**: parameters should be changed by acting on file _conf/test/jetty-override-web.xml_ . You can find a template version of this file in _/conf-template/test_ folder. To use the template, copy it to the private _/conf/test_ folder and edit as you please.

**Deploy**: **TODO** Deployment can only be done on Tomcat 7. Unfortunatly all deploy config stays in _odrweb/src/java/webapp/META-INF/context.xml_, which contains passwords AND is versioned! We must find a way to eliminate it.

**TODO** Currently _odrweb/src/main/resources/META-INF/sweb-webapi-model.properties_ contains passwords AND is versioned! We must find a way to eliminate it.




#### Logging

Logging is configured by _conf/logback.xml_ . This file is used when debugging, testing and also in server mode. When debugging with Jetty, ODR will automatically pick logback.xml from the private _conf/_ folder, if present, otherwise will take _/conf-template/logback.xml_. _conf/public/logback.xml_ is used also in server mode because when building the WAR the file is copied to the _WEB-INF/_ directory.

#### Server configuration
To configure the WAR, the recommended mode is to pass to the container Tomcat an external _context.xml_ file overriding values specified in _web.xml_. 
Also, to configure logging in _server_ mode, it's possible to pass to Tomcat an external _logback.xml_ by setting in the external _context.xml_ an absolute path to the file like this:

```
  <Parameter name="refine.logback.filepath" value="/etc/mydir/mylogback.xml" override="1"/>
```

TODO currently we don't pass an external context.xml to Tomcat, we just let it use the versioned _context.xml_ inside the WAR which contains passwords (which is of course a very bad thing).

TODO find way to set runmode during build
  
### Datasets

See [[Datasets for testing]] page.

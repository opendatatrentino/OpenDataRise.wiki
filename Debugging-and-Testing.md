[Testing the server](Debugging and Testing#testing-the-server)

[Debugging](Debugging and Testing#debugging)

[Configuration](Debugging and Testing#configuration)

[Datasets](Debugging and Testing#datasets)


### Testing the server

OpenDataRise tests are in `/odrweb` module. They are divided in regular tests and integration tests which end with `ITCase.java`.

Tests are written with the TestNG testing framework, which is fully compatible with Maven. To run regular tests:

```

mvn test

```

Integration tests are run with 

```

mvn integration-test

```

or in Netbeans by right clicking on `odrweb module-> Custom-> Test integration`



### Debugging

For fast iterative development, a jetty server maven plugin is provided (to be used instead of the tomcat plugin). To run jetty, from `/odrweb` directory, type:

```
mvnDebug jetty:run
```

Console should show something like

```
Preparing to Execute Maven in Debug Mode
Listening for transport dt_socket at address: 8000
```

In order for the server to really start, it is necessary to attach a debugger to it. This can be done in Netbeans 8.0 with `Debug -> Attach Debugger` configured as in the picture:

[[images/netbeans-debugger.png|width=400px |align=center]]

Once the debugger gets attached, jetty will run an instance of ODR available at `http://localhost:4444/odrweb`

NOTE: Some Netbeans bug prevents Netbeans `Debug project` action from working, so attaching the debugger is the only option for now.

Since Jetty directly uses files and classes present in their original location, no rebuild is necessary upon Javascript or Java file changes. With the debugger attached it is even possible to modify code in Java methods and hit `Apply code changes` button (see picture) to recompile and hot reload class without need to restart the server. Only existing methods can be modified though, so it is not possible to add new ones.

[[images/netbeans-apply-code-changes.png|width=400px |align=center]]

#### Debugging test datasets

##### Running Java operations for Impianti di risalita

To quickly reach a step for `Impianti di risalita` dataset, run server in `debug` mode (not `debug integration` mode!) and type in the browser javascript console:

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

The general philosofy of ODR is that defualt configuration should stay in the [`web.xml`](https://github.com/trentorise/podr/blob/master/odrweb/src/main/webapp/WEB-INF/web.xml) file inside the WAR, while your custom configuration should stay _outside_ the built WAR. Thus, when deploying the WAR in a container, you should tell the container the path to a file external from the WAR that will override the [`web.xml`](https://github.com/trentorise/podr/blob/master/odrweb/src/main/webapp/WEB-INF/web.xml) inside. With Jetty it's easy because you can provide Jetty with a file having exactly the same format as `web.xml`, while for Tomcat is slightly more complicated because you have to use a file called `context.xml` which has a syntax different from `web.xml`.

According to the usage scenario, different configuration is used from these files:

```
  - odrweb
       |- src
           |- java
                |- webapp
                     |- WEB-INF
                           |- web.xml
           |- assembly
                |- kit.xml
  - conf
  - conf-template
      |- debug
           |- jetty-override-web.xml
      |- test
           |- jetty-override-web.xml
      |- deploy
           |- jetty
                |- conf
                     |- jetty-override-web.xml
                     |- jetty.xml
                     |- logback.xml
                     |- realm.properties
           |- tomcat
                 |- context.xml
      |- logback.xml


```

#### Webapp parameters

All of ODR parameters along with their description and default values can be found in  [`odrweb/src/java/webapp/WEB-INF/web.xml`](https://github.com/trentorise/podr/blob/master/odrweb/src/main/webapp/WEB-INF/web.xml), which is versioned and must not be changed when debugging/testing. When deploying your application, due to Java architecture you might still be forced to change the web.xml in the deployed WAR according to the container you are placing the WAR in.

Overrides to `web.xml` can be found in `conf-template/` folder, divided by category `debug`, `test` and `deploy`. This folder is versioned and must not be changed.

Further overrides to `web.xml` can be placed in `conf/` folder: all of its content is not versioned and can thus contain private passwords/urls.

Different folders will be used according that your debugging, testing or deploying as desktop or server app:

**Debugging**: parameters should be changed by acting on file `conf/debug/jetty-override-web.xml` . You can find a template version of this file in [`/conf-template/debug`](https://github.com/trentorise/podr/blob/master/conf-template/debug) folder. To use the template, copy it to the private `/conf/debug` folder and edit as you please.

**Testing**: Normally integration tests should work with default configuration present in [`/conf-template/test`](https://github.com/trentorise/podr/blob/master/conf-template/debug) folder. In case you need to tweak some parameter for tests, copy the template into `conf/test/jetty-override-web.xml`.


** Desktop Deployment**: A distribution with jetty for desktop use is  generated in a tar.gz and a zip, containing the WAR plus configuration and start scripts for Linux/mac and Windows. Files for creating the distribution are in  [`conf-template/deploy/jetty`](https://github.com/trentorise/podr/blob/master/conf-template/deploy/jetty)  folder. If you want to make your own distribution, you will probably want to create your own maven goal. To this end, you can take ODR  [Maven Assembly configuration](https://github.com/trentorise/podr/blob/master/src/assembly/kit.xml) as a starting point.

**Server Deployment**: To deploy on a server, as said before, you should just take the WAR in the ODR distribution amd provide an external configuration file to your container that will override the [`web.xml`](https://github.com/trentorise/podr/blob/master/odrweb/src/main/webapp/WEB-INF/web.xml) inside the WAR. For Tomcat, you must pass to it a `context.xml` file picking. As an example you can take file in [`conf-template/deploy/tomcat`](https://github.com/trentorise/podr/blob/master/conf-template/deploy/tomcat) folder

**IMPORTANT NOTE ON SERVER SECURITY**
ODR as of version 0.3.0 can't be considered a secure application so the regular distribution does not provide any authentication and it is your responsability to prevent unauthorized access to it.

If you still want to provide some authentication using ODR itself,  we just provide a commented out security constraint at the end of [`web.xml`](https://github.com/trentorise/podr/blob/master/odrweb/src/main/webapp/WEB-INF/web.xml). In order to enable it, you can either:

a) insert the snippet in a file that overrides `web.xml` (for example, if the container is Jetty, you can put the snippet in `jetty-override-web.xml`)
b) Make a build with profile `security` enabled in maven that will uncomment the snippet
c) Directly modify the `web.xml` in the built war.

You will then have to instruct the container how to to authenticate user groups defined in the snippet.


**!!TODO!!** Currently configs are in `conf-template` which contains passwords AND is versioned!!!


#### Logging

Logging is configured by `conf/logback.xml` . This file is used when debugging, testing and also in server mode. When debugging with Jetty, ODR will automatically pick `logback.xml` from the private _conf/_ folder, if present, otherwise will take `/conf-template/logback.xml`. `conf/public/logback.xml` is used also in server mode because when building the WAR the file is copied to the `WEB-INF/` directory.

**Server logging**: to configure logging in `server` mode, it's possible to pass to Tomcat an external `logback.xml` by setting in the external `context.xml` an absolute path to the file like this:

```
  <Parameter name="refine.logback.filepath" value="/etc/mydir/mylogback.xml" override="1"/>
```

**Desktop logging**: Desktop deployment has its own [`logback.xml`](https://github.com/trentorise/podr/blob/master/conf-template/deploy/jetty/conf/logback.xml) to allow writing logs to `logs/odr.log` file.



  
### Datasets

See [[Datasets for testing]] page.

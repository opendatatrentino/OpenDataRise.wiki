Project build is mavenized and the output WAR file can be easily deployed to Tomcat. Netbeans editor is fully supported and there are project files for IntelliJ IDEA. Apparently Eclipse has some issue recognizing paths, because of Refine custom folder structure.

[Build and run](Maven build system#build-and-run)

[Deploy](Maven build system#deploy)

[Project structure](Maven build system#project-structure)

[Dependencies](Maven build system#dependencies)

_______________________________________________

### Build and run

__NOTE: Instructions here are for code staying in a private repo. When project is sufficiently stable, we'll publish it in this repository. Still, we keep public wiki updated, so you can get an idea of the product.__

You need a JDK >= 1.6 (either OpenJDK or Oracle JDK) and Maven 3.0.5 . Other versions of Maven are currently not supported .

To build/run the project:

1) Clone it in your computer:

```
public one:
git clone https://github.com/opendatatrentino/OpenDataRise.git

private one:
git clone https://github.com/trentorise/podr.git

```

2) Configure and build

Code is divided in 2 big modules: Refine main module in _/main_, and ODR web in _/odrweb_.

2.1) Set Maven settings.xml properties: 

Your Maven  _USER-DIR/.m2/settings.xml_ folder must have some properties set in order for odr to compile and run properly. Here we put only a template to follow. For a list of testing services addresses to use  you can check the [private OpenDataRise wiki](https://github.com/trentorise/podr/wiki) 

```
<servers>
    <server>    
      <id>sweb-ssh</id>
      <username>USERNAME</username>
      <password>PASSWORD</password>
    </server>         
    <server>    
       <id>sweb-snapshots</id>
      <username>USERNAME</username>
      <password>PASSWORD</password>
    </server>   
    <server>    
      <id>sweb-internal</id>
      <username>USERNAME</username>
      <password>PASSWORD</password>
    </server>   
</servers>

```
2.2) Copy all files in _/conf-template_ in _/conf_

2.3) build everything:

To build everything (tests are skipped during build in Netbeans): 

```

cd OpenDataRise
mvn clean install 

```

A WAR in _/odrweb/target/_ will be produced. Using right-click _Build_ or _Clean and build_ on odrweb module in Netbeans will only produce an exploded WAR under _/odrweb/target/odrweb-VERSION_.

3) Test it:

See [Debugging and Testing page](https://github.com/opendatatrentino/OpenDataRise/wiki/Debugging and Testing#testing-the-server)

4) Run it. There are five run modes: _debug_, _debug-integration_, _desktop_, _server_ and _demo-server_. Currently, the only supported modes are _debug_, _debug-integration_, and _server_, which is the default mode. The mode in which ODR will run is indicated in file _odrweb/src/main/webapp/WEB-INF/web.xml_

To run ODR with an embedded tomcat server:

```
cd odrweb
mvn tomcat7:run-war
```

This will run an instance available at http://localhost:5555/odrweb

The embedded tomcat server is intended to mimic a production setting, but building the WAR takes too long for iterative development. For this purpose, see next paragraph.  

5) Develop/Debug it

See [Debugging and Testing page](https://github.com/opendatatrentino/OpenDataRise/wiki/Debugging and Testing#debugging)

### Deploy

For now deploying is manual, go to tomcat admin interface and upload the war. Before deploying, you might run 

```
mvn animal-sniffer:check 
```

to ensure code is using only Java APIs <= 1.6 

### Project structure 

Root pom named _odr_ is of packaging 'pom' and it is split into _main_, _extensions_ and _odrweb_ modules. 

#### Original Refine parts

* Refine core lives in _/main_ folder and is customized with OpenDataRise changes. 
* folder structure of _/main_ is kept as for the original ant build. So directory 'build' is used as target. Folder _/main/tests/server/_ contains original Refine tests.
* _/main_ and refine _/extensions/*_ folders have local repo folders for jars not found in maven central. Their groupid is _org.openrefine.opendata.deps_
* _lib_ folders must not contain jars for now, and anyway their content is gitignored. 
* java part of rdf extension is integrated into core, but javascript part remains in extensions/rdf-extension folder
* _/extensions_ folder groups original Refine extensions, and it has its own _pom.xml_.
* Each extension also has its own _pom.xml_
* Refine custom Jetty server once in folder _/server was deleted, we now use Tomcat 7 as our reference server
* Refine useless Broker in _/broker_ folder was deleted

#### New ODR code 

New odr code lives in _/odrweb_

* folder structure of _/odrweb_ follows Maven standard. Odrweb contains odr additions to Refine and new tests for Odr specific parts.
* code has source compatible with Java 1.6 and targets Java 1.6 JRE
* the core (which resides in _/main_ folder) is customized with OpenDataRise changes. Nonetheless, 
OpenDataRise java code and tests live in _/odrweb/_. Refine web framework _Butterfly_ doesn't load any Java class anymore at runtime, all jars are loaded by web server. Butterfly is only used to manage OpenDataRise HTML assets such as html pages and javascript code, which are held in _/odrweb/src/main/webapp/extensions/odrext/module/_ 

### Dependencies 

#### Logging

Refine used old log4j 1.2 and slf4j. We now use Logback and route calls from log4j to it.

#### Deps not found in Maven Central:

* ant-tools-1.8.0  
* arithcode-1.1
* icu4j-4.2.1
* butterfly-trunk.jar
* jrdf-0.5.6
* json-20100208
* lessen-trunk-r8 is slightly different in size than  http://repo.typesafe.com/typesafe/repo/com/metaweb/lessen/1.0/ 
Source code is [here](https://code.google.com/p/lessen/source/browse/#svn%2Ftrunk%2Fsrc%2Fcom%2Fmetaweb%2Flessen%253Fstate%253Dclosed)
* marc4j-2.4
* opencsv-2.4-SNAPSHOT   there is only 2.3 in central
* poi-3.8-20120326   I took org.apache.poi 3.8
* poi-ooxml-20120326  I took org.apache.poi 3.8
* poi-ooxml-schemas-20120326  I took org.apache.poi 3.8
* secondstring-20100303  not present in maven, corresponds to this: http://secondstring.sourceforge.net/	
* vicino-1.1   mmm this should be metaweb stuff
* serializer.jar, xml-apis.jar and resolver.jar should be dependencies of xercesImpl (which I found)
	
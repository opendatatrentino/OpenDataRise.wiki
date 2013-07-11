Added a couple of pom.xml, one for main project odrapp and one for opendatarise extension odrext. For now they just allow editing in Netbeans, not building. We removed netbeans projects of OpenRefine as they were conflicting with pom.xml
 
At present the Maven projects are just a hack. 

### Main

couldn't find:

* ant-tools-1.8.0  
* arithcode-1.1
* icu4j-4.2.1
* butterfly-trunk.jar
* jrdf-0.5.6
* json-20100208
* lessen-trunk-r8 is probably  metaweb lessen-1.0 present in Central which I took.
Source code is [here](https://code.google.com/p/lessen/source/browse/#svn%2Ftrunk%2Fsrc%2Fcom%2Fmetaweb%2Flessen%253Fstate%253Dclosed)
* log4j-1.2.15
* marc4j-2.4
* opencsv-2.4-SNAPSHOT   there is only 2.3 in central
* poi-3.8-20120326   I took org.apache.poi 3.8
* poi-ooxml-20120326  I took org.apache.poi 3.8
* poi-ooxml-schemas-20120326  I took org.apache.poi 3.8

	
* rhino-1.7R2

```
	rhino : js   has the 1.7R2, took this one
	org.mozilla : rhino has 1.7R3 1.7R4
```

* secondstring-20100303  not present in maven, corresponds to this: http://secondstring.sourceforge.net/	

* vicino-1.1   mmm this should be metaweb stuff

* serializer.jar, xml-apis.jar and resolver.jar should be dependencies of xercesImpl (which I found)
	

### Server

the servlet-api-2.5 is for Jetty 6.1.11, I found it in Central:

```
Manifest-Version: 1.0
Archiver-Version: Plexus Archiver
Created-By: 1.5.0_13 (Apple Inc.)
Built-By: jesse
Build-Jdk: 1.5.0_13
implementation-version: 6.1.11
mode: development
package: org.mortbay
```

* jdatapath-alpha2.jar
    * this one has even a jdatapath.dll !!


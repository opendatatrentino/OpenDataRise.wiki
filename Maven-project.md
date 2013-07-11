Added a couple of pom.xml, one for main project odrapp and one for opendatarise extension odrext. For now they just allow editing in Netbeans, not building. We removed netbeans projects of OpenRefine as they were conflicting with pom.xml
 
At present the Maven projects are just a hack. 

couldn't find:

* ant-tools-1.8.0  to check
* arithcode-1.1
* icu4j-4.2.1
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

* resolver.jar   - couldn't find a good maven candidate for this

```
	Manifest-Version: 1.0
	Ant-Version: Apache Ant 1.6.5
	Created-By: 1.3.1 (IBM Corporation)
	Main-Class: org.apache.xml.resolver.apps.resolver

	Name: org/apache/xml/resolver
	Comment: xml-commons Resolver code
	Implementation-Title: org.apache.xml.resolver.Catalog
	Implementation-Version: 1.2
	Implementation-Vendor: Apache Software Foundation
	Implementation-URL: http://xml.apache.org/commons/

```
	
* rhino-1.7R2

```
	rhino : js   has the 1.7R2, took this one
	org.mozilla : rhino has 1.7R3 1.7R4
```

* secondstring  not present in maven, taken from http://secondstring.sourceforge.net/	

* serializer.jar    org.apache.xml.serializer   Implementation-Version: 2.7.1

* vicino-1.1   mmm this should be metaweb stuff

* xml-apis.jar and resolver.jar are dependencies of xercesImpl (which I found)
	
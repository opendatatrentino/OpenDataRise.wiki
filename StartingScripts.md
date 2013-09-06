Starting Scripts
================

##NOTE: Now that we have a [Maven build system](Maven-project) this information is outdated and kept here only for reference purposes. In order to run the project please read the [Maven build system](Maven-project) page. 

[Introduction](StartingScripts#introduction)

[OpenRefine refine.bat](StartingScripts#openrefine-refinebat)

[start.bat](StartingScripts#startbat)

[dev_start.bat](StartingScripts#dev_startbat)

______

Introduction
-------

In OpenRefine the starting script Is used to export some CLASSPATH variables, starting the Refine server, running tests, build using ant and cleanup the distribution of Refine. The version of the script currently maintained is the one used for the *NIX operating systems, called refine (and it’s a bash script).

OpenRefine refine.bat
-----------

The script which works in Windows is called refine.bat . This script is not up-to-date and doesn’t allow the user to perform server-side tests and to specify a custom data dir (the directory where Refine saves their data).

start.bat
-------------------

For this reason I developed the Start.bat batch script. This is a copy of refine.bat but it adds the possibility to specify the default data folder (option /d) and modify the default debugging mode parameter (which is not /d as in refine.bat but, /debug as in refine bash script). In addition 

dev_start.bat
------------------------

The web developer would a fast way to start the server in a non-standard port (4444) to his test and a default different directory for the Refine Data Dir (in his home-dir\ odr-dev-workspace\. This action could be done by passing the /p and /d parameters each time the server start, which is inconvenient. For this reason I developed the dev_start.bat which automatically runs the server on the required port and using the required data dir. In addition, the “dev_start.bat” allows the user to run TestNG tests using the parameter : server_test or server_tests.
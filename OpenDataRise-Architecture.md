

[Quality control](OpenDataRise-Architecture#target-platform)


todo expand this.

### Platform  

The target platform is JDK 1.6 

### Quality control

For code quality control we are using SonarQube with Javascript plugin. Inside the code we adopted tags from JSR 305 in the implementation of findbugs. When deploying, we use [Animal sniffer maven plugin](http://mojo.codehaus.org/animal-sniffer-maven-plugin/) to ensure only JDK api <= 1.6 are used in the project.




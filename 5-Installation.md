## Installation 

To install the program and run you **will need to follow the following**.

### Program dependencies
The Backoffice Back-end API is written in the programming language of [Java(JDK-8)](https://www.oracle.com/java/technologies/javase-jdk8-downloads.html) 
and using [maven 3.2 (or above)](https://maven.apache.org/download.cgi) to test and compile the application.
### Install and run
To install the program on an server, clone this git repository ```git clone https://github.com/Projektgrupp17/BackOffice-backend.git```. Once done, go into the directory **BackOffice-backend** with your command prompt of choice and run the program with the command:

`./mvnw spring-boot:run`.

You can also start the program with the following procedure:

`mvn package` - provides both testing and converting to jar-file in: `target/demos.0.0.1-SNAPSHOT.jar`

You then run the program with command : `java -jar target/demos.0.0.1-SNAPSHOT.jar`.

### Uninstall
If you wish to remove the target file from the computer, run the command `mvn clean` in the root directory and the files is removed
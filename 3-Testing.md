# Testing
This page deals with information regarding testing and testing parameters of the program.

## Run
The test are automatic and will run when you run the command `mvn package`,`mvn test` or if you are using spring `./mvnw test`.

## Files
You can find the testing files for the program in the directory : `BackOffice-backend/tree/master/src/test/java/com/example/demos`.

## External Dependencies
Since the testing suite depends on a running test database that can be found in the config (file)[https://github.com/Projektgrupp17/BackOffice-backend/blob/master/src/test/java/com/example/demos/utils/Config.java]. You can either run with the current db that is implemented there or you can set up an own database to monitor what is going on! 
Other dependencies that is in play can be found in the (pom)[https://github.com/Projektgrupp17/BackOffice-backend/blob/master/pom.xml]

## More Information
More information can be found here regarding testing, see [link](https://docs.google.com/document/d/1FtRuqg_7VCAw57lYfLqUP67S1uBhEAjB/edit)
# Implementation
This page provides information on the code conventions, naming and information on the API's CI/CD.
This page does not bring up information about the different packages of the program, they can be found in the page [Architecture](https://github.com/Projektgrupp17/BackOffice-backend/wiki/2-Architecture).

## Code convention
The code follow the Java code conventions set by Oracle in 1999 [document](https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html).

The naming conventions follows the following convention as provided by this [document](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html)

| Identifier Type | Examples                   |
|-----------------|----------------------------|
| Package         | com.example.demos.model    |
| Classes         | class Order                |
| Methods         | randomFunction(int var1,int var2);|
| Variables       | int randomInteger;         |
| Constants       | final int MAX;              |

This API is also designed according to the REST - design thus should not alter from it!


## Dependencies
This program implement a maven projectto the program with the aid of spring-boot framework. Thus looking at the dependencies and adding new dependencies can be done by checking the `pom.xml` file. There you can add dependencies inside the `<dependencies>...</dependencies>` xml structure. This will then allow spring to download the program needed for the new feture.

## Security
Since this API uses the JSON web token to verify connection to the API it is important that new fetures that should allow manipulation or information gathering of sensetive data should be protected by `jwtDecode(authorization)` so that no caller without the correct key can gain access to the API.

## CI / CD
This API implement the GitHub action to implement a DevOps environment by using the Continuous Integration action of testing the newly pushed code before allowing the code to be deployed to the Heruko environment that implements the CD part! It sees when the GitHub action is done and the builds the application on Heruko and deploys it to be accessible. 
This can be illustrated here:

![CI/CD Illustration](https://user-images.githubusercontent.com/43177566/83260516-385f9a80-a1ba-11ea-82a9-cf037853e9b6.png)   


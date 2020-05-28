# Vision page

The Backoffice back-end API is created to handle all manipulation of data that is given to the application and also the data that is found on the database. Thus in order to fully understand what the API required functions is, we look at the Use Case model provided below. This Use case model and the functionality is built with the MoSCoW - model in mind.

### Traverse Document
* [Use-Case Model](https://github.com/Projektgrupp17/BackOffice-backend/wiki/1-Vision#use-case-model)
* [Functionality](https://github.com/Projektgrupp17/BackOffice-backend/wiki/1-Vision#functionality)
* [Non-functional Functionality](https://github.com/Projektgrupp17/BackOffice-backend/wiki/1-Vision#non-functional)

## Use-case model
![User-case model (5)](https://user-images.githubusercontent.com/43177566/82307809-2c592900-99c1-11ea-9aa0-8a13ccdd54a5.png)

## Functionality
The API **must** then have the functionality to:
* **User service**
* **Make order**
* **Get order history**
* **Maneuver a navigation bar**

The API **should** have the functionality to:
* **Display amount of times a video is played**
* **Display an order receipt**

The API **could** have the functionality to:
* **Show if the video is played live**

The API **won't** have the functionality to:
* **Handle login**
* **Handle signup**
***
## Non-functional
The non-functional part of the API provides the user with functions that are not services but still is provided by the API. These non-functional parts that the API will provide include:

* **Flexibility:** Since the program is designed with the MVC-model in mind. Object oriented design patterns are implemented which then allows a programmer to make a change to the code without breaking the entire program. This since the strive for good encapsulation and low coupling provides for less dependencies from other classes. 

* **Security:** The program runs with the aid of the JSON Web Token thus only allows user with a correctly signed JWT access to the API.

* **Testable:** The program uses automatic testing upon pushing up new code, see [testing](https://docs.google.com/document/d/1FtRuqg_7VCAw57lYfLqUP67S1uBhEAjB/edit) 

* **interoperability:** Since the API uses the REST API standard, communication between different systems are reliable.

* **Correctness:** The program is made to fulfill the requirements given to it by the Use Case Model and have shown to work for all the UC for must and should functionalities.
 

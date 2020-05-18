# Architecture page
## Info
The architecture of this program is designed with the spring mcv in mind, with increased "layer-model" for the db-handler or as seen here _Repository_.
Since the application servers as a REST api the controller will server as both the view and controller. Thus allowing all mapping to the api pass to the controllers and information is sent through them. 

### Architecture-document
The architecture document is divided into the following sections(which is also the same structure as the folders):
* [Structure](https://github.com/Projektgrupp17/BackOffice-backend/wiki/2-Architecture#structure)
* [DTO](https://github.com/Projektgrupp17/BackOffice-backend/wiki/2-Architecture#dto)
* [Exceptions](https://github.com/Projektgrupp17/BackOffice-backend/wiki/2-Architecture#exceptions)
* Security (Not yet implemented)

## Structure
![Back office backend (2)](https://user-images.githubusercontent.com/43177566/81942585-973de500-95fa-11ea-8feb-623dd5ddf0cf.png)

## DTO
All listed "Data Transer Object" you see in the architecture is enhanced here. The structure of the program dictates that all DTO written should be places in this folder.
![DTO _ Security _ Exceptions](https://user-images.githubusercontent.com/43177566/82202693-9a8ae680-9902-11ea-8bea-93f2a2ccdc49.png)

## Exceptions

Exceptions that are implemented into the program are placed in this folder. The following exceptions are implemented and with them, their provided <em> http error code </em> will be shown aswell. If error code is not provided, they are part of the lower abstraction of the program.

* **NoOrderIdFoundException** No error code provided
* **NoUserFoundException** No error code provided
* **NoVideoException** `400 Bad Request`
* **WrongAuthLevelException** `401 Unauthorized`
* **WrongJsonFormatException** `400 Bad Request`

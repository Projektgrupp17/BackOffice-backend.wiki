# Areas of improvement and known issues 

This page handles know issues of the program and if there is any improvements of the program or functionality that can be implemented but was not because of time constraints.
This program should also describe functionality that might require further dependencies from outside sources in order to implement these.

## known issues 
These are the known issues that the API has.

* Minor code-smell on JSONHandler.java, this because the class i way to big and can be split into 2 separate classes and still function according to requirements.

* Remove DB requirement to run testing, this by using the Mock- functionality och [Mockito](https://www.baeldung.com/mockito-series). While this is not a big issue it will increase testing since the DB does not need to be online all the time.

## improvement

* "Show if the video is played live" is a functionality that can be implemented to the API in order to show if the video is playing live. This is however a limitation to the standard "polling" that REST API usually implements. This will then require an REST web hook implementation.

* Implement the ability to modify the current order to increase the display interval and credits. 

* Implement an multi-threaded implementation that allows multiple contacts to the API. 

* Implement Security for database by securing the API to not be able to access data from the data at the same time.

## Limitations

The program is written in the Java language thus it is susceptible to the known limitations of the language.

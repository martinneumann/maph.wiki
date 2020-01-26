# Introduction

# How to use

Well<is>Well's documentation contains:

* A developer guide about basic concepts the application uses
* A detailed technical documentation generated with Dartdoc [here](https://github.com/martinneumann/maph/tree/master/well_control/doc/api)

# Core concepts

Well<is>Well is a network mobile application that allows user to get information, report and maintain water sources in their area.

The first page in the application is the `Well Map`. In the project, you can find its corresponding file `WellMap.dart` in the `/well_control/lib/` folder. (Note: "well_control" is the project name, not the application's name). The well map contains all wells that are in the project's database. For information about the database and the API, see section **Database and API**.

Through a series of pages and API calls, users can create, update and delete new wells and issues. User management is not yet implemented, but can be mocked through the `Settings` page, reachable through the context menu at the top right.

# Developing in the Well<is>Well project

* Classes have their own .dart file, e.g. `WellMarker.dart`
* Class functions have another .dart file, e.g. `WellMarkerLibrary.dart`
* All API calls are located in `Functions.dart` and return `http.Response` types that must be handled in their respective functions that retrieve such objects.
* Every app page has their own .dart file. They are:



# Database and API

You can find the Swagger site of the Well API [here.](https://wellapi.azurewebsites.net/index.html)

The API offers CRUD operations of `Wells` and `Issues`. For documentation, see the aforementioned [Swagger page.](https://wellapi.azurewebsites.net/index.html)
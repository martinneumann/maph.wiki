# Introduction

Well\<is\>Well is a mobile application that runs on Flutter. For information on installing Flutter, check the [official documentation.](https://flutter.dev/docs/get-started/install)

Most of the relevant code for this application can be found in the `/well_control/lib/` folder. For more information on the pages, see section **Developing in the Well\<is\>Well project**.

# How to use

Well\<is\>Well's documentation contains:

* This developer guide about basic concepts the application uses
* A detailed technical documentation generated with Dartdoc [here](https://github.com/martinneumann/maph/tree/master/well_control/doc/api)

# Core concepts

Well\<is\>Well is a network mobile application that allows user to get information, report and maintain water sources in their area.

The first page in the application is the `Well Map`. In the project, you can find its corresponding file `WellMap.dart` in the `/well_control/lib/` folder. (Note: "well_control" is the project name, not the application's name). The well map contains all wells that are in the project's database. For information about the database and the API, see section **Database and API**.

Through a series of pages and API calls, users can create, update and delete new wells and issues. User management is not yet implemented, but can be mocked through the `Settings` page, reachable through the context menu at the top right.

# Developing in the Well\<is\>Well project

* Classes have their own .dart file, e.g. `WellMarker.dart`
* Class functions have another .dart file, e.g. `WellMarkerLibrary.dart`
* All API calls are located in `Functions.dart` and return `http.Response` types that must be handled in their respective functions that retrieve such objects.

## Page structure

Every app page has their own .dart file. They are:

* `AddWell.dart` for creating new wells
* `IssueDetails.dart` for displaying detailed information about an issue when a user taps on it through the well information screen
* `PrivacyPolicy.dart` displays the privacy policy from the main context menu
* `RepairInformation.dart` shows a step-by-step guide on how to fix a well (mock up as of 26/01/2020)
* `ReportWell.dart` contains a form to report a broken well 
* `Settings.dart` is a settings page the user can access through the main context menu
* `WellInfo.dart`is a display page of well information that appears when a user taps on a well in the main map screen
* `WellMap.dart` is the main screen that displays a world map and wells on top of it
* `WellOverview.dart` shows a list of all wells. It is meant as a tool for administrators to have a quick overview over different wells and their status.
* `WellUpdate.dart` is a form that lets users change a well's information data

## Map

This app uses open street map provided by [Mapbox](https://www.mapbox.com/). There is a repository that describes the integration of [Flutter Map.](https://github.com/johnpryan/flutter_map) The app also includes  a framework to cluster nearby markers on the map called [flutter map marker cluster](https://github.com/lpongetti/flutter_map_marker_cluster).

For saving well data, the app uses the class `WellMarker` to combine well data with the marker view. All functions to create/update WellMarker objects are available in the `WellMarkerLibary`. The WellMarkerLibary loads the existings types of well only once.


# Database and API

You can find the Swagger site of the Well API [here.](https://wellapi.azurewebsites.net/index.html)

The API offers CRUD operations of `Wells` and `Issues`. For documentation, see the aforementioned [Swagger page.](https://wellapi.azurewebsites.net/index.html) Note that some of the fields when doing `POST` requests are nullable, whch means that they can be empty.

## Developing new API requests

You can add new Controller under WellAPI or select a current one.
Requests can be added in controller. 
The Api uses mainly a Database and to add new Database calls you have to create a function in DB.cs and a SQLCommand in the SQLQuerry.cs
# Wells on Map
* App uses open street map provided by [Mapbox](https://www.mapbox.com/). There is an repositroy, that describes integration of a flutter map: [Flutter Map](https://github.com/johnpryan/flutter_map)
* App includes framework to cluster nearby markers on map: [flutter map marker cluster](https://github.com/lpongetti/flutter_map_marker_cluster)
* For saving well data, app uses class declaration WellMarker to combine well data with marker view. All functions to create/update WellMarker objects are available in WellMarkerLibary.
* The WellMarkerLibary loads once types of well.

# Well Overview
* Overview shows all available wells in a list. Users can click on that to see more information.

# Well Information
* That view consits of several text fields, which show well data of custom well.
* At the bottom, view has several button to link user further on other views.

# Add Well
* View provides form to create new well in database and on map.

# Delete Well
* Deletes selected well in database and on map. 
* This is option is availalbe as menu item only on Well Information view.

# Update Well
* Updates data of existing well. Users can use a form to updata the data.
* This is option is availalbe as menu item only on Well Information view. 

# Report Well


# Settings, Repair Information, Privacy Policy
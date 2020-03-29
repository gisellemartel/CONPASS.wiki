The application has the following structure:


# Home Component
* The main view, contains all the other components listed below.


  ## Menu Component
  * The sidebar containing app settings and options
 

  ## Map Component
  * The map view powered by the Google Maps API. Also contains the Language component
     ### Language Component
     * A contextual view which allows the user to change application language when 
     Language option is selected in Menu Component


  ## SearchBar Component
  * Contextual Search bar used to search for points of interest on the map and accessing 
  Menu


  ## ShuttleInfo Component
  * A module containing Concordia shuttle information and shuttle directions between 
  campuses


  ## SwitchCampus Component
  * A toggle switch which allows the user to quickly switch map view from Loyola to SGW 
  campus and vice-versa


  ## WithBuilding Component
  * A component which detects which building on campus that the user is currently 
  located at, based on their device's current location


# Our Project File Structure
```
.
├── App.js
├── CONTRIBUTING.md
├── README.md
├── app.json
├── assets
│   ├── floorplans_with-details
│   │   ├── H9.png
│   │   ├── Vanier\ Library\ -\ 1st\ floor.pdf
│   │   └── Vanier\ Library\ -\ 2nd\ floor.pdf
│   ├── icons
│   │   ├── bike.png
│   │   ├── building.png
│   │   ├── burger.png
│   │   ├── bus.png
│   │   ├── car.png
│   │   ├── conpass.png
│   │   ├── currentLocation.png
│   │   ├── destination.png
│   │   ├── directions.png
│   │   ├── icon.png
│   │   ├── quit.png
│   │   ├── splash.png
│   │   ├── timeHortons.jpg
│   │   └── walk.png
│   ├── polygons
│   │   ├── images
│   │   └── polygons.js
│   └── svg
│       ├── hall-8.svg
│       ├── hall-9.svg
│       ├── vl-1.svg
│       └── vl-2.svg
├── babel.config.js
├── components
│   ├── addresses
│   │   ├── backButton
│   │   │   ├── index.js
│   │   │   └── styles.js
│   │   ├── bike
│   │   │   ├── index.js
│   │   │   └── styles.js
│   │   ├── bus
│   │   │   ├── index.js
│   │   │   └── styles.js
│   │   ├── car
│   │   │   ├── index.js
│   │   │   └── styles.js
│   │   ├── currentLocation
│   │   │   ├── index.js
│   │   │   └── styles.js
│   │   ├── destination
│   │   │   ├── index.js
│   │   │   └── styles.js
│   │   ├── index.js
│   │   ├── styles.js
│   │   └── walking
│   │       ├── index.js
│   │       └── styles.js
│   ├── home
│   │   ├── index.js
│   │   ├── menu
│   │   │   ├── index.js
│   │   │   ├── shuttleBusSchedule
│   │   │   │   ├── index.js
│   │   │   │   ├── shuttleScheduleService.js
│   │   │   │   └── styles.js
│   │   │   └── styles.js
│   │   └── styles.js
│   ├── indoorPlans
│   │   ├── buildingComponents
│   │   │   ├── H
│   │   │   │   ├── Hall8.js
│   │   │   │   └── Hall9.js
│   │   │   └── VL
│   │   │       ├── Vl1.js
│   │   │       └── Vl2.js
│   │   ├── buildingRepository.js
│   │   └── index.js
│   ├── location
│   │   ├── LocationServices.js
│   │   ├── index.js
│   │   ├── locate-me.png
│   │   └── styles.js
│   ├── map
│   │   ├── building
│   │   │   ├── buildingNoFloors
│   │   │   │   ├── index.js
│   │   │   │   └── styles.js
│   │   │   ├── buildingWithFloors
│   │   │   │   ├── dijkstraPathfinder.js
│   │   │   │   ├── index.js
│   │   │   │   └── styles.js
│   │   │   └── index.js
│   │   ├── customPolygon
│   │   │   └── index.js
│   │   ├── index.js
│   │   └── styles.js
│   ├── searchBar
│   │   ├── index.js
│   │   └── styles.js
│   ├── searchBarDestination
│   │   ├── index.js
│   │   └── styles.js
│   ├── setPath
│   │   ├── index.js
│   │   └── styles.js
│   ├── shuttleInformation
│   │   ├── index.js
│   │   ├── shuttleLocationService.js
│   │   └── styles.js
│   ├── suggestions
│   │   ├── closeButton
│   │   │   ├── index.js
│   │   │   └── styles.js
│   │   ├── index.js
│   │   └── styles.js
│   ├── switchCampuses
│   │   ├── index.js
│   │   └── styles.js
│   └── withinBuilding
│       └── index.js
├── indoor_directions_modules
│   ├── BuildingFloorPlanCoordinates.js
│   ├── buildings
│   │   ├── H
│   │   │   ├── Hall8FloorPlanCoordinates.js
│   │   │   └── Hall9FloorPlanCoordinates.js
│   │   └── VL
│   │       ├── Vl1FloorPlanCoordinates.js
│   │       └── Vl2FloorPlanCoordinates.js
│   ├── graphRepository.js
│   └── scripts
│       ├── SvgTextUpdateScript.py
│       └── floorMapSvgParserScript.js
├── jest.config.js
├── localization-context.js
├── metro.config.js
├── node_modules
├── package.json
├── setup-tests.js
├── store
│   └── index.js
├── tests
│   ├── addresses.test.js
│   ├── building.test.js
│   ├── buildingWithFloors.test.js
│   ├── generateBuilding.test.js
│   ├── indoorDirections.test.js
│   ├── location.test.js
│   ├── searchBar.test.js
│   ├── searchBarDestination.test.js
│   ├── shuttleSchedule.test.js
│   ├── switchCampuses.test.js
│   └── theMap.test.js
├── web-build
│   └── register-service-worker.js
└── yarn.lock
```
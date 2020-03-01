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


# Our current Project File Structure

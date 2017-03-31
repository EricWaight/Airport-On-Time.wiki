* Create Airport Class from JSON file containing Airport name, shortcode, latitude, and longitude.
*     Since this does not update frequently, we should host the json file that contains this.

* Use airport class to populate the "Departing Airport" dropdown box.
*     Latitude/longitude fields must be pulled from the airport class and passed to Google Maps API as destination.
*     Shortcode for airport must be passed to TSA API to retrieve wait time.

* Starting location for Google Maps API will be pulled from Home address text input.

* TSA Wait-Time API will be called with airport shortcode as parameter to retrieve the last 25 reported wait times. All numbers must be added and then have the average wait-time taken stored as a variable.

* Google Maps API will calculate travel time from Home address to selected airport. Total travel time should be stored as a variable.

* Departure time must be collected from user-input and stored as variable.

* Free time before flight (from user input) needs to be stored as variable.

* Application must take the sum of travel time, TSA wait time, and free time and subtract it from departure time variable. Pass this time to user-interface to let them know what time they have to leave.


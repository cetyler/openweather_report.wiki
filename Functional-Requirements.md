# Introduction

The functional requirements defines at a high level what the software will do
based on user interaction.

# Reference Documents

* [OpenWeatherMap API](https://openweathermap.org/api/one-call-api).
* [aiosql](https://nackjicholson.github.io/aiosql/)

# System Description

This program will pull weather for a particular location and save to a
database.
There should also be the ability to generate reports on the saved data and have
a GUI/TUI to view the data and some stats.

# Database Design

Initially [PostgreSQL](https://www.postgresql.org/) will be supported.
There should be the ability to save the JSON as raw data and to take JSON and
put into tables by data type.

## Locations

There will be a table for each location the program will pull weather for.
At minimum it will have the info needed for the API call which will require the
longitude and latitude.

The columns will be the following:

* city_id (integer)
  * This will be the primary key.
  * This will be the city id from OpenWeather.
* coordinates (points)
  * Longitude and latitude.
* city (text)
  * City name.
* state (text)
  * State abbreviation.
  * Not required in case a country doesn't have states.
* country (text)
  * Full country name.
* entry (timestamp)
  * Initial timestamp when city was entered in the system.
* modified (timestamp)
  * Timestamp that the city information has changed.
* comment (text)
  * To make note of why a change may have been made.

This table should change very little.

## API Calls

This table will list the supported API calls.

The columns will be the following:

* api_id (integer)
  * This will be the primary key.
* name (text)
  * The name of the API call.
* link (text)
  * Web link for the API call (ex.
    https://api.openweathermap.org/data/3.0/onecall).
* description (text)
  * Brief description of the call and the kind of data.
* entry (timestamp)
  * Initial timestamp when API was entered in the system.
* modified (timestamp)
  * Timestamp that the API information has changed.
* comment (text)
  * To make note of why a change may have been made.

This table should change very little.

## Raw Data

Initially only the One API Call will be supported by the program but the table
will include a column to denote which API the data is from.
There should also be an entry date column to show when the data was saved.
Finally there will be a raw data column for the JSON data from the API call.
By saving the data as JSON, this enables all API calls being in one table.

The columns will be the following:

* api_id (integer)
  * This is a foreign key from API calls table.
* raw_data (json)
  * This will be the results of the API in JSON format.
* entry (timestamp)
  * Initial timestamp when data was entered in the system.
  * This will be the primary key.
* modified (timestamp)
  * Timestamp that the information has changed.
* comment (text)
  * To make note of why a change may have been made.

The intent of this table is not to perform analysis but be more of a check of
the data being processed.
This data will not be kept indefinitely and will get deleted after a period of
time after the data has been processed.

## Current Conditions

This will be from the One API Call.

The columns will be the following:

* city_id (integer)
  * This is a foreign key from Locations table.
* measured (timestamp)
  * This is the time the values were measured.
* temperature (numeric)
* feels_like (numeric)
  * Temperature real feel.
* pressure (numeric)
  * Atmospheric pressure on the sea level.
* humidity (numeric)
* dew_point (numeric)
* clouds (numeric)
  * Cloud cover percentage.
* uv_index (numeric)
* visibility (numeric)
  * Visibility distance with a max distance of 10km.
* wind_speed (numeric)
* wind_gust (numeric)
* wind_deg (numeric)
  * Wind direction in degrees.
* rain (numeric)
  * Rain volume in the past hour.
* snow (numeric)
  * Snow volume in the past hour.
* weather_id (integer)
  * Weather condition id.
* weather_main (text)
  * Group of weather parameters.
* weather_description (text)
  * Weather conditions within the group.
* entry (timestamp)
  * Initial timestamp when data was entered in the system.
  * This will be the primary key.
* modified (timestamp)
  * Timestamp that the information has changed.
* comment (text)
  * To make note of why a change may have been made.

Whether the data is metric or imperial will be dependent on the API call
string.
The assumption for the rest of the document will use imperial but the user can
change that in the API call string.
This table should be able to get updated within the database using triggers but
a fallback can be to manually run a query on the raw data to generate the data
for this table.

## Minute Forecast

This is basically a forecast by minute to determine how much precipitation.

* id (bigserial)
  * This is the primary key.
* city_id (integer)
  * This is a foreign key from Locations table.
* measured (timestamp)
  * This is the time the values were measured.
* forecast (timestamp)
  * This is the time of the forecast.
* precipitation (numeric)
  * Forecasted precipitation.
* entry (timestamp)
  * Initial timestamp when data was entered in the system.
* modified (timestamp)
  * Timestamp that the information has changed.
* comment (text)
  * To make note of why a change may have been made.

Can't use the entry as the primary key since it will be duplicated 60 times
since minute forecast will be in one minute interval for an hour.

## Hourly Forecast

This is basically a forecast by hour.

* id (bigserial)
  * This is the primary key.
* city_id (integer)
  * This is a foreign key from Locations table.
* measured (timestamp)
  * This is the time the values were measured.
* forecast (timestamp)
  * This is the time of the forecast.
* temperature (numeric)
  * Forecasted temperature.
* pressure (numeric)
  * Forecasted pressure.
* dew_point (numeric)
  * Forecasted dew point temperature.
* uv_index (numeric)
  * Forecasted UV index.
* clouds (numeric)
  * Forecasted cloud cover percentage.
* visibility (numeric)
  * Visibility distance with a max distance of 10km.
* wind_speed (numeric)
* wind_gust (numeric)
* wind_deg (numeric)
  * Wind direction in degrees.
* prob_precip (numeric)
  * Probablility of precipitation (percentage).
* rain (numeric)
  * Precipitation in an hour.
* snow (numeric)
  * Amount of snow in an hour.
* weather_id (integer)
  * Weather condition id.
* weather_main (text)
  * Group of weather parameters.
  * Forecasted precipitation.
* entry (timestamp)
  * Initial timestamp when data was entered in the system.
* modified (timestamp)
  * Timestamp that the information has changed.
* comment (text)
  * To make note of why a change may have been made.

Can't use the entry as the primary key since it will be duplicated 48 times
since hourly forecast will be in one hour interval for 48 hours.

## Daily Forecast

This is basically a forecast by day.

* id (bigserial)
  * This is the primary key.
* city_id (integer)
  * This is a foreign key from Locations table.
* measured (timestamp)
  * This is the time the values were measured.
* forecast (timestamp)
  * This is the time of the forecast.
* sunrise (timestamp)
* sunset (timestamp)
* moonrise (timestamp)
* moonset (timestamp)
* moon_phase (numeric)
  * 0 and 1 are new moon.
  * 0.25 is 1st quarter moon.
  * 0.5 full moon.
  * 0.75 last quarter moon.
  * The periods between are waxing crescent, waxing gibous, waning crescent.
* morning_temp (numeric)
* day_temp (numeric)
* evening_temp (numeric)
* night_temp (numeric)
* min_temp (numeric)
* max_temp (numeric)
* morning_feels_like (numeric)
* day_feels_like (numeric)
* evening_feels_like (numeric)
* night_feels_like (numeric)
* pressure (numeric)
  * Forecasted pressure.
* humidity (numeric)
* dew_point (numeric)
  * Forecasted dew point temperature.
* uv_index (numeric)
  * Forecasted max UV index.
* clouds (numeric)
  * Forecasted cloud cover percentage.
* visibility (numeric)
  * Visibility distance with a max distance of 10km.
* wind_speed (numeric)
* wind_gust (numeric)
* wind_deg (numeric)
  * Wind direction in degrees.
* prob_precip (numeric)
  * Probablility of precipitation (percentage).
* rain (numeric)
  * Precipitation for the day.
* snow (numeric)
  * Amount of snow for the day.
* weather_id (integer)
  * Weather condition id.
* weather_main (text)
  * Group of weather parameters.
  * Forecasted precipitation.
* entry (timestamp)
  * Initial timestamp when data was entered in the system.
* modified (timestamp)
  * Timestamp that the information has changed.
* comment (text)
  * To make note of why a change may have been made.

Can't use the entry as the primary key since it will be duplicated 8 times
since daily forecast will be in one day interval for 8 days.

## Alerts

There can be multiple alerts.

* id (bigserial)
  * This is the primary key.
* city_id (integer)
  * This is a foreign key from Locations table.
* measured (timestamp)
  * This is the time the values were measured.
* sender_name (text)
  * The name of the alert source.
* event (text)
  * Alert event name.
* start (timestamp)
  * Start of the alert UTC.
* end (timestamp)
  * End of the alert UTC.
* description (text)
* tags (text)
  * Type of server weather.
* entry (timestamp)
  * Initial timestamp when data was entered in the system.
* modified (timestamp)
  * Timestamp that the information has changed.
* comment (text)
  * To make note of why a change may have been made.

Can't use the entry as the primary key since there could have duplicated
entries since a day could have multiple alerts.

## Processed Tables/Views

Using ``VIEW`` and ``WITH`` statements will help create dynamically processed
tables for further analysis.
In the future it may be required to create additional tables that are processed
in order to perform certain calculations.

Initial ``VIEW``s will be the following:

* Current weather sorted by Timestamp.
* Minute forecast sorted by Timestamp.
* Hourly forecast sorted by Timestamp.
* Daily forecast sorted by Timestamp.
* Past weather compared to forecast.

# Data Retrieval

## Inputs

There should be an option to pull data for all locations in the config.
Otherwise, should be able to input the city to pull the data.
Additionally there should which API call to use.

## Config

The config at minimum should include the following:

* API key required by OpenWeatherMap.
* Database information.
  * This will either file location for SQLite or login info for PostgreSQL.

The city info can either be in the config file or the program call pull that
data from the locations table.

## Getting Data from OpenWeatherMap

This should be a straight-forward API call.
The data returned should be JSON which will not be checked.
As long as there is JSON returned from
[OpenWeatherMap's API](https://openweathermap.org/api/one-call-api) then the
program should not return an error.

## Save to Database

Beyond including a Timestamp of when the data was pulled, the JSON data will
get saved to the ``raw_data`` table.

## Save to file

There should be an option to save to a JSON file.
The name of the file should include the timestamp and the location name.

# Basic Reporting

## Inputs

If no inputs given, go into the GUI/TUI.
For current conditions, the city and report type (current) should return the
current weather conditions for that particular city.
If exporting the data, should have an option to export the data to csv, PDF,
etc.

## Conditions Type

Initially the following conditions will be supported:

* Current weather conditions.
* Forecast (minute/hourly/daily).
* Historical data based on a date range.

Each condition will have a ``VIEW`` to be able to pull the data.

## Console Display

If the user supplied any inputs to return the results back to the console, this
will be the simplest report.
For example, current conditions will include the following:

* Temperature/Humidity.
* Current conditions (sunny, rain, cloudy, etc.).

Forecast will be similar but only showing the next 5-10 readings depending on
the forecast.
Historical data if selected should just be some simple stats like the
following:

* Min/Max/Mean/Standard deviation for temperature, humidity, rain/snow, etc.
* Number of days.
* Similar stats for the daily forecast at that time.
* The difference between the forecast and actual temperature for each day.
  * Only include the 24hr forecast in comparison.

## GUI/TUI

Initially can support displaying the same results as the console display and
basic reports described above.

# Web Interface

This will be similar to the basic reporting but meant to emulate a weather app.
This should be able to work on a phone using a web browser.
Unlike the basic reporting GUI/TUI, the web interface will not be included in
this program.
Instead, this program will provide the API to pull those reports and can be run
as a server.

## API

The API will be able to do the following:

* List the available locations.
* Determine what data is available.
  * This will be things like the min/max dates.
* Current weather conditions.
* Forecast (minute/hourly/daily).
* Historical data based on a date range.
* List of alerts.


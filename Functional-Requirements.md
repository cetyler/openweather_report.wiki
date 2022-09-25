# Introduction

The functional requirements defines at a high level what the software will do
based on user interaction.

# Reference Documents

* [OpenWeatherMap API](https://openweathermap.org/api/one-call-api).

# System Description

This program will pull weather for a particular location and save to a
database.
There should also be the ability to generate reports on the saved data and have
a GUI/TUI to view the data and some stats.

# Database Design

Initially [PostgreSQL](https://www.postgresql.org/) and
[SQLite](https://www.sqlite.org/index.html) will be supported.
Both support JSON data type which is how the data from the API will be saved.

## Locations

There will be a table for each location the program will pull weather for.
At minimum it will have the info needed for the API call which will require the
longitude and latitude.
Additionally, should include city, state, zip code columns as well as an unique
ID.

## Raw Data

Initially only the One API Call will be supported by the program but the table
will include a column to denote which API the data is from.
There should also be an entry date column to show when the data was saved.
Finally there will be a raw data column for the JSON data from the API call.
By saving the data as JSON, this enables all API calls being in one table.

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


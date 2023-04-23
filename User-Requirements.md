# Introduction

The user requirements defines at a high level what the software will do based
on user interaction.

# Reference Documents

* [Simplified Python Tutorial](https://www.simplifiedpython.net/openweathermap-api-python/).
* [OpenWeatherMap API](https://openweathermap.org/api/one-call-api).

# System Description

This program will pull weather for a particular location and save to a
database or to a file.
Also this program will be able to generate various reports from that saved
data.
The data could be used to get the current conditions, forecast and historical
data to use with data analysis and potentially machine learning.

# Intended Use

The program will have two main functions - retrieving the data and providing a
GUI/TUI to view/save various reports.

## Data Retrieval

The program will use
[OpenWeatherMap API](https://openweathermap.org/api/one-call-api) to get the
weather data.
The API call includes the following:

* Current weather.
* Minute forecast for an hour.
* Hourly forecast for 48 hours.
* Daily forecast for 7 days.

The program should have the option to pull data from different locations.
At minimum the One Call API will be supported but other API could be supported
as well.
The data should be saved in a database in a raw format/minimally cleaned.
Optionally the data could be saved to a file.

## Reporting Interface

To interact with the data a Graphical User Interface (GUI) or Textual User
Interface (TUI).
There will be the ability to export the data by date and location.
There should be some basic stats shown in the interface like current
conditions, weather for the month, weather forecast versus actual, etc.
Optionally there should be the ability to have the program generate more
complex reports.

# Constraint Requirements

The retrieval portion of the program at minimum need to be a program that can
run in a console and be able to used with a scheduler like cron.
The program initially will need to work with a Linux based distro like the
current version of Ubuntu.
The program should be as a Python package so that it is possible to do a pip
install.

# Operator Skill Level

The retrieval program will require knowledge of task schedulers and the ability
to create bash scripts.
The GUI/TUI, the operator should be able to use a computer.
Modifying the config files will require some knowledge of Python.


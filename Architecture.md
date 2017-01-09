# Architecture

Welcome to the architecture page of the [Differential Evolution](https://github.com/ZsoltF6/DoItYourself-ubbse2016) project. This project is an example for software engineering steps and is intended for curricular use only.

# Document scope

This document contains the overview of the architecture of the [Differential Evolution](https://github.com/ZsoltF6/DoItYourself-ubbse2016) project example project. It is intended for developers and stakeholders seeking to understand the high-level funcionality of the project. It should provide sufficient information for an overview and for possible extensions.

For further details about the project requirements, consult the README page of the project.

# Process topology

The following diagram lays out the process topology of the project:



## Processes

The project consists of the following processes:

Backend - a server managing a file-based database (running within the same process).
Raspberry Pi frontend - a compact client running on Raspberry Pis, publishing data to the server.
Web-based frontend - a web client displaying information from the server.
Communication between processes

The processes communicate using the following protocols:

the Database uses sqlite3, which is directly managed by Python's sqlite3 library;
the Raspberry Pi and Web frontends both communicate using the same REST service.
Components

The following diagram presents the main components per process:



The components' descriptions:

Common
Entities - the model classes we store in the database and expose for the services;
REST Client - contains Python helper methods to access REST endpoints on a server;
Server
DAO - takes care of CRUD operations with the database for the model objects;
REST Service - service layer accessible through http; serves static web-pages and connects REST API endpoints to the DAOs;
RPi client
Sensor DSP - collects and quantizes data from sensors;
Data Broadcast - takes collected data and publishes to server through the REST Service;
Web client
View - the static HTML/CSS webpage served by the REST Service;
ViewModel - observable JavaScript representation of the model classes in the server;
Controller - performs calls to REST Service to manage ViewModel and View.
Significant decisions

Use Python for the backend and RPi frontend.
Use sqlite in file-based mode as database.
Use a Flask Python server with a RESTful service for both clients.
Use SqlAlchemy together with Flask-SqlAlchemy to connect RESTful services with database.
RPi client uses the RPi.GPIO library to gather sensor readings.
Web client uses Bootstrap for CSS, jQuery for asynchronous server calls and Knockout.js for data binding.
Web client managed with Grunt.
Use git as version control system.
Host code open-source on gitHub.
Use Travis CI for continuous integration.
Host Docker image on Heroku for continuous deployment.
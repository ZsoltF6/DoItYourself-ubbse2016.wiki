# Architecture

Welcome to the architecture page of the [Differential Evolution](https://github.com/ZsoltF6/DoItYourself-ubbse2016) project. This project is an example for software engineering steps and is intended for curricular use only.

## **Document scope**
This document contains the overview of the architecture of the [Differential Evolution](https://github.com/ZsoltF6/DoItYourself-ubbse2016) project example project. It is intended for developers and stakeholders seeking to understand the high-level funcionality of the project. It should provide sufficient information for an overview and for possible extensions.

For further details about the project requirements, consult the [Readme](https://github.com/ZsoltF6/DoItYourself-ubbse2016/blob/master/README.md) page of the project.

## **Process topology**

The following diagram lays out the process topology of the project:

![](http://www.kephost.com/images/2016/12/14/topology.jpg)

## Processes

The project consists of the following processes:
* 1. Backend - DE algorithm ( java code )
* 2. Frontend - GUI 

## Communication between processes

The processes communicate using the following protocols:
* -> The Backend uses Jar protocols
* -> The GUI uses swing protocols

# Components

The following diagram presents the main components per process:

![](http://www.kephost.com/images/2016/12/13/UML.jpg)

The components' descriptions:

Components: - GUI 
            - DE
The GUI component creates relation between the User Interface and the Algorytmhs.
Also it gets the Standard User Input.
The DE component follows the steps of the Differential Evolution Algorythm thus calculating the evolution of the population.
The DE algorithm can calculate the evolution of the population using some user defined functions too.
# Significant decisions:

* Used Technologie: Java

* Web application vs Desktop application: Desktop Application

* Operation System Dependencie: No Dependencies

* Databeses Usages: NO

* Enterprise Dependencies: NO

* Host code open-source on gitHub

* Use git as version control system
# ECE 412 Product Design Specification
Team 13 - Wei Yan, Eyal Eynis, Travis Johnson, Wenyu Bi

Faculty Advisor: John M. Acken, Industry Sponsor: David Burnett

## Executive Summary / Concept of Operations
What is it? Who uses it? How is it used? When is it used?

The low-power sensor suite is suitable for farms in various regions to monitor and collect various meteorological data and send them to the base station. Agricultural workers will use it to more conveniently know the changes in the planting environment to implement precision agriculture. The user only needs to place it in the place where the data needs to be detected, and turn on the power to start monitoring the surrounding environmental factors. The device can provide all-weather detection function, and will enter sleep mode when needed to achieve the purpose of reducing power consumption.

## Brief Market Analysis
### Intended Customer:
Potential users of the Low-power environmental sensor suite are those who need to monitor environmental changes and have requirements for the endurance of the equipment. This product is meant to be used by agricultural workers which includes people in farming, aquafarming, forestry, and ranching.
### Competition:
A competitor is Onset’s HOBOnet Field Monitoring System (systems starting at $1500). According to Onset’s website, key advantages of their system includes:
Wide coverage with 900 MHz wireless mesh technology provides a stronger, more reliable signal that can communicate through vegetation
Scalable, with up to 50 wireless sensors streaming back to a central, cloud-based weather station
Remote access to data and current conditions with a customizable dashboard for analysis
Alarm notifications when conditions reach user-set thresholds
Data access through Onset's cloud-based HOBOlink software
Another competitor is Davis Instruments’ EnviroMonitor system. Their systems also start at around $1500. Both Onset’s and Davis Instruments’ systems can be solar powered and have rechargeable batteries. Other key features of the EnviroMonitor system are that it can support up to 32 nodes with each node having 4 sensors and nodes can be 10,000ft apart. Our competitive advantage with similar products is that the price of the product is lower, which can meet the budget of more consumers; the low power consumption of the device can make the device run for a longer period of time; the wireless communication system can make it easier to know the changes of the environmental factors of the monitoring places.

## Requirements
### Must
* The microcontroller must be in a low power state when not in use.

* The entire system must consume less average power compared to last year’s system.

* The system must be converted into a PCB assembly.

* The system must include at least 4 field monitoring sensors.

* The system must be placed in an outdoor-fieldable enclosure.

### Should

* The environmental sensor suite should use rechargeable batteries.

* The environmental sensor suite should have a greater lifetime than last year’s system.

### May

* The environmental sensor suite may have forms of power scavenging such as solar power and/or wind power.

* The outdoor-fieldable enclosure for the system may be waterproof.

* Every sensor may have a programmable sampling rate by the user.

## System Architecture 


## Design Specification
* Sensor: Temperature, Humidity, Light intensity, Wind Speed, Carbon Dioxide, Oxygen and Water contact sensors

* Processor: TI CC3200

* Actuator: Data from all sensors sent back to the user via wireless.

* Power: Something below 12V, yet to be decided since we don’t have a sense of power consumption of the new microcontroller.

* Mechanical Design: Smallest form factor possible along with a strong and compact housing.

* Development Environment: Code Composer Studio 


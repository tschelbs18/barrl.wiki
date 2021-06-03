## Project Approach

To successfully build Barrl, we have broken up work into these main steps: <br/>

**Wine Barrel Assembly**

This step involves building the physical Barrl unit that users interact with. We used a second-hand wine barrel to store the liquids and created a door on the backside of the barrel, allowing for owners to easily replace or add liquids. A shelf was also constructed to keep the liquids upright. Atop the barrel is a customized wooden box that houses the drink platform, liquid tubes, and electrical hardware. These components are partitioned into different sections to prevent the accidental leakage of liquid onto the electronics. 

**Configuration and Fabrication of Hardware**

The main electronics are a Raspberry Pi 4, six Peristaltic Pumps, an 8 Channel Relay, and a 12V Switching Power Supply. (The rest of the electronics can be found [here](#hardware-and-software-tools)). The Raspberry Pi 4 acts as the microcontroller to handle the code and logic for physical operations, and is also running our local Flask App. The Pi's input/output peripherals are connected to an 8 Channel Relay, which will trigger the motors for the liquid pumps. The 12V power supply is used to power the motors of the pumps.

**Embedded Software**

With respect to our Raspberry Pi, we programmed the microcontroller using Python to control and manage the specific motor pumps corresponding to certain bottles. For development purposes, we standardized a set of 6 liquids that are used for pouring drinks. In addition, we evaluated and regulated the amount of liquid that is poured upon each trigger of the electronic pumps. We also ensured that Barrl can connect to a WiFi network for usage. All of this code and functionality is housed as a REST API structure so that our front-end Flask app can interact with it.

**Front-End Software**

For the primary software and user experience, we hosted a Flask application on our Raspberry Pi. Our Flask application has two primary user types: managers and customers. Managers require a password to access functionality like adding new drinks, confirming bottle changes, updating the menu, and changing prices. Customers, on the other hand, can access the server by scanning a QR code on the Barrl device that will reroute them to Barrl’s online menu. From there, users can select a specific drink, view their subtotal, pay, and have their drink poured. These workflows are handled via specific routes and pages within our web application. We also integrated the Stripe API so that users are billed before the drink is even poured. 

<br/>

***


## System Diagram



<br/>

***


## Long Term Goals 

* Increase number of dispensable liquids 
* Expand type of beverages served
* Automated cup dispensing system
* Ice dispenser
* Refrigeration unit to keep liquids cold
* Empty liquid bottle sensing
* Safeguard system for spill protection

<br/>

***

## Development Roles

| Roles    | Persons |
| :------------- | :------------- |
|  Wine barrel assembler | All |
|  Electronics Engineer for the configuration of electrical components | All |
|  Embedded Software Developer for the Raspberry Pi | Erik |
|  Full-stack Web Developer for Flask | Gabrielle and Ted |
|  Quality Assurance (QA) Tester for unit and end-to-end tests  | All | 

<br/>


***


## Hardware and Software Tools

**Hardware Tools**
* Raspberry Pi 4 
* 8 Channel Relay 
* 12V Switching Power Supply
* 5V Regulator
* Power Distribution Board 
* Peristaltic Pumps
* High Voltage / Current Rated Diodes
* Food Grade Tubing
* Kitchen Funnel
* Wine Barrel

**Software** <br/>
For our software, we used Flask to act as our front-end web server. Our codebase consists of Python, JavaScript, CSS, and HTML.


[[![app diagram](https://github.com/tschelbs18/barrl/appDiagramVersion2.png)]]

![app diagram](https://github.com/tschelbs18/barrl/appDiagramVersion2.png)

[[https://github.com/tschelbs18/barrl/blob/main/appDiagramVersion2.png|alt=appDiagram]]



## Project Approach

**Wine Barrel Assembly**

This step involves building the physical Barrl unit that users interact with. We will use a second-hand wine barrel to store the liquids. For owner ease, we plan to cut through the backside of the barrel, thereby creating a door that allows owners to easily replace or add liquids. Atop the barrel will be a customized wooden box that houses the drink platform, liquid tubes, and electrical hardware. These components will be partitioned into different sections to prevent the accidental leakage of liquid onto the electronics. We will also construct a stand that will be propped inside of the barrel to keep the liquids upright and in place.


**Configuration and Fabrication of Hardware**

This stage of the project will involve putting together all of the electrical hardware components that we are using to build Barrl. The main electronics we will be using are a Raspberry Pi 4, six Peristaltic Pumps, an 8 Channel Relay and a 12V Switching Power Supply. The Raspberry Pi 4 will act as the microcontroller to handle the code and logic for physical operations. The Pi will also be running a local Flask App instance. As the central repository for our code, the Pi will use Python code to control its input/output peripherals. These peripherals will be connected to an $8$ Channel Relay, which will trigger the motors for the liquid pumps. The pumps will be attached to Food-Grade Tubing - the tubes will flow from the bottles housed within our wine barrel, to the pumps, and then through the funnel dispenser on the top of the Barrl unit where the drink is poured. A $12$V power supply will also be used to power the motors of the pumps.

**Embedded Software**

With respect to our Raspberry Pi, we plan to program the microcontroller using Python to control and manage the specific motor pumps corresponding to certain bottles. We will require a management system for Barrl to know what liquids it is currently connected to and what pump belongs to what liquid. For development purposes, we plan to standardize a set of 6 liquids that will be used for pouring drinks. In addition, we will need to evaluate and regulate the amount of liquid that is poured upon each trigger of the electronic pumps. As discussed previously, drinks require very specific amounts of liquids to stay safe. Generally speaking, the firmware does not need to be very complex, it needs only to regulate dispensing liquids (operating the motors) for specific amounts and a cleaning cycle where the tubes are flushed with a cleaning solution. We will also need to ensure that Barrl can connect to a WiFi network for usage. All of this code and functionality will be housed as a REST API structure so that our front-end Flask app can interact with it.


**Front-End Software**

For the primary software and user experience, we plan to host a Flask (a lightweight web development framework that functions like a REST API) application on our Raspberry Pi. Flask will allow us to mimic a web server so that users on the same WiFi network as Barrl can interact with the device. Our Flask application will have two primary user types: managers and customers. Managers will require a password to access functionality like adding new drinks, confirming bottle changes, updating the menu, and changing prices. We will handle these workflows via specific routes and pages within our web application. Customers, on the other hand, can access the server by scanning a QR code on the Barrl device that will reroute them effectively to Barrl’s online menu. From there, users can select a specific drink, view their subtotal, pay, and have their drink poured. To develop this functionality and handle this workflow, our Flask application will use different routes for accessing the menu and placing an order. We also plan to integrate the Stripe API into our application so that users are billed before the drink is even poured. 

HTML pages and CSS/JavaScript will be utilized for an aesthetic front end so that non-technical users can navigate easily and effectively via a mobile phone or laptop. As users interact with the front-end application, via authentication and proper commands, the API will interact with the Pi for pouring drinks to create an all-in-one experience via the mobile app and the physical device. 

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
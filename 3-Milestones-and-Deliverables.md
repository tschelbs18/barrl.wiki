Our project is divided into five main deliverables, two of which are completed by the team as a whole. These deliverables include assembling the wine barrel, configuring the electrical components, implementing the embedded software, and building out the front end of the owners and customer portals.

> Note: Each deliverable consists of several smaller milestones to make the workload more manageable.

<br/> 


| Deliverables     | Responsible Person  |
| :--------------- | :-----------------: | 
|  **Wine Barrel Assembly** <br/> Assemble wine barrel. Construct the door and shelf. Build wooden box to house dispensing unit and electronics. | All |
|  **Configuration of Electrical Components** <br/> Initialize Raspberry Pi. Wire electrical components (Raspberry Pi, motors, power supply, etc.). Integrate electronics board with barrel. Install tubes. | All |
|  **Embedded Software** <br/> Implement code that interacts with the pumps. Implement code that allows modification of liquids, drinks, and prices, and code that receives orders from the Customer Portal. | Erik | 
|  **Owners Portal** <br/> Initialize and set up Flask app. Build front end of Owners Portal. Create owner authentication. | Ted |
|  **Customer Portal** <br/> Build front end of Customer Portal. Write code that sends drink orders to embedded software. Integrate Stripe API for payment.  | Gabrielle | 
|  **Final Integration** <br/> Perform end-to-end testing and documentation. | All | 


<br/>

***

## Current Progress

Our progress as of Thursday, June 3, 2021:

**Wine Barrel Assembly** Assembly of the wine barrel has been completed. <br/>
> [Demonstration](https://drive.google.com/drive/u/0/folders/1UoV9htn4qyxFvC7HYLcd08UW9wHSyDZK)

**Configuration of Electrical Components** The Pi has been initialized and all electrical components have been wired up. We have also successfully calibrated our motors and installed tubing. <br/>
> [Demonstration](https://drive.google.com/drive/u/0/folders/1C1rN2-LLaGhINAWu8Z799t7hzfnsjKvX)

**Embedded Software** All code necessary for creating, modifying, and storing drink and ingredient data is complete along with the essential code that is responsible for interacting with the pump hardware in order to pour a beverage.  
> [Demonstration](https://github.com/tschelbs18/barrl/tree/main/pi)

**Owners Portal** The front end of this portal and the code necessary to interact with JSON files that represent the bottles/menu inventory has been built out. Basic authentication for owners has also been completed. <br/>
> [Demonstration](https://drive.google.com/drive/folders/1GmV46DoUw3X_JUh_r-iv-obLCvuNGcu2?usp=sharing)

**Customer Portal** The entire front end of the customer portal has been built out - users can browse through the menu; add drinks to their cart; remove and edit items in their cart; and make a payment via Stripe. The pour interface that sends drink orders to the embedded code has also been implemented. <br/>
> [Demonstration](https://drive.google.com/drive/folders/10h_Nc_KLzEV1iJOAC0TvHyav1nSzM1wd?usp=sharing)
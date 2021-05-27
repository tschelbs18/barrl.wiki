## Embedded Code

The embedded code is split into three main services, all located in the ``` pi/ ``` directory.

* IngredientService - This service is responsible for all operations that interact with the usable ingredients stored in Barrl. The implementations of the functions to add, remove, store, and view all available ingredients are written here.

* MenuService - This service is responsible for all operations that involve drink menu operations. The implementations of the functions to create, modify, or remove drinks from the menu are located here.

* PouringService - This service contains the functionality for pouring beverages. Once a drink is selected from the menu, this portion of the code will leverage the Menu and Ingredient services to ensure the requested drink is pourable with the current ingredients on tap and will then proceed to send proper instructions to the pumps in order to make the drink.



## Web App
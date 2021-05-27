The main files and folders within our repository are:

* ``` app.py ``` which declares all of the application's roots, manages GET and POST requests, and maintains information on user sessions.
* ``` bottles.json ``` which stores the liquids connected to each pump. Other properties such as size of liquid, brand, and estimated fill are also stored.
* ``` menu.json ``` which stores all drinks and their associated price, ingredients, and image.
* ``` templates ``` folder which stores all of our HTML files.
* ``` static ``` folder which stores all of our CSS and JavaScript files.
* ``` pi ``` folder which stores all files related to the embedded software.

<br/>

## Embedded Code

The embedded code is split into three main services, all located in the ``` pi/ ``` directory.

* IngredientService - This service is responsible for all operations that interact with the usable ingredients stored in Barrl. The implementations of the functions to add, remove, store, and view all available ingredients are written here.

* MenuService - This service is responsible for all drink menu operations. The implementations of the functions to create, modify, and remove drinks from the menu are located here.

* PouringService - This service contains the functionality for pouring beverages. Once a drink is selected from the menu, this portion of the code will leverage the Menu and Ingredient services to ensure the requested drink is pourable with the current ingredients on tap and will then proceed to send proper instructions to the pumps in order to make the drink.

<br/>


## Customer Portal




<br/>


## Owners Portal

The owners portal code can be found in admin specific routes contained in the ``` app.py ``` file, such as ``` /admin ```. Admin specific files pertaining to logging in, and managing the menu and bottles/ingredients within Barrl can be found in the static folder (e.g. admin.js) and templates folder (e.g. admin.html). 

Additionally, it is worth noting that the admin code utilizes the embedded code above heavily in order to perform its necessary functions.

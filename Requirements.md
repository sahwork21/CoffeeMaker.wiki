# Introduction
Requirements for the CoffeeMaker team project. These include modified OBP requirements, and new requirements for additional functionalities from problem statement. 

# Glossary
Our CoffeeMaker application uses accounts to verify different user roles. These user roles include:
* User : Someone who is using the CoffeeMaker application
* Customer : A user authenticated as a customer
* Barista: A user authenticated as a barista
* Manager: A user authenticated as a manager
* Staff: A user authenticated as a barista or manager

# Functional Requirements

# Use Case 1: Display Menu
Display a menu of options for working with the CoffeeMaker systems for a user.

### Main Flow
1. A user goes to the CoffeeMaker website.
2. A user selects one of the possible options based on authorization:
* > Sign Up [[UC2]](#use-case-2-customer-account-creation)
* > Log In [[UC3]](#use-case-3-account-login)
* > Add Recipe [[UC4]](#use-case-4-add-recipe)
* > Delete Recipe [[UC5]](#use-case-5-delete-recipe)
* > Edit Recipe [[UC6]](#use-case-6-edit-recipe)
* > Update Inventory [[UC7]](#use-case-7-add-inventory)
* > Order Beverage [[UC8]](#use-case-8-order-beverage)
* > Add Ingredient [[UC9]](#use-case-9-add-ingredients)
* > View Beverage Orders [[UC10]](#use-case-10-view-beverage-orders)
* > Fulfill Beverage Order [[UC11]](#use-case-11-fulfill-beverage-order)
* > Pick Up an Order [[UC12]](#use-case-12-customer-order-pickup)
* > Create Barista Credentials [[UC13]](#use-case-13-create-barista-account)
* > View Order History [[UC14]](#use-case-14-view-order-history)


# Use Case 2: Customer Account Creation
A user creates an account to authenticate into CoffeeMaker.
### Preconditions
A user selected Sign Up from the main menu.[[UC1]](#use-case-1-display-menu)

### Main Flow
3. A user fills out the following form fields:
* >  Username
* > Password
4. A user selects the submit button
5. The user is returned to the main menu without being logged in.

### Alternative Flows
> **[Invalid username]** An account username must be in the format of an email. Any invalid username should display an error to the user for changes.

> **[Invalid password]** An account password must be at least 8 characters long, with at least one special character. Any invalid password should display an error to the user for changes.

> **[Existing Account]** If a user with the given username already exists, an error is displayed and the user is returned to the form for changes.


# Use Case 3: Account Login

A user logs into their account in CoffeeMaker and is authenticated.

### Preconditions
A user selected Sign In from the main menu.[[UC1]](#use-case-1-display-menu)
User previously has an account in CoffeeMaker.[[UC2]](#use-case-2-customer-account-creation)

### Main Flow
1. A user enters the appropriate credentials, including:
* > Username
* > Password
2. A user selects the login button
3. User is returned to the main menu while being logged in with proper authorization. [Account Not Found][Manager login][Barista login][Customer login]

### Alternative Flows
> **[Account Not Found]** The account credentials provided do not match an account in the CoffeeMaker system. The user is displayed a message indicating incorrect password, and is returned to the form for changes.

> **[Manager login]** The account credentials match the account of a Manager in the CoffeeMaker system. The user is displayed the following options in the application Add Recipe, Delete Recipe, Edit Recipe, Add Inventory, View Orders, Fulfill Orders, Create Barista Account, and View Order History.

> **[Barista login]** The account credentials match the account of a Barista in the CoffeeMaker system. The user is displayed the following options in the application View Orders, Fulfill Orders, and Add Inventory..

> **[Customer login]** The account credentials match the account of a Customer in the CoffeMaker system. The user is displayed the following options Order Coffee and View Orders.

# Use Case 4: Add Recipe
### Preconditions
A user logged in as a manager [[UC3]](#use-case-3-account-login)
A barista selected the Add Recipe option from the menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. A manager selects the option to add a recipe.
2. The manager enters the name and price of the recipe, and the units of each ingredient [[Add Ingredient]](#use-case-4-add-recipe) [[Remove Ingredient]](#use-case-4-add-recipe) [[Edit Units]](#use-case-4-add-recipe) that make up the recipe [[Too Many]](#use-case-4-add-recipe) [[Invalid Price]](#use-case-4-add-recipe) [[Invalid Unit]](#use-case-4-add-recipe) [[Duplicate]](#use-case-4-add-recipe) [[No Ingredients]](#use-case-4-add-recipe).
3. The manager returns to the main menu [[UC1]](#use-case-1-display-menu).
### Subflows
> **[Add Ingredient]** A manager can select a new ingredient to add to the recipe.

> **[Remove Ingredient]** A manager can remove an ingredient in the recipe.

> [Edit Units] A manager can provide a unit for the ingredient [[Invalid Unit]]().

### Alternative Flows
> **[Too Many]** If there are already three recipes in the system, then a new recipe may not be added. An error message is printed, and the recipe is not added.

> **[Invalid Price]** The price must be a positive integer. If the price is not a positive integer then, an error message is printed, and the user is returned to the form to edit. The recipe is not added.

> **[Invalid Unit]** The units of coffee, sugar, milk, and chocolate must be positive integers. If the unit value on any of the ingredients is not a positive integer, an error message is printed, and the user is returned to the form to edit. The recipe is not added.
> **[Duplicate]** If the name of the new recipe already exists in a recipe in the system, an error message is printed, and the user is returned to the form to edit. The recipe is not added.

> **[No Ingredients]** If the recipe has no ingredients, then an error message is printed, and the user is returned to the form to edit. The recipe is not added.



# Use Case 5: Delete Recipe
### Preconditions
A user logged in as a manager [[UC3]](#use-case-3-account-login)
Manager selected the Delete Recipe option from the menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. The manager will be shown a list of all recipes in the system.
2. The manager may select one or more recipes that they want to delete.
3. The manager selects the option to delete the recipes.
4. The selected recipes are deleted and a success message is displayed [[Cannot Delete]]().
5. The manager returns to the main menu [[UC1]](#use-case-1-display-menu).

### Alternative Flows
> **[Cannot Delete]** If the recipe is deleted by a concurrent user before it’s selected for deletion, an error message is printed and the user is returned to the delete recipe page with an updated list of recipes.


# Use Case 6: Edit Recipe
### Preconditions
A user logged in as a manager [[UC3]](#use-case-3-account-login)
Manager selected the Edit Recipe option from the menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. The manager will be shown a list of all recipes in the system.
2. The manager may select one recipe that they want to edit [E1].
3. After selecting a recipe, the form will be pre-filled with all existing values (price and units of all ingredients) for the selected recipe.
4. The manager edits the price and the ingredients [[Add Ingredient]]() [[Remove Ingredient]]() [[Edit Units]]() that make up the recipe [[Cannot Edit]]() [[Invalid Price]]() [[No Ingredients]]().
5. The manager returns to the main menu [[UC1]](#use-case-1-display-menu).
### Subflows
* > **[Add Ingredient]** A user can select a new ingredient to add to the recipe.

* > **Remove Ingredient]** A user can remove an ingredient in the recipe.

* >[Edit Units] A user can provide a unit for the ingredient [[Invalid Unit]]().
### Alternative Flows
> **[Cannot Edit]** If the recipe is deleted by a concurrent user before it’s selected for edit, an error message is printed and the user is returned to the edit recipe page with an updated list of recipes.

> **[Invalid Price]** The price must be a positive integer. If the price is not a positive integer then, an error message is printed, and the user is returned to the form to edit. The recipe is not added.

> **[Invalid Unit]** The units of coffee, sugar, milk, and chocolate must be positive integers. If the unit value on any of the ingredients is not a positive integer, an error message is printed, and the user is returned to the form to edit. The recipe is not added.

> **[No Ingredients]** If the recipe has no ingredients, then an error message is printed, and the user is returned to the form to edit. The recipe is not added.



# Use Case 7: Add Inventory
### Preconditions
A user logged in as a staff [[UC3]](#use-case-3-account-login)
User selected the Add Inventory option from the menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. The staff will be shown a listing of the current inventory of ingredients in the CoffeeMaker.
2. The staff enters the amount of inventory to add for each ingredient [[Invalid Unit]]().
3. The current inventory values are updated after inventory is added.
4. The staff returns to the main menu [[UC1]](#use-case-1-display-menu).

### Alternative Flows
> **[Invalid Unit]** The units of the ingredients must be positive integers. If the unit value on any of the ingredients is not an integer, an error message is printed, and the user is returned to the form to edit. No inventory is added.



# Use Case 8: Order Beverage
### Preconditions
User selected the Order Beverage option from the menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. The user will select the beverage they want to purchase.
2. The user will enters the amount of money they will use to purchase the beverage.
3. The user requests the beverage.
4. The system will check if there is enough money to pay for the beverage [[Insufficient Payment]]() [[Invalid Payment]]().
5. If there are enough ingredients and the money paid is sufficient, the ingredients to make the purchased beverage will be removed from the inventory.
6. A message indicating that the beverage is ready and the user’s change will be displayed. [Anonymous Order]
7. The user may return to the main menu [[UC1]](#use-case-1-display-menu).

### Alternative Flows

> **[Insufficient Payment]** If the user does not enter enough money, an error message is printed, their money will be returned, and the user will be returned to the purchase beverage page. No inventory is used.

> **[Invalid Payment]** If the payment entered is not numeric or not an integer, an error message is printed, the user’s money will be returned (if the input was numeric), and the user will be returned to the purchase beverage page. No inventory is used.



# Use Case 9: Add Ingredients
### Preconditions
A user logged in as a staff [[UC3]](#use-case-3-account-login)
Staff selected the Add Ingredients option from the menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. The staff will enters a name for the ingredient.

2. The staff will enters the initial amount of ingredient in the system inventory.

3. The staff clicks add ingredient [[Invalid Unit]]() [[Duplicate]]().

4. The staff may enter another ingredient or return to the main menu [[UC1]](#use-case-1-display-menu).

### Alternative Flows
> **[Invalid Unit]** The units of the ingredient must be positive integers. If the unit value is not an integer, an error message is printed, and the user is returned to the form to edit. No ingredient or inventory is added.

> **[Duplicate]** If the name of the new ingredient already exists in the system, an error message is printed, and the user is returned to the form to edit. No ingredient or inventory is added.

# Use Case 10: View Beverage Orders
A staff member can view current beverage orders.

### Preconditions
User selected View Orders option from the menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. The user is shown a overview list of all orders


# Use Case 11: Fulfill Beverage Order
A staff member can fulfill a pending beverage order

### Preconditions
A user opened the View Orders view[[UC10]](#use-case-10-view-beverage-orders)

### Main Flow
1. A user selects the Fulfill button for the appropriate order. If another barista has already fulfilled this order [[Already Fulfilled]](). If there is not enough ingredients to fulfill the order [[Insufficient Ingredients]]().
2. A user is returned to the updated list of pending beverage orders

### Alternative Flows

> **[Insufficient Ingredients]** If there is not enough inventory to make the beverage, an error message is printed, the user’s money will be returned, and the user will be returned to the purchase beverage page. No inventory is used.

> **[Already Fulfilled]** The order has already been fulfilled by another user. Display an error to the user and return to the list of orders.


# Use Case 12: Pick Up an Order

### Preconditions 
A staff member has fulfilled a drink order [[UC11]](#use-case-11-fulfill-beverage-orders)

### Main Flow
1. A customer logs in to the application
2. The customer selects to view their order
3. The customer can then select to pick up their order [Anonymous Order]




# Use Case 13: Create Barista Account

### Preconditions
A user logged in as a manager [[UC3]](#use-case-3-account-login)
User selected Create Barista Credentials from menu [[UC1]](#use-case-1-display-menu)

### Main Flow
1. The manager enters values for the following fields:
* Username
* Password
2. The manager clicks the submit form button.
3. The manager is displayed a success message and returned back to the menu.[[UC1]](#use-case-1-display-menu)

### Alternative Flows
> **[Existing Account]** An account with that username already exists in the system. Display an error to the user and return to the list of orders.

# Use Case 14: View Order History

### Preconditions
A user has logged in as a manager. [[UC3]](#use-case-3-account-login)

### Main Flow
1. The manager selects the "View Order History" link.
2. A table of the orders the system has processed are presented to the user.


# Nonfunctional Requirements
* The system shall have a clear UI with clear and identifiable buttons and links in the frontend of the application
* Credentials (usernames and passwords) will be stored in a database and protect user privacy
* Order state changes should be processed in 3 seconds so that customers can view the progress of their order

# Constraints
* Java language will primarily be used for Coffeemaker
* MYSQL will be used as the database for CoffeeMaker and its data
* CofeeMaker's frontend will use AngularJS 1.0 for the view and data model of the front end browser.
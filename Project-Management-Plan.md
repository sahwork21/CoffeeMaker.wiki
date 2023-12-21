## Introduction
Updated during each iteration of the lab.
A finished product for the entire project contains the following:
* Sufficient branch and statement coverage for unit tests
* Completed system testing where expected and actual output match
* Use Cases completed for the ability to order a recipe as a customer and log in to the different roles in the system (Customer, Manager, Barista)

The added functionality divides the uses of the system by the users to prevent customers from changing recipes and inventory. Orders also allow us to manage the coffee-making process and the status of an order from customer ordering to pick up of the recipe.

## Feature Based Roles
The teams will be broken into two parts the frontend and the backend parts of the project. For iteration 1 we will have 2 members on the frontend and 3 on the backend.

* Frontend display/report - Julian
* Frontend data entry - Brian
* Backend - Beck, Sean, and Yashodev

Teams are subject to change as the demands of the project change and the iterations change from 1 to 2.

## Process Plan
Issues will be used to keep track of the progress of the project. Wiki pages should also be used to keep track of the tasks and their associated issues. Pull requests will need to be checked and approved by a member of the other team. Try to update other people on the progress of issues on the team Discord, so teammates are aware of the project's progress.

## Development Plan
Iteration 1 - Complete the user roles and extra credit for subclasses from Staff class. UI changes and enhancements for the user role authentication. Complete the Privacy Policy extra credit.
Iteration 2 - Complete the orders class and the state machine for the order. This should allow different users to move the order from ordered -> making -> finished.

The process should begin by creating proper documentation with the backend, frontend, dynamic, and endpoint designs. Once the design is completed we can move on to the implementation parts of the design. Units should be tested for proper coverage and function. Pull requests should go to development and be approved by the other team.

Branches follow the naming of unityid/UseCase-description-of-tasks

At the end of each iteration the final contents of the use case should be in the main branch for deployment before the deadline of **Wednesday 11:45 pm**

We plan to complete the design and implementation of user roles and extra credit for the division of staff during iteration 1 of the project. We plan to complete the design and implementation of the ability to order a beverage and the states that exist for an order containing a drink and include the anonymous orders and order history extra credit.

The following extra credit assignments are also planned to be designed and implemented


* Additional User Role - 30 points

* Order History - 20 points

* Privacy Policy - 20 points

* UI Enhancements - 20 points

## Iteration 1A
The focus of this iteration is on the user roles. User roles will come from a User class that contains the username and password for the user. It also contains an Enumerated type of Role which determines if the user is a Customer, Manager, or Barista. Enums are used since an enumeration can restrict the users to only have the 3 roles that we want to support. The objects will be saved with a username, hashed password, id, and roleType. These roles will be expanded on with subclasses of User being Customer and Staff. The class hierarchy will provide functions for managing orders later on and supporting any new functions that only go to Customers or Staff.

The API for the User class will focus on getting the user with GET to log in to verify their credentials are correct and creating the user with a POST operation on account creation. 

The most important change in the front end is a login page that allows new people to make an account. The front end will have to include a new page to allow the Manager-type user to create Staff-type users. It will also have to use different index pages depending on the roleType of the user, features like creating recipes or editing them should be hidden for Customers. Managers should also be the only ones able to view order history and management of recipes. Each specific homepage has its own unique functions and layout.

## Iteration 1B
This iteration we implemented the user roles with a class hierarchy stemming from AbstractUser. Each user has a username, password, and a role enumerated type (CUSTOMER, MANAGER, BARISTA). The role determines what HTML pages and privileges the user has in the system when they behave properly. The AbstractUser class also has three child classes where Customer and Staff extend AbstractUser and Manager extends Staff. These classes will eventually have their own functions and fields that further differentiate themselves. 

The Manager and Staff classes are completion of extra credit for more user roles of employees in the system. Managers can do the same things a staff member can do, but they get more privileges like viewing order history and modifying the selection of recipes. These types are differentiated by a role of either MANAGER or BARISTA which will determine their access privileges.

API calls serve the purpose of creating a user and logging a user in. For user creation, the frontend supplies the API call with a User object in the json format and saves the user if they have a role, password, and unique username. The role is determined by the page that creates the user with the signup page creating Customers and the manager baristas page creating Staff and Managers. The login call attaches the username and password to the call /users and checks if the username is linked to a user and if they have the right password. Logging in is done through the signin page that is shown on Project Startup. The last call related to users was for listing out all the Staff type objects saved to the database. This is for the Manager to monitor and create new Staff members of type Barista.

The frontend uses the Tailwind open-source CSS library to create a high-quality UI. This fulfills the extra credit for UI enhancements that we set to complete. The application starts by loading the signin page. Users can either signin or create a new Customer account then login. After logging in the proper home page will be displayed depending on the role of the user within the system. After signing in the JavaScript uses the sessionStore method to create a mapping between the username and raw password of the user to keep them logged in and display any dynamic information. This information should only persist within the tab.

## Iteration 2A
The focus of this iteration is orders, the user guide, and extra credit elements design. 

Orders will be represented by a Java object that has a bidirectional relationship with a Customer. Orders also have a state that determines if they are ready to be made, ready to pick up, or in the history of orders. Orders also have a Recipe linked to them that will modify the inventory and take in a price amount when the orders are ordered or made. Once an order has been picked up its lifecycle is over and it moves into the order history. Once in order history the managers in the system can view the information. 

API will be used to display orders a user has made, orders a barista needs to fulfill, and historical orders for managers. API endpoints will also edit the state of orders to move them from the beginning to the end of their lifecycles. These API calls will be made depending on the user role and the homepage options presented to the user.

Orders will allow the system to make money and make recipes which is a key function of the system. Managers want to view the order history, so they can gather information on the history of which recipes are most popular and what ingredients are needed. Baristas need to view orders and fulfill them to do their job. Customers need to view and make orders, so they can monitor the progress of the coffee they want to have.

The frontend design will focus on the orders and how each role will interact with the orders. Managers should be able to see the history of orders in a way that conveys some meaningful information. Baristas can see a queue of orders that need to be fulfilled by clicking some button to notify the customer their order is done. A customer's orders will show the progress of orders and if they are done or still being made. 

Ordering should also be simple with a user selecting a recipe and inputting a price. Recipes should be displayed with pricing and name information only. The customer kind of expects there to always be enough ingredients to make their coffee.

## Iteration 2B

### Completed Tasks
In this iteration we implemented the models and API endpoints for users in the backend. We also implemented the javascript and HTML pages, order history, user orders, and fulfill orders, related to orders in the frontend.

Orders were implemented as simple objects called CustomerRequest that have an ID, state, recipe, and Customer. The customer class was also updated to include a list of CustomerRequests made by the customer. These representations of orders will stay in the customer's list until they are picked up and moved into the history of all orders. CustomerRequests that have reached the HISTORY state will stay in history of orders for managers to view. These orders will be removed from the customer's list of orders but the order will still maintain the customer class as not null. This is how information will be collected on the user and it is defined in the privacy policy.

Moving orders from state to state will be completed by the API endpoints. These endpoints will create orders on a customer account, fulfill them on a barista account, and then pick them up with the matching customer account. Once the order is picked up it will remain in order history until that history is deleted. Orders will also be able to be displayed by baristas when they are in the UNFULFILLED state. Calls to fulfill orders will be done by button clicks. These calls will change the inventory with the order's recipe on fulfillment.

The frontend went through more UI enhancements for the pages to add recipes, edit recipes, add ingredients, and add inventory. These changes should make the system more accessible and easier to use. Javascript is also implemented to make proper API calls for users depending on their role.

Documentation added during this iteration include the User guide, Developer guide, and Privacy Policy.

### Implementation Decisions Iteration 2B

The implementation of the orders class is different from what was planned in the design. Orders are called CustomerRequest in the model folder. The relationships between the CustomerRequest and its recipe is also different. Instead of keeping the recipe object inside the CustomerRequest it will carry the name of the recipe. This name field can be used to display what was ordered and make recipes since the API call only requires a name. CustomerRequest objects will also carry a payment field with them that will be used to make coffee during the order fulfillment process.

The API operation to login has now been replaced with a POST operation of /users/login/username with a request body of the password. The post operation was used over the get operation since we can further obscure passwords and make API calls with parameters and get users back.

## Final Delivery

### Backend

The project delivered the main requirements we were asked to fulfill. The user roles are determined by an enumeration and a child class of the AbstractUser parent class. Orders are represented by the class CustomerRequest which moves orders between states. A list of CustomerRequest objects i contained by a Customer class. The orders are added to the customer's list . The high level models worked as intended.

Some of the changes were the relation between the CustomerRequest class and the Recipe. Instead of storing a whole Recipe object as a field in CustomerRequest we used the recipe's name. We chose to use the recipe's name as a field in an order. The recipe name was used for API operations like making coffee. CustomerRequest could have also done something similar with its owner being represented with a username only instead of using the whole object.

For the API operations, we had to modify logins. Instead of using get requests to log in and get users we decided to use a post request since you ca provide a request body and return JSON objects.

### Frontend

The webpages look similar to the wireframes and function as intended. However, the UI was enhanced by filling in empty boxes on wireframes with detailed images that made the webpage look much better. Another change that the wireframe did not account for is mobile support which the application is capable of. 

Some other visual enhancements include showing detailed order history. The application displays the three most popular orders and what percentage of orders they compose in a pie chart. The order history also shows a bar graph for the number of orders that occurred vs the hour of the order. Unlike the wireframe, we did not include the barista who fulfilled an order, but that change would only require a new field for the CustomerRequest class. 

### Reflection of development

The project completed the necessary functions that were required of the team. We also believe that the UI is easily understandable and accessible for lots of users. However, there is still room for the application to be enhanced. We followed the design as closely as possible with slight deviations. We also implemented this software in a way we all agreed on.

We made sure to practice the proper software development process of Requirements -> Design -> Inspection -> Java, JavaScript, and HTML Implementation -> Unit tests -> Javascript API implementation -> System Tests. We made sure to implement the system in a scrum-style development by focusing on a use case per iteration. We also implemented the frontend and backend elements simultaneously. Once the API endpoints were created, we began combining the frontend and backend with these API calls. The frontend team was also able to make good-looking pages before API endpoints existed with dummy data that represented what real data would look like. 
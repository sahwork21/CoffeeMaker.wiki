## UML Model Design Changes

We implemented the CustomerRequest class differently from the design. The Order class is called CustomerRequest and has an added field called placedAt which is a String representing the time of the order's placement. The has-a association between CustomerRequest and Recipe class was removed and instead replaced with a String of the recipe name. The recipe could be accessed on make coffee API operations by using this String instead of the whole Recipe object. The CustomerRequest also has a payment field which is used for the makeCoffee API endpoint.

The repository class for CustomerRequest had a method added called findByStatus() which returns a list of orders in a certain state.

## Sequence Diagram Changes

The account creation is different by using a method called create instead of save. Create is responsible for encrypting passwords, and save is responsible for updating a user with things like their orders list.

Ordering coffee has its check for sufficient ingredients moved to the barista fulfillment process instead of the customer order process.

## API Design Changes

The API login call changed from a POST call to a GET request since POST operations allow form data to be sent and JSON objects to be returned. Some private classes were also created to serve as forms so that multiple parameters could be input into the API operations. Some of the returned JSON objects for an order may also include only the recipe name instead of the recipe object.

## Frontend Design Changes

The frontend displays more descriptive error messages for invalid inputs. The login screen will tell the user they have an invalid username or password if they enter invalid credentials. 

The barista page will tell the user there are not enough ingredients to fulfill an order. These checks for ingredients are done with the makeCoffee API endpoint call that uses a CustomerRequest's price and recipe to complete an order.

## Requirements Changes

The requirement to view order history has changed. Instead of showing a simple table of all orders more information like a pie chart of the most popular recipes and a bar graph of the time for orders.

The Use Case to fulfill an order is now the part of the system that checks for sufficient ingredients to fulfill an order. We moved this check to order fulfillment since users expect that an item has enough ingredients to complete the order.

The system also has inconsistent polling and may take a page refresh to view a change in orders for a customer or barista.

## System Test Plan

The alternate flows for the login page displays more descriptive messages telling the user that the entered username or password is invalid. Ordering coffee as a customer also has more display messages for insufficient funds. The barista page also has an alternate flow for insufficient inventory.



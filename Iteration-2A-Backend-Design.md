## UML Diagram

![](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/yannare/UML_updatedOrders/CoffeeMaker/images/UMLDiagramUpdatedOrders.png)

### DESCRIPTION:

Order Class - This class represents an order and likely contains attributes such as order ID, customer information, a list of items ordered, and the status of the order (e.g., new, in progress, fulfilled, etc.). It will also include methods to manipulate these attributes.

Order Controller - The controller class is responsible for handling incoming HTTP requests related to orders. It interacts with services to process data and return responses to the client.

Order Service - The service class encapsulates the business logic associated with orders. It would use various repositories to retrieve and store order data.

Order Repository Interface - This interface defines the data access operations that can be performed on orders, such as saving an order, finding an order by ID, etc. It is implemented by the class that interacts with the database.
## Sequence Diagram

### Ordering
![](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/main/CoffeeMaker/images/OrderingSequenceDiagram.png)

When you order you need access to the services and repositories of orders, customers, and recipes. You need to access the recipes to make sure a valid and up-to-date recipe is being ordered. You need to access customers to make sure an actual customer is ordering. You need access to the order class to save the order into the database.

### Switching an order's state
![](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/main/CoffeeMaker/images/OrderStatesSequenceDiagram.png)

When an order is created, you need to be able to switch it into its ready state and eventually, its picked-up state. People need to know when they are able to come get their drinks and the employees need to know when the drinks are no longer necessary to worry about. To do this you just need access to the order repository and service to switch the state in the database.
## API Endpoint
Changes to the design can be found at the bottom of the pdf. Just keep scrolling you will get there.

[API Endpoint Design](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/2d1a2ec5c84cf6f57311e98566dacc22ba9afd7b/CoffeeMaker/endpointdesign/EndpointDesign.pdf)

### Description
The Order class will be the major addition for this iteration of the project. The major functions related to the orders are creating orders and processing them from start to finish. Viewing the orders will also be important since staff members must see all incomplete orders and customers must see their orders that are incomplete or ready to be picked up. Managers will also be able to view all the orders that have been completed and picked up to view the history of all orders. API endpoints will also be responsible for processing orders and moving them from state to state.

Creating orders can be done by inputting JSON object of a user and a recipe for a POST operation. The Order will then be saved with the associated user, recipe, and the state "In Progress". A PUT call on an order will move it from state to state until it reaches the "Done" state. In this state, the Order will be removed from the customer's list of orders and move into the order history with an associated barista user that fulfilled the order.
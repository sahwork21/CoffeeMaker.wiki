https://github.com/sahwork21/CoffeeMaker/blob/dc6fa38e769816981685091e9848b47e896fc53e/CoffeeMaker/images/AddInventoryWireframe.png
# Use Case 8 Order Beverage

### Task Flows

1. Main Flow

A user selects create new order. A user selects a beverage from the displayed list. A modal is displayed with the beverage details. The user enters a valid payment. A user selects order button. CoffeeMaker contains sufficient inventory to process order. User is displayed message 'Order successfully placed'.

2. Insufficient Inventory'

A user selects create new order. A user selects a beverage from the displayed list. A modal is displayed with the beverage details. The user enters a valid payment. A user selects order button. CoffeeMaker does not contain sufficient inventory to process order. User is displayed message 'Out of stock, please select other beverage'.

3. Insufficient Payment

A user selects create new order. A user selects a beverage from the displayed list. A modal is displayed with the beverage details. The user enters an invalid payment. A user selects order button.  User is displayed message 'Insufficient payment.'.

![](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/main/CoffeeMaker/images/UC8-OrderBeverage-Wireframe.png?raw=true)

### Updated Design
The final design of the order beverage flow largely reflects the original design. This includes the styling and positioning of the modal and its elements. The positioning of the error message also remained the same. 
<img width="1728" alt="Screenshot 2023-12-04 at 2 39 05 PM" src="https://media.github.ncsu.edu/user/26188/files/ad4d0f15-9f57-458c-a0d0-7cbd34e0d967">


# Use Case 11 Fulfill Beverage Order

### Task Flows

1. Main Flow
A barista views current pending orders in CoffeeMaker. A barista selects fulfill order for a specific order. The list of orders is updated to reflect the new updated pending orders.
2. Already Fulfilled
A barista views current pending orders in CoffeeMaker. A barista selects fulfill order for a specific order. The order has been fulfilled by a other barista. The barista is displayed an error. The list of orders is updated to reflect the new updated pending orders.

![](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/jmadrig/Iteration-2A-Design/CoffeeMaker/images/UC11-FulfillOrder-Wireframe.png?raw=true)

### Updated Design
Final design largely represents the original design. The order view for a barista has a few final changes. In the final design, the display of the price was omitted from the order. This is because it was decided that this was unnecessary information to be displayed for the barista. Secondly, a design choice was decided on limiting the number of beverages in an order to one. Therefore, only one item will ever be listed in the order. 
<img width="1728" alt="Screenshot 2023-12-04 at 2 41 23 PM" src="https://media.github.ncsu.edu/user/26188/files/58d278f6-d0db-4f23-97d4-b6851b476b6b">


# Use Case 12 Pickup an Order

### Task Flows

1. Main Flow

A customer views their current pending orders. A customer selects 'Picked Up' button for a specific order. The list of orders is updated to refelect new pending orders.

![](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/jmadrig/Iteration-2A-Design/CoffeeMaker/images/UC12-Pickup-order-Wireframe.png?raw=true)

### Updated Design
The styling and positioning of elements largely remained the same from the original design to the final design. There are a few changes to the design. Price, Ordered by, and Fulfilled by, were all omitted. This was because it was decided such information was unnecessary for the customer. Furthermore, The naming of the status display and the pickup button were changed to improve the appearance of the webpage.  
<img width="1728" alt="Screenshot 2023-12-04 at 2 44 11 PM" src="https://media.github.ncsu.edu/user/26188/files/1f801079-1bd8-45f1-9b45-fd862b64bb26">


# Use Case 14 View Order History

### Task Flows

1. Main Flow

A manager selects 'view order history' from the main menu. The browser redirects to a webpage displaying all orders in the CoffeeMaker system.

![](https://github.ncsu.edu/engr-csc326-fall2023/csc326-OBP-201-1/blob/jmadrig/Iteration-2A-Design/CoffeeMaker/images/UC14-Order-History-Wireframe.png?raw=true)

### Updated Design
The order history webpage largely remained the same from the original design. Minor changes include omitting fulfilled by and price of each order in the order listings. One larger change also includes the pie chart based on the top 3 most popular beverages. This is accompanied by the bar chart displaying the most popular hourly times for CoffeeMaker. 

<img width="1728" alt="Screenshot 2023-12-04 at 2 47 39 PM" src="https://media.github.ncsu.edu/user/26188/files/6b828c7f-1008-4467-8fef-879167c8da69">


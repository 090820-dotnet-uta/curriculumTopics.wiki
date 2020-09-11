# project 0: store application
DUE September 22, 2020 Arlington .NET / Mark Moore

You will be creating a "Store Application" for a store type of your choosing (i.e. a chain of grocery stores, a chain or jewelry stores, clothing, skateboards, etc). You will have a very basic console user interface that allows the user to log in, choose a store from a list of locations, view all the available products of that store, fill a cart with a user-chosen number of products, and then check out. The user will be able to view only their own past orders but a history of orders of any one specific location. You do not need to include an admin access. Assume any user can do/view these things. Upon log-out, the program will not quit but allow another user to log in. On the log-in page there will be the option to quit the program.

Please put thought into following SOLID principles. I will be looking for modularization of methods and creation of classes to handle logically related functionality. 

## functionality
* place orders to store locations for customers
* add a new customer
* search customers by name
* display details of an order
* display all order history of a store location
* display all order history of a customer
* input validation
* exception handling
* persistent data; no hardcoding of data.(prices, customers, order history, etc.)
* (optional: order history can be sorted by earliest, latest, cheapest, most expensive)
* (optional: get a suggested order for a customer based on his order history)
* (optional: display some statistics based on order history)
* (optional: deserialize data from disk) [optional]
* (optional: serialize data to disk) [optional]

## design
* use EF Core (either database-first approach or code-first approach)
* use a DB in third normal form
* don't use public fields(use Properties to access private fields.)
* prevent values that are out of range in a logical way.
* define and use at least one interface
* (+5 pts BONUS) use an eventHandler with at least 3 methods.

### core / domain / business logic
* class library
* contains all business logic
* contains domain classes (customer, order, store, product, etc.)
* documentation with `<summary>` XML comments on all public types and members (optional: `<params>` and `<return>`)
* (recommended: has no dependency on UI, data access, or any input/output considerations)

#### customer
* has ID number, first name, last name, etc.
* (optional: has a default store location to order from)

#### order
* has a store location
* has a customer
* has an order time (when the order was placed)
* can contain multiple different products in the same order
* rejects orders with unreasonably high product quantities
* (optional: some additional business rules, like special deals)

#### location
* has an inventory
* inventory decreases when orders are accepted
* rejects orders that cannot be fulfilled with remaining inventory
* (optional: for at least one product, more than one inventory item decrements when ordering that product)

#### product
* Has a name
* has appropriate descriptive properties

### user interface
* interactive console application
* has only display and input related code
* THIS IS A LOW-PRIORITY COMPONENT. It will be replaced when we move to project 1.

### data access (recommended)
* class library
* recommended separate project for data access code using EF Core
* contains data access logic but no business logic
* use repository pattern for separation of concerns

### test
* at least 10 test methods
* focus on unit testing business logic; testing the console app is low priority because it will be replaced with the WebUI.
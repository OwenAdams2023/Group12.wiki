## User Story 1: Account Registration
New users can register for an account by putting in their information and their request will be sent to the admin for approval.

**Functional Requirements:**

* The system shall provide an option on the web page to create an account.

* The new user shall put in information including username, email, phone number, password, address, and their card information.

* The system shall then forward the account approval request to the admin account.


## User Story 2: Account Login/Logout
Users with approved accounts can login to their account and access the website by putting in their login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing their respective login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and user will be prompted to enter their information again.


## User Story 3: Search Product
Users can search for products on the website using specific identifiers.

**Functional Requirements:**

* The user shall be able to access a search bar on the homepage to search for products.

* The user shall be able to search products using identifiers like name, brand, type, or a combination of those.


## User Story 4: Compare Product
Users can compare the price of similar products on the website that they are interested in.

**Functional Requirements:**

* The user shall be able to click on a product and access the compare button.

* The system shall provide a list of similar products based on the type and show the price they are listed at.


## User Story 5: Buy Product
Users can add products to the cart, remove products from the cart and checkout products that they want to buy from the cart.

**Functional Requirements:**

* The system shall allow the user to click on a product and provide an option to add it to the cart for checkout.

* Adding an item in the cart shall remove the product from inventory database and add it to the Cart database reserving a product for the users until they checkout.

* The system shall allow the user to click on a product in the cart and provide an option to remove it from the cart.

* Removing an item from the cart shall remove the product from cart database and add it back to the inventory database.

* The system shall allow the user to click on a product in the cart and provide an option for checkout.

* Checking out an item in the cart shall remove the product from inventory database and/or cart database and move it to a shipping database, reserving the product for the customer while they have it in their cart.

* The system shall move the account information to the corresponding shipping database and associate it with the user’s account ID.


## User Story 6: Return Product
Users can return the products they buy from the website and get a refund.

**Functional Requirements:**

* The user shall be able to access the history of bought products on the website.

* Upon clicking the desired product, the system shall provide an option to return it.

* The system shall initiate a return order upon entering user information like name, phone number, email address and order ID.

* Once the return order is initiated, the user shall be able to see the shipping information for the seller warehouse.

* Once the returned product has been received by the seller warehouse, the seller shall return payment to the buyer.
# Admin
## User Story 1 : User Login

Admin can login securely using their registered credentials. The system should perform authentication based on login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing admin login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and the user will be prompted to enter their information again.

***
### Steps
1) On the top Navigation Bar click log in
2) Once the correct credentials have been placed it will allow you to log into Sneak Peek


## User Story 2: Approve Deny Accounts

Admin has the privilege to manage new accounts on the platform. They should be able to view new account requests and approve or deny account creation.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new account creation requests. The requests shall be categorized as “Buyer account” and “Seller account” accordingly and listed in ascending order based on date of request.

* The system shall allow admin to click on each request and be able to see the information the user put in during registration of account including name, email, address, ID, and validate the account in their own discretion.

* The system shall allow the admin to approve the creation of account by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the creation of account by clicking the “Reject” button on the page.
***
### Steps


## User Story 3: Approve Deny Products
Admin has privilege to manage posting of new products on the platform. They should be able to view new product requests and approve or deny it.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new product requests ordered in ascending order based on the date of request.

* The system shall allow the admin to click on each request and view the product information registered by the seller including shoe style, product image, price, quantity, size, and color.

* The system shall allow the admin to approve the product to be posted on the website by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the product to be posted on the website by clicking the “Reject” button on the page.

* The system shall immediately post the product listing on the website upon approval by the admin.
***
### Steps


## User Story 4: Approve Deny Modifications

Admin has privilege to approve or deny the modifications made by the seller on product listings on the e-commerce website.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new modifications approval requests ordered in ascending order based on the date of request.

* The system shall allow the admin to click on each request and view the product information changes by registered by the seller including shoe style, product image, price, quantity, size, and color.

* The system shall allow the admin to approve the product to be posted on the website by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the product to be posted on the website by clicking the “Reject” button on the page.

* The system shall immediately post the product listing on the website upon approval by the admin.
***
### Steps


## User Story 5: Access Account Information
Admin has privilege to access the account information of both buyer and seller accounts on the e-commerce website.

**Functional Requirements:**

* The admin shall have an accessible page on the website with the user database.

* The system shall allow the admin to search for a user based on their information like username or email and display a list of possible matches.

* The system shall allow the admin to click on a user and view their information like name, user ID and email address.

* For seller accounts, the admin shall further be able to see their product listing history and income through the website.

* For buyer accounts, the admin shall further be able to see their order history.
***
### Steps



# Buyer
## User Story 1: Account Registration
New users can register for an account by putting in their information and their request will be sent to the admin for approval.

**Functional Requirements:**

* The system shall provide an option on the web page to create an account.

* The new user shall put in information including username, email, phone number, password, address, and their card information.

* The system shall then forward the account approval request to the admin account.
***
### Steps
1) On the top Navigation Bar there is a tab called "Registration", click it.
2) Once onto the page fill out the correct information in order to register the account.


## User Story 2: Account Login/Logout
Users with approved accounts can login to their account and access the website by putting in their login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing their respective login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and user will be prompted to enter their information again.
***
### Steps
LOG IN
1) On the top Navigation bar there will be a log in button.
2) Once added the correct information for your account you will be given access into Sneak Peek.

LOG OUT
1) On the top Navigation bar there will be a button to log out.
2) Once clicked you have been successfully logged out of your account.


## User Story 3: Search Product
Users can search for products on the website using specific identifiers.

**Functional Requirements:**

* The user shall be able to access a search bar on the homepage to search for products.

* The user shall be able to search products using identifiers like name, brand, type, or a combination of those.
***
### Steps
1) On the top of the Navigation Bar click the search button
2) In the search bar that says "Search for product" Type in a keyword with what you are looking for
3) Click search and there will be a product with the associated key word


## User Story 4: Compare Product
Users can compare the price of similar products on the website that they are interested in.

**Functional Requirements:**

* The user shall be able to click on a product and access the compare button.

* The system shall provide a list of similar products based on the type and show the price they are listed at.
***
### Steps
1)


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
***
### Steps
1) Click on the item for purchase
2) Add it to your cart
3) Once in the cart you will see a list of all the items for purchase as well as the total amount of your cart
4) Click the check out button


## User Story 6: Return Product
Users can return the products they buy from the website and get a refund.

**Functional Requirements:**

* The user shall be able to access the history of bought products on the website.

* Upon clicking the desired product, the system shall provide an option to return it.

* The system shall initiate a return order upon entering user information like name, phone number, email address and order ID.

* Once the return order is initiated, the user shall be able to see the shipping information for the seller warehouse.

* Once the returned product has been received by the seller warehouse, the seller shall return payment to the buyer.
***
### Steps
1) On the Navigation Bar click the Order History
2) Here you will see any previous purchases
3) Here you will find your Order ID as well 
4) Click on return order where you will fill out a question about why you would like to return 
5) Return Confirmation


# Seller
## User Story 1: Account Registration
New users can register for an account by putting in their information and their request will be sent to the admin for approval.

**Functional Requirements:**

* The system shall provide an option on the web page to create an account.

* The new user shall put in information including username, email, phone number, password, address, and their card information.

* The system shall then forward the account approval request to the admin account.
***
### Steps
1) On the top Navigation bar there will be a tab called "Register", click it.
2) Once on the registration tab there will be a drop down option to make the account as a seller
3) Once the correct credentials are input you will be able to see the account as a seller


## User Story 2: Account Login/Logout
Users with approved accounts can login to their account and access the website by putting in their login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing their respective login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and the user will be prompted to enter their information again.

* The user can see an option on the webpage to log out of the account. The system shall log them out upon confirmation and user must log back in to access the webpage.
***
### Steps
LOG IN
1) On the top Navigation bar there will be a log in button.
2) Once added the correct information for your account you will be given access into Sneak Peek.

LOG OUT
1) On the top Navigation bar there will be a button to log out.
2) Once clicked you have been successfully logged out of your account.


## User Story 3: Adding Products
Users can add products on the website for selling with the approval from the admin.

**Functional Requirements:**

* The user shall have an option on the webpage to add products for selling.

* The system shall allow the user to add information of products including name, brand, shoe style, size, color, product image, price, and quantity.

* The system shall allow the user to save the posting of product and add it to a pre-approved product database.

* The system shall forward the product approval request to the admin account.

* Upon approval from the admin, the post shall immediately be moved from the pre-approved product database to the inventory database and posted on the website.
***
### Steps
1) On the seller account on the top Navigation Bar there will be a tab to add products
2) On this page you will be instructed to fill out the necessary information as well as an image of your product
3) Once all the information is in you will hit the confirm button where you will be able to see your product on the main page


## User Story 4: Editing Product Details
Users can edit information of their posted product on the website with approval from admin.

**Functional Requirements:**

* The user shall be able to view the approved and non-approved product postings on the website.

* The system shall allow the user to add/remove or edit product information of products.
***
### Steps
1) Go to View listings on the top Navigation Bar under the Account dropdown menu
2) You will see "Delete Listing" and "Update Listing" on each product you have added
3) Click the "Update Listing" where you will be able to update and edit any and all information on the product.



## User Story 5: Receive Payment
Users can receive payment for their products sold at the website.

**Functionalities:**

* The system shall provide a page on the website where the user will be able to view the total earnings from the products sold.

* The system shall allow the user to deposit the payment to their bank account.
***
### Steps
1) On the seller account there will be a seller earnings tab
2) when clicked you will be able to see all the earnings collected from the products sold
3) Once the button at the bottom is clicked you will be able to collect the earnings that are in the wallet of the seller
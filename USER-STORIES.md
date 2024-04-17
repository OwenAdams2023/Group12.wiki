# Admin
## User Story 1 : User Login [ Accepted ]

Admin can login securely using their registered credentials. The system should perform authentication based on login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing admin login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and the user will be prompted to enter their information again.

### Steps
LOG IN

1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout".
2) You will click the log in option from that dropdown menu.
    * Output: The Login Page will pop up.
3) Once added the correct information for your account you will be given access into Sneak Peek.
    * Output: You will be navigated back to the main page.

LOG OUT
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout".
2) Click the logout button.
    * Output: A message has shown that you have been successfully logged out.
***


## User Story 2: Approve Deny Accounts [ Accepted ]

Admin has the privilege to manage new accounts on the platform. They should be able to view new account requests and approve or deny account creation.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new account creation requests. The requests shall be categorized as “Buyer account” and “Seller account” accordingly and listed in ascending order based on date of request.

* The system shall allow admin to click on each request and be able to see the information the user put in during registration of account including name, email, address, ID, and validate the account in their own discretion.

* The system shall allow the admin to approve the creation of account by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the creation of account by clicking the “Reject” button on the page.

### Steps
1) On the top Navigation bar there will be a dropdown button under "Account"
    * Output: Dropdown bar with "Profile", "Account Approval", "Product Approval".
2) You will click the Account Approval option from that dropdown menu.
    * Output: Page with all accounts pending will pop up
3) As Admin you will be able to click approve or deny accounts
    * Output: Once approved or denied the account pending will disappear with the appropriate option.
***

## User Story 3: Approve Deny Products [ Accepted ]
Admin has privilege to manage posting of new products on the platform. They should be able to view new product requests and approve or deny it.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new product requests ordered in ascending order based on the date of request.

* The system shall allow the admin to click on each request and view the product information registered by the seller including shoe style, product image, price, quantity, size, and color.

* The system shall allow the admin to approve the product to be posted on the website by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the product to be posted on the website by clicking the “Reject” button on the page.

* The system shall immediately post the product listing on the website upon approval by the admin.

### Steps
1) On the top Navigation bar there will be a dropdown button under "Account"
    * Output: Dropdown bar with "Profile", "Account Approval", "Product Approval".
2) You will click the Product Approval option from that dropdown menu.
    * Output: Page with all Products pending will pop up
3) As Admin you will be able to click approve or deny accounts
    * Output: Once approved or denied the Product pending will disappear and if approved will show up on the main page.
***

## User Story 4: Approve Deny Modifications [ Accepted ]

Admin has privilege to approve or deny the modifications made by the seller on product listings on the e-commerce website.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new modifications approval requests ordered in ascending order based on the date of request.

* The system shall allow the admin to click on each request and view the product information changes by registered by the seller including shoe style, product image, price, quantity, size, and color.

* The system shall allow the admin to approve the product to be posted on the website by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the product to be posted on the website by clicking the “Reject” button on the page.

* The system shall immediately post the product listing on the website upon approval by the admin.

### Steps
1) On the top Navigation bar there will be a dropdown button under "Account"
    * Output: Dropdown bar with "Profile", "Account Approval", "Product Approval", and "User Profiles".
2) You will click the Product Approval option from that dropdown menu.
    * Output: Page with all Products pending will pop up.
3) As Admin you will be able to click approve or deny modifications.
    * Output: Once approved or denied the Product pending will disappear and if approved will show up on the main page.
***


## User Story 5: Access Account Information [ Accepted ]
Admin has privilege to access the account information of both buyer and seller accounts on the e-commerce website.

**Functional Requirements:**

* The admin shall have an accessible page on the website with the user database.

* The system shall allow the admin to search for a user based on their information like username or email and display a list of possible matches.

* The system shall allow the admin to click on a user and view their information like name, user ID and email address.

* For seller accounts, the admin shall further be able to see their product listing history and income through the website.

* For buyer accounts, the admin shall further be able to see their order history.

### Steps
1) On the top Navigation bar there will be a dropdown button under "Account"
    * Output: Dropdown bar with "Profile", "Account Approval", "Product Approval", and "User Profiles".
2) You will click the User Profile option from that dropdown menu.
    * Output: Page with all User profiles will pop up.
***



# Buyer
## User Story 1: Account Registration [ Accepted ]
New users can register for an account by putting in their information and their request will be sent to the admin for approval.

**Functional Requirements:**

* The system shall provide an option on the web page to create an account.

* The new user shall put in information including username, email, phone number, password, address, and their card information.

* The system shall then forward the account approval request to the admin account.

### Steps
1) On the top Navigation Bar there is a tab called "Registration", click it.
    * Output: Registration Page pulls out.
2) Change the account type to the appropriate account.
    * Output: You should see a dropdown bar that says seller or buyer, here you will select buyer.
3) Once onto the page fill out the correct information in order to register the account.
    * Output: You have registered for the account and are pulled back to the main page.
***


## User Story 2: Account Login/Logout [ Accepted ]
Users with approved accounts can login to their account and access the website by putting in their login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing their respective login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and user will be prompted to enter their information again.

### Steps
LOG IN
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout".
2) You will click the log in option from that dropdown menu.
    * Output: The Login Page will pop up.
3) Once added the correct information for your account you will be given access into Sneak Peek.
    * Output: You will be navigated back to the main page.

LOG OUT
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout".
2) Click the logout button.
    * Output: A message has shown that you have been successfully logged out.
***


## User Story 3: Search Product [ Accepted ]
Users can search for products on the website using specific identifiers.

**Functional Requirements:**

* The user shall be able to access a search bar on the homepage to search for products.

* The user shall be able to search products using identifiers like name, brand, type, or a combination of those.

### Steps
1) On the top of the Navigation Bar click the search button
    * Output: once clicked you will be navigated to a search page where you will find a search bar.
2) Type in the keyword for the product you are looking for.
    * Output: The product with an associated keyword will show up.
***


## User Story 4: Compare Product [ Accepted ]
Users can compare the price of similar products on the website that they are interested in.

**Functional Requirements:**

* The user shall be able to click on a product and access the compare button.

* The system shall provide a list of similar products based on the type and show the price they are listed at.

### Steps
1) TBD
***


## User Story 5: Buy Product [ Accepted ]
Users can add products to the cart, remove products from the cart and checkout products that they want to buy from the cart.

**Functional Requirements:**

* The system shall allow the user to click on a product and provide an option to add it to the cart for checkout.

* Adding an item in the cart shall remove the product from inventory database and add it to the Cart database reserving a product for the users until they checkout.

* The system shall allow the user to click on a product in the cart and provide an option to remove it from the cart.

* Removing an item from the cart shall remove the product from cart database and add it back to the inventory database.

* The system shall allow the user to click on a product in the cart and provide an option for checkout.

* Checking out an item in the cart shall remove the product from inventory database and/or cart database and move it to a shipping database, reserving the product for the customer while they have it in their cart.

* The system shall move the account information to the corresponding shipping database and associate it with the user’s account ID.

### Steps
1) Click on the item for purchase.
    * Output: The item page will pop up where you can view all the associated aspects of the product.
2) Add it to your cart.
    * Output: The cart icon on the top right will update with the quantity of items currently in your cart.
3) Click on Cart.
    * Output: You will see a list of products that you have added to the cart as well as the total at the bottom of the screen.
4) Click the checkout button.
    * Output: You will be directed to the checkout page where you will have to fill out the required fields to completely check out. Once checked out you will see a payment successful page. Where you can navigate back to the main page.
***


## User Story 6: Return Product [ Accepted ]
Users can return the products they buy from the website and get a refund.

**Functional Requirements:**

* The user shall be able to access the history of bought products on the website.

* Upon clicking the desired product, the system shall provide an option to return it.

* The system shall initiate a return order upon entering user information like name, phone number, email address and order ID.

* Once the return order is initiated, the user shall be able to see the shipping information for the seller warehouse.

* Once the returned product has been received by the seller warehouse, the seller shall return payment to the buyer.

### Steps
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", and "Logout".
2) Click the "Order History" page.
    * Output: Here you will see any previous purchases, if nothing has been purchased then it will say that you have not purchased any items. You will see any information on your products such as "Order ID", "Quantity", "Item Name", and "Item Image".
3) Click on return order.
    * Output: You will be directed to a page where you can put in the reasoning on why you are returning the product.
4) Click confirm.
    * Output: The return confirmation page will pop up showing that you have successfully returned your order.
***


# Seller
## User Story 1: Account Registration [ Accepted ]
New users can register for an account by putting in their information and their request will be sent to the admin for approval.

**Functional Requirements:**

* The system shall provide an option on the web page to create an account.

* The new user shall put in information including username, email, phone number, password, address, and their card information.

* The system shall then forward the account approval request to the admin account.

### Steps
1) On the top Navigation Bar there is a tab called "Registration", click it.
    * Output: Registration Page pulls out.
2) Change the account type to the appropriate account.
    * Output: You should see a dropdown bar that says seller or buyer, here you will select seller.
3) Once onto the page fill out the correct information in order to register the account.
    * Output: You have registered for the account and are pulled back to the main page.
***


## User Story 2: Account Login/Logout [ Accepted ]
Users with approved accounts can login to their account and access the website by putting in their login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing their respective login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and the user will be prompted to enter their information again.

* The user can see an option on the webpage to log out of the account. The system shall log them out upon confirmation and user must log back in to access the webpage.

### Steps
LOG IN
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout", "Add Products", "Edit Listings", "Seller Earnings".
2) You will click the log in option from that dropdown menu.
    * Output: The Login Page will pop up.
3) Once added the correct information for your account you will be given access into Sneak Peek.
    * Output: You will be navigated back to the main page.

LOG OUT
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout", "Add Products", "Edit Listings", "Seller Earnings".
2) Click the logout button.
    * Output: A message has shown that you have been successfully logged out.
***


## User Story 3: Adding Products [ Accepted ]
Users can add products on the website for selling with the approval from the admin.

**Functional Requirements:**

* The user shall have an option on the webpage to add products for selling.

* The system shall allow the user to add information of products including name, brand, shoe style, size, color, product image, price, and quantity.

* The system shall allow the user to save the posting of product and add it to a pre-approved product database.

* The system shall forward the product approval request to the admin account.

* Upon approval from the admin, the post shall immediately be moved from the pre-approved product database to the inventory database and posted on the website.
***
### Steps
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout", "Add Products", "Edit Listings", "Seller Earnings".
2) Click "Add Products".
    * Output: You will be directed to an "Add Products" page where you will be able to add all the information necessary.
3) Click Add Product Button.
    * Output: This will direct you back to the main page with a banner that will tell you that your product has been sucessfully added.

## User Story 4: Editing Product Details [ Accepted ]
Users can edit information of their posted product on the website with approval from admin.

**Functional Requirements:**

* The user shall be able to view the approved and non-approved product postings on the website.

* The system shall allow the user to add/remove or edit product information of products.

### Steps
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout", "Add Product", "Edit Listings", "Seller Earnings".
2) Click the "Edit Listing" Button.
    * Output: You will be redirected to a page where you can see all your current listings and "Delete Listing" and "Edit Listing".
3) Click "Edit Listing"
    * Output: You will be redirected to a page for that product where you can edit specific details about the product.
4) Click the Update Product button to confirm the changes.
    * Output: The page refreshes with the edited information.
***



## User Story 5: Receive Payment [ Accepted ]
Users can receive payment for their products sold at the website.

**Functionalities:**

* The system shall provide a page on the website where the user will be able to view the total earnings from the products sold.

* The system shall allow the user to deposit the payment to their bank account.

### Steps
1) On the top Navigation bar there will be a dropdown button under "Account".
    * Output: Dropdown bar with "Profile", "Order History", "User Info", "Logout", "Add Product", "Edit Listings", "Seller Earnings".
2) Click the "Seller Earnings" Button.
    * Output: You will be redirected to the Seller's earnings page where you can see the products that have been purchased as well as the total earnings.
2) Click "Collect Earnings"
    * Output: Once clicked your earnings have been sent to your bank making the total go to $0.00.
***
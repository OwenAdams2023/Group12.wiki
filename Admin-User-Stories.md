## User Story 1 : User Login

Admin can login securely using their registered credentials. The system should perform authentication based on login information.

**Functional Requirements:**

* The system shall provide a user login form with three options displayed (admin login, seller login and buyer login) for the user to choose from.

* Choosing admin login shall open a form with fields for username, email, and password for the user to fill in.

* The system shall validate/authenticate the user’s credentials during login, checking the stored password against the email or username provided.

* If authentication attempt is successful, the user will be taken to the home page where they can view the web page and products and access admin privileges.

* If authentication is unsuccessful, an error message will be displayed, and the user will be prompted to enter their information again.


## User Story 2: Approve Deny Accounts

Admin has the privilege to manage new accounts on the platform. They should be able to view new account requests and approve or deny account creation.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new account creation requests. The requests shall be categorized as “Buyer account” and “Seller account” accordingly and listed in ascending order based on date of request.

* The system shall allow admin to click on each request and be able to see the information the user put in during registration of account including name, email, address, ID, and validate the account in their own discretion.

* The system shall allow the admin to approve the creation of account by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the creation of account by clicking the “Reject” button on the page.

## User Story 3: Approve Deny Products
Admin has privilege to manage posting of new products on the platform. They should be able to view new product requests and approve or deny it.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new product requests ordered in ascending order based on the date of request.

* The system shall allow the admin to click on each request and view the product information registered by the seller including shoe style, product image, price, quantity, size, and color.

* The system shall allow the admin to approve the product to be posted on the website by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the product to be posted on the website by clicking the “Reject” button on the page.

* The system shall immediately post the product listing on the website upon approval by the admin.


## User Story 4: Approve Deny Modifications

Admin has privilege to approve or deny the modifications made by the seller on product listings on the e-commerce website.

**Functional Requirements:**

* The admin shall have an accessible page on the website with new modifications approval requests ordered in ascending order based on the date of request.

* The system shall allow the admin to click on each request and view the product information changes by registered by the seller including shoe style, product image, price, quantity, size, and color.

* The system shall allow the admin to approve the product to be posted on the website by clicking the “Approve” button on the page.

* The system shall allow the admin to deny the product to be posted on the website by clicking the “Reject” button on the page.

* The system shall immediately post the product listing on the website upon approval by the admin.


## User Story 5: Access Account Information
Admin has privilege to access the account information of both buyer and seller accounts on the e-commerce website.

**Functional Requirements:**

* The admin shall have an accessible page on the website with the user database.

* The system shall allow the admin to search for a user based on their information like username or email and display a list of possible matches.

* The system shall allow the admin to click on a user and view their information like name, user ID and email address.

* For seller accounts, the admin shall further be able to see their product listing history and income through the website.

* For buyer accounts, the admin shall further be able to see their order history.
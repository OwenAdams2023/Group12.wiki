# Test cases for Sprint 3

## Overall User Test Cases (2 total)
### Login
Below are the test results for incorrect user login (whether its seller, admin, or buyer), which are two test cases:
1) Login with wrong name and password. On item 7, there was a dropdown banner that states "Wrong credentials, please try again", which makes the user try their login info again.
<img width="960" alt="UserLogin_WrongNameAndPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/f4ce3477-d52a-4c73-883c-2e4c252cd5cf">

2) Login with correct name and wrong password.
<img width="961" alt="UserLogin_WrongPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/5c08cf3d-a9ba-4e00-8a88-2987a7e9a46f">


## Buyer Test Cases (7 total)
### Login
Below are the test results for the buyer loggin in using correct credentials.
<img width="961" alt="BuyerLogin_CorrectNameAndPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/bf44e1af-6e03-4fc2-a85f-25fedf21ab35">

### Search
1) Below are the test results for the logged in buyer searching for an item that is not in the store.
<img width="959" alt="Buyer_Search_itemNotFound" src="https://github.com/OwenAdams2023/Group12/assets/126014056/622b6303-6948-4ca0-8b1b-90a104c20582">

2) Below are the test results for the logged in buyer searching for an item that is in the store.
<img width="958" alt="Buyer_Search_ItemFound" src="https://github.com/OwenAdams2023/Group12/assets/126014056/9af1bb65-bf97-4e32-a1e1-eba8c3e2ce1c">

### Add to Cart
Below are the test results for the logged in buyer adding an item to their shopping cart.
<img width="971" alt="Buyer_AddToCartTest" src="https://github.com/OwenAdams2023/Group12/assets/126014056/c7794167-2327-45c5-a78d-a8f6c86964ed">

### Remove from Cart
Below are the test results for the logged in buyer removing an item from their shopping cart.
<img width="955" alt="Buyer_RemoveFromCartTest" src="https://github.com/OwenAdams2023/Group12/assets/126014056/7e17cdcb-1b78-461f-a315-32f98b5a437f">

### Update Cart
Below are the test results for the logged in buyer updating their cart information (quantity of items in cart).
<img width="954" alt="Buyer_UpdateCartTest" src="https://github.com/OwenAdams2023/Group12/assets/126014056/5ade26ab-2a73-48e6-a802-c8d3d2d5b579">

### Checkout Cart
Below are the test results for the logged in buyer checking out their cart (purchasing items). This test case resulted in some errors in Katalon due to an issue with the card expiration date field being a dropdown field that katalon did not recognize.
<img width="961" alt="BuyerCart_Checkout" src="https://github.com/OwenAdams2023/Group12/assets/126014056/9dd16406-01af-48af-bfe3-37d7d7065c54">

### Return Order Request
Below are the test results for the logged in buyer putting in a request for a return on one of their past orders. This is achieved through accessing the order list.
<img width="961" alt="Buyer_ReturnOrder" src="https://github.com/OwenAdams2023/Group12/assets/126014056/ba9fe005-8b74-46f4-b281-02c7eda6b694">


## Seller Test Cases (5 total)
### Login
Below is the test case results for the seller login using correct username and password
<img width="962" alt="SellerLogin_CorrectNameAndPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/87bf1f86-36ec-416a-ab88-fcd54aad59fe">

### Add Products
Below are the test results for the seller's add product functionality (3 different test cases):
1) Seller adds product by correctly typing in all product fields.
<img width="962" alt="SellerProducts_AddWithAllFields" src="https://github.com/OwenAdams2023/Group12/assets/126014056/14d85149-20d1-44b7-9a7b-d0aed0ea7c74">

--These next two test cases exclude the add image field because of the issue that was encountered with the "seller adds product with all fields" test case above. The add image was excluded to avoid redundancy because these test cases use the similar fields of the test case above.--

2) Seller attempts to add product, but does not enter all fields (left the Brand field blank), which results in the seller being notified that they must enter the brand field for the product to be made. 
<img width="962" alt="SellerProducts_AddWithNoBrand" src="https://github.com/OwenAdams2023/Group12/assets/126014056/4a8b1adb-5b31-4232-bfde-46338315dda8">

3) Seller attempts to add product, but enters a character value instead of integer values in the price field, which results in the user being notified that a correct price must be input.
<img width="961" alt="SellerProducts_AddWithIncorrectPriceFormat" src="https://github.com/OwenAdams2023/Group12/assets/126014056/e235ad88-69c2-4f11-8cd0-349f68af70ae">

### Collect Earnings
Below are the test results for a logged in seller collecting earnings. The seller's displayed balance, after clicking the collect earnings button, reverts to 0 to show that the earnings are being "transferred".
<img width="958" alt="Seller_CollectEarnings" src="https://github.com/OwenAdams2023/Group12/assets/126014056/fc86f84a-6f6c-4b6d-aa1b-3d5a3e448eb4">

### Edit Products
Below are the test results for a logged in seller when they edit their listed products. For this test case, we tested the edit product quantity functionality.
<img width="964" alt="SellerProducts_EditQuantity" src="https://github.com/OwenAdams2023/Group12/assets/126014056/5a67f7ac-9633-4372-bd0e-da61f7a3a55f">


## Admin Test Cases
### Login
Below is the test case results for the admin logging in using correct username and password.
<img width="961" alt="AdminLogin_CorrectNameAndPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/75ba35e0-03f9-4a66-be84-f6c07dbbac23">


# Test Cases for Sprint 4 (test case vids are in the main branch in the folder labeled "Sprint4TestVids")

## Buyer Test Cases
### Buyer Compare
Below are the test case results for the buyer compare functionality. I have attached a video that shows me running through the functionality so that the test case results can be explained a little better. This test case involves the buyer searching for an item, viewing the item that is selected by clicking "View Product", and then seeing the "Explore Similar Items" section below the view product page.
<img width="953" alt="Buyer_Compare" src="https://github.com/OwenAdams2023/Group12/assets/126014056/b9ad4958-ab69-47b1-b626-d2234737823c">

## Admin Test Cases (4 Total)
### Account Approval
Below are the test case results for the admin's approval of a new user account. The admin navigates to their dropdown menu on the navbar, selects the Account Approvals option, and then is directed to a page where they can Approve or Reject new account requests. In this test case, the admin selects the Approve option for a new account, and that account is then accepted.
<img width="954" alt="Admin_ApproveAcc" src="https://github.com/OwenAdams2023/Group12/assets/126014056/16273aab-ee51-4c25-bbc9-548877208a94">

### Account Denial
Below are the test case results for the admin's denial of a new user account. The admin selects the Reject option instead of the Approve option, and then the account request is rejected, which does not allow that user to make an account. 
<img width="953" alt="Admin_DenyAcc" src="https://github.com/OwenAdams2023/Group12/assets/126014056/da26bc1e-7cc1-4636-b1cb-51a37bdb0db8">

### Product Approval
Below are the test results for the admin's approval of a new product. The admin navigates to the dropdown menu on the navbar and selects the Product Approvals option, which then directs the admin to a new product approvals page where they can, similar to the account approvals, Approve or Reject new product requests from the sellers. In this case, the admin selects the Approve option, which approves the seller's request (the seller can see the newly approved product in their View Listings page in their account). Once approved, this product then appears on the homepage.
<img width="956" alt="Admin_ApproveProduct" src="https://github.com/OwenAdams2023/Group12/assets/126014056/acf49aef-de51-45e8-b1ba-7649c06e832d">

### Product Denial
Below are the test results for the admin's rejection of a new product. The admin selects the Reject option on the Product Approvals page instead of the Approve option, which rejects the seller's new product request (the seller can see the newly rejected product in their View Listings page in their account).
<img width="955" alt="Admin_DenyProduct" src="https://github.com/OwenAdams2023/Group12/assets/126014056/18fd910c-28ef-4c1c-b99b-8f304c630292">

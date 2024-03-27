#Overall User Test Cases (2 total)
### Login
Below are the test results for incorrect user login (whether its seller, admin, or buyer), which are two test cases:
1) Login with wrong name and password.
<img width="960" alt="UserLogin_WrongNameAndPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/f4ce3477-d52a-4c73-883c-2e4c252cd5cf">

2) Login with correct name and wrong password.
<img width="961" alt="UserLogin_WrongPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/5c08cf3d-a9ba-4e00-8a88-2987a7e9a46f">


# Buyer Test Cases
### Login
### Search
### Add to Cart
### Remove to Cart
### Update Cart

# Seller Test Cases (5 total)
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


### Edit Products

# Admin Test Cases
### Login
Below is the test case results for the admin logging in using correct username and password.
<img width="961" alt="AdminLogin_CorrectNameAndPW" src="https://github.com/OwenAdams2023/Group12/assets/126014056/75ba35e0-03f9-4a66-be84-f6c07dbbac23">

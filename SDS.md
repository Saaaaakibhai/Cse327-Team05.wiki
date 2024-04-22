# **Use case name : User login to the system**

***

## **Actor :** User

## **Scenario :**

1. Input user ID and password
2. Check user ID and password
3. Save ID and password

## **Exception :**

	1. Required page not found
	2. No database connection

## **Precondition :**

1. URL of login page from the website.

## **Post Condition :**

	1. Successful : Logging into system
	2. Unsuccessful : Showing error message
	3. Exception : Stay in same page if possible

# **Use case name : Menu**

***

## **Actor :** User

## **Scenario :**

1. User can check available items in the menu 
2. They can also see the price list of them

## **Exception :**

	1. Might show unavailable items on the menu
	
## **Precondition :**

1.Need to login to the website.

## **Post Condition :**

	1. Successful : Watching menu
	2. Unsuccessful : Showing unavailable items.
	3. Exception : We’re not available

# **Use case name : My cart**

***

## **Actor :** User

## **Scenario :**

1. User can add items in the cart from menu
2. Can check total bill after adding items to the cart
3. Can check total items selected

## **Exception :** 

	1.Items can not be added into cart
	2. Showing extra bill in payment slip

## **Precondition :**

1. Need to login to system
2. Select available items without preorder.

## **Post Condition :**

	1. Successful :Item added to cart
	2. Unsuccessful : Item not added to cart
	3. Exception : Page loading

# **Use case name : Checkout**

***

## **Actor :** User

## **Scenario :**

1. Users can checkout using visa card, mastercard,and online payment method like  bkash , nagad 
2.  User can checkout with cash on delivery with delivery charge method

## **Exception :**

	1. Required information not found
	2. Item is not available currently

## **Precondition :**

1. User have to give his all the correct information
2. Information like address, phone number etc.

## **Post Condition :** 

	1. Successful : Payment method successful
	2. Unsuccessful : Try again message
	3. Exception : Stay in same page if possible

# **Use case name : Add items in menu**

***

## **Actor :** Admin

## **Scenario :** 

1. Admin can add new items in the menu page 
2. Admin will receive confirmation that the item has been added to the menu.

## **Exception :**

	1. Menu page not found
	2. Not connected to the database

## **Precondition :** 

1. Admin have to be logged in into the system as an administrator.

## **Post Condition :**

	1. Successful : will receive confirmation message
	2. Unsuccessful : will receive error message
	3. Exception : Try again if possible

# **Use case name : Delete items from menu**

***

## **Actor :** Admin

## **Scenario :**

1. Admin can delete new items from the menu page 
2. Admin will receive confirmation that the item has been deleted from the menu.

## **Exception :**

	1. Menu page not found
	2. Not connected to the database

## **Precondition :** 

1. Admin have to be logged in into the system as an administrator.

## **Post Condition :** 

	1. Successful : will receive confirmation message
	2. Unsuccessful : will receive “failed” message
	3. Exception : Try again if possible

# **Use case name : Edit items in menu**

***

## **Actor :** Admin

## **Scenario :** 

1. Admin can edit item’s pictures, prices in the menu page 
2. Admin will receive confirmation that the item has been added to the menu.

## **Exception :**

	1. Menu page not found
	2. Not connected to the database
	3. Information not updated

## **Precondition :**

1. Admin have to be logged in into the system as an administrator.

## **Post Condition :**

	1. Successful : will receive confirmation message after edit
	2. Unsuccessful : will receive an error message if information is not updated.
	3. Exception : Try again if possible

# **Use case name : View received order**

***

## **Actor :** Admin

## **Scenario :** 

1. Admin can view new orders
2. Admin will receive confirmation that the payment has been completed.
3. Admin can cancel new orders if needed.

## **Exception :**

	1. Menu page not found
	2. Not connected to the database

## **Precondition :**

1. Admin have to be logged in into the system as an administrator.

## **Post Condition :**

	1. Successful : will receive confirmation message of new orders
	2. Unsuccessful : will receive error message
	3. Exception : Check again for new orders

# **Use Case Diagram:**
***


![USE CASE ](https://github.com/Saaaaakibhai/Cse327-Team05/assets/115562405/106fb5c0-b6ae-431b-8962-f211035d9047)



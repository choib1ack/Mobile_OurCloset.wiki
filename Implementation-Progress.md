## Contents
### Sign-up & Log-in
* Firebase connection : complete implementation
* Sign-up : complete implementation
>> * Check if you are a member when accessing to app
-	If you are not a member, go to sign-up view.
-	When sign-up for a member, sign up by checking validity of e-mail address, password and whether ID is existed or not.
-	Log-in : complete implementation
-	Automatically log-in after sign-up is completed.
-	If you have logged-in before, you can log-in automatically.
-	Log-out : complete implementation
-	When press logout button, then go back to log-in view.
-	Save user information : complete implementation
-	When sign-up is completed, then you move to the information saved view and enter your information.
-	If you don’t enter information, you can’t user our app.
-	Even if you are forced to exit, you will move to the information saved view when you are reconnecting.

***
### Create Closet
* Once your subscription is complete, you can log in to the program.
* After logging in, you can save the clothes you want to save.
* Click the my closet button and press the additional button.
* Enter photos and closet information(item name, category, color, brand name, season, size, share) of clothes.
* Store the user's clothes in the server database.
***
### Search Clothes
* You can search the clothes in the closet by item name and brand name.
* Press the search button and enter the search term.
* Shows products that meet the search term on the screen.
***
### Filter Clothes
* You can filter the clothes in the closet by category, color, season, share.
* Press the filter button and select the desired criteria.
* Shows products that meet the filter criteria on the screen.
***
### Save Your Own Look
* Press the Look Book button.
* Select the desired clothes according to the category that appears on the screen.
* Enter look information(occasion, season).
* When all categories and information are selected, press the Save button.
* Save the look to the server database.
***
### Filter Looks
* You can filter the looks in the look book by occasion and season.
* Press the filter button and select the desired criteria.
* Shows looks that meet the filter criteria on the screen.
***
### Share Clothes
#### If you want to share your clothes
* Click on the clothes you want to share in the closet.
* Click the Share button.
#### If you want to borrow someone else's clothes,
* Click the Our Closet button.
* Enter the desired product name and brand name or select a category, color,and season.
* Show shared closets in the order closest to the user's location.
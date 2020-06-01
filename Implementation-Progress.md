## Implementation Progress
### Sign-up & Log-in
* Firebase connection : complete implementation
* Sign-up : complete implementation
>* Check if you are a member when accessing to app
>* If you are not a member, go to sign-up view.
>* When sign-up for a member, sign up by checking validity of e-mail address, password and whether ID is existed or not.
* Log-in : complete implementation
>* Automatically log-in after sign-up is completed.
>* If you have logged-in before, you can log-in automatically.
* Log-out : complete implementation
>* When press logout button, then go back to log-in view.
>* Save user information : complete implementation
>* When sign-up is completed, then you move to the information saved view and enter your information.
>* If you don’t enter information, you can’t user our app.
>* Even if you are forced to exit, you will move to the information saved view when you are reconnecting.
***
### My closet
* Main
>* Show all clothes registered by user in main view
* Add
>* When click add button in option menu, then go to add view.
>* When move to add view, camera is running to take a picture of products.
>* Enter product’s name and after enter product’s information, then press save button in options menu to save products and information in database
>* Image processing using OpenCV ( but Disconnect with original project )
* Filter
>* Filter criteria : category, color, season, share
>* Filter according to filter criteria 
>* Show the filtered product to users on screen
* Search
>* Be able to search for product’s name and brand name
>* Find products by user’s input text according to product’s name, brand name 
>* Show search output on screen.
* Incomplete : delete & modify
***
### Look Book
* main
>* Show all look-book that user registered.
* add
>* If press the add button in option menu, then move to add view.
>* When click on image by category, then show that categorized products in the user’s closet
>* Select products by category, enter the information of look-book and then save that information to database.
* Filter
>* Filter criteria : occasion, season.
>* Show filtered products according to filter criteria to user on screen
* Incomplete : Delete & Modify
***
### Our closet
* Main
>* Show all products that other users register for sharing on main view.
* Filter
>* Filter criteria : category, color, season
>* Show filtered products to user on screen 
* Search
>* Search by brand name and product name
>* Find products according to product’s inputted name, brand name
* Incomplete : In order of distance

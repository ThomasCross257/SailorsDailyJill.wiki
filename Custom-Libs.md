# Introduction

To supplement the demands of my flask app, and to prevent an even messier codebase, major functions are tucked away into separate python files in the libs folder. These are often necessities and abstract the general use of having to add additional complicated logic.


***

## admin_func
admin_func.py is a Python module that provides two functions to manage users on the admin page.

The first function, searchUsers(search), takes a search string as input and returns a list of matching user records from the user_collection MongoDB collection. The function converts the search string to lowercase and iterates through each user record in the collection, checking if the lowercase username or email address contains the search string. If there is a match, the user record is added to the results list, which is returned at the end of the function. Note that the search functionality differs from the method used to search posts.

The second function, update_user(usrEdit, username, email, password, passwordConf, admin), allows updating a user's profile via the admin database. The function takes six input parameters: the username of the user being edited (usrEdit), the new username (username), the new email address (email), the new password (password), the password confirmation (passwordConf), and an admin boolean value (admin). The function first checks that none of the input fields are blank, then retrieves the user data from the database using the usrEdit parameter. The new password and password confirmation are hashed using the bcrypt library. The function checks if the password and password confirmation match, if the email is in a valid format, if the new username already exists in the database, and if the new email already exists in the database. If any of these checks fail, the function redirects back to the edit page with an appropriate error message. If all checks pass, the user data is updated in the database using the new input parameters, and the old user data is deleted. The function then redirects to the admin database page.

***
The code in auth_func.py contains functions related to user authentication and registration. Here's a brief explanation of each function:

    usernameExists(username, collection): This function checks if the given username already exists in the specified database collection and returns True or False accordingly.

    is_valid_email(email): This function checks if the given email address is valid according to the email format and if it has valid MX records. It returns True or False accordingly.

    registerAccount(username, email, password, passwordConf): This function is used to register a new user. It first checks if all required fields are present and not empty. It then hashes the password and verifies that the password confirmation matches. It also checks if the email address is valid and not already in use, and if the username is not already taken. If everything checks out, a new user document is created and inserted into the database collection.

    secretCreate(): This function generates a random secret key that is used to identify each user session.

    password_complexity(form, field): This function is used as a validator for password fields. It checks if the password meets certain criteria, such as minimum length, inclusion of uppercase and lowercase letters, digits, and special characters. If the password does not meet these criteria, a ValidationError is raised.
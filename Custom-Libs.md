# Introduction

To supplement the demands of my flask app, and to prevent an even messier codebase, major functions are tucked away into separate python files in the libs folder. These are often necessities and abstract the general use of having to add additional complicated logic.


***

## admin_func
admin_func is a Python module that provides two functions to manage users on the admin page.

The first function, searchUsers(search), takes a search string as input and returns a list of matching user records from the user_collection MongoDB collection. The function converts the search string to lowercase and iterates through each user record in the collection, checking if the lowercase username or email address contains the search string. If there is a match, the user record is added to the results list, which is returned at the end of the function. Note that the search functionality differs from the method used to search posts.

The second function, update_user(usrEdit, username, email, password, passwordConf, admin), allows updating a user's profile via the admin database. The function takes six input parameters: the username of the user being edited (usrEdit), the new username (username), the new email address (email), the new password (password), the password confirmation (passwordConf), and an admin boolean value (admin). The function first checks that none of the input fields are blank, then retrieves the user data from the database using the usrEdit parameter. The new password and password confirmation are hashed using the bcrypt library. The function checks if the password and password confirmation match, if the email is in a valid format, if the new username already exists in the database, and if the new email already exists in the database. If any of these checks fail, the function redirects back to the edit page with an appropriate error message. If all checks pass, the user data is updated in the database using the new input parameters, and the old user data is deleted. The function then redirects to the admin database page.

***
## auth_func.py

The code in auth_func.py contains functions related to user authentication and registration. Here's a brief explanation of each function:

usernameExists(username, collection): This function checks if the given username already exists in the specified database collection and returns True or False accordingly.

is_valid_email(email): This function checks if the given email address is valid according to the email format and if it has valid MX records. It returns True or False accordingly.

registerAccount(username, email, password, passwordConf): This function is used to register a new user. It first checks if all required fields are present and not empty. It then hashes the password and verifies that the password confirmation matches. It also checks if the email address is valid and not already in use, and if the username is not already taken. If everything checks out, a new user document is created and inserted into the database collection.

secretCreate(): This function generates a random secret key that is used to identify each user session.

password_complexity(form, field): This function is used as a validator for password fields. It checks if the password meets certain criteria, such as minimum length, inclusion of uppercase and lowercase letters, digits, and special characters. If the password does not meet these criteria, a ValidationError is raised.

***
## content_func

Certainly! Here is a more detailed description of the functions in your content_func.py library file:

validUsernameLen(username) - This function takes a username as input and returns True if the length of the username is between 4 and 20 characters inclusive. Otherwise, it returns False.

validPasswordLen(password) - This function takes a password as input and returns True if the length of the password is between 8 and 32 characters inclusive. Otherwise, it returns False.

validBioLen(bio) - This function takes a biography as input and returns True if the length of the biography is less than or equal to 500 characters. Otherwise, it returns False.

validImage(img) - This function takes an image filename as input and returns True if the filename ends with .jpg, .png, or .jpeg. Otherwise, it returns False.

createFollowSchema(user) - This function creates a new document in the follow_collection collection with the given user as the Username field if one does not already exist.

isFollowing(user, follow) - This function checks if the given user is following the given follow. It returns True if user is following follow, otherwise it returns False.

followUser(follow, user) - This function allows a user to follow or unfollow another user. It returns "Success: User followed" or "Success: User unfollowed" if the operation is successful. If there is an error, it returns an error message.

generate_post_id() - This function generates a unique ID for a new post.

tagsValid(tags) - This function checks if the given tags string only contains alphanumeric characters, commas, and spaces. It returns True if the string is valid, otherwise it returns False.

searchValid(search) - This function checks if the given search string is empty. It returns True if the string is not empty, otherwise it returns False.

searchPosts(search) - This function searches for posts in the post_collection collection that match the given search string. It searches for matches in the Title, Tags, and Author fields of each post. It returns a list of matching posts.

profileUpdate(newUsername, newEmail, newPassword, verifyPassword, usr, newBio, collection) - This function updates a user's profile information in the given collection. It returns "Success!" if the update is successful. If there is an error, it returns an error message.

validateImage(imageForm) - This function checks if the uploaded file in the imageForm object is a valid image file. It returns True if the file is valid, otherwise it returns an error message.

form_has_changes(form, user) - This function checks if any of the fields in the form object have been changed from the values in the user object. It returns True if there are changes, otherwise it returns False.

***
## forms

This is a Python file containing a set of classes that define web forms for various purposes. The forms.py file is used in a Flask web application to receive input data from users and validate it before sending it to the server.

The classes defined in the forms.py file inherit from FlaskForm, which is a base class provided by Flask-WTF extension. Each class represents a different form with its own set of fields and validators.

Here's a brief description of each class in the forms.py file:

BlogForm: This class defines a form for creating a new blog post. It has three fields: title, tags, and content.

EditProfileForm: This class defines a form for editing user profiles. It has fields for the username, bio, password confirmation, profile picture, and color.

EditUserForm: This class defines a form for editing user accounts. It has fields for the username, bio, email, password, password confirmation, profile picture, and admin status.

LoginForm: This class defines a form for user login. It has fields for the username, password, and a "remember me" checkbox.

RegisterForm: This class defines a form for user registration. It has fields for the username, email, password, and password confirmation.

SearchForm: This class defines a form for searching for blog posts. It has a single field for the search query.

ProfileForm: This class defines a form for user profile information. It has a single hidden field for the CSRF token.

DeleteForm: This class defines a form for deleting user accounts. It has a hidden field for the CSRF token, and two submit buttons for confirming or cancelling the action.

VerifyForm: This class defines a form for verifying user email addresses. It has a field for entering the verification code and a submit button.
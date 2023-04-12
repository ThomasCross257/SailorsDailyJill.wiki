#Admin basics

The admin folder manages the handling viewing, and management of accounts. As well as the creation of new accounts in the database. New functions should follow a similar style to what you see in there.

Always implement error checking to make sure a standard user cannot access this page at all.

## Database
This should be considered the fundamental center of the admin database page as it contains all user information, including options to edit, remove, add, and delete user accounts with the click of a button. It's also great for development purposes when you are the admin and don't want to get down and dirty with your Mongo DB page.

The code is very straightforward, and doesn't contain any POST or GET requests.
```python
@admin_bp.route("/database/<usr>")
def database(usr):
    form = SearchForm()
    if usr != "admin":
        if "user" in session:
            return redirect(url_for("content.userHome", usr=session["user"], currentUsr=session["user"]))
        else:
            return redirect(url_for("auth.login", usr=default))
    else:
        userList = []
        for user in user_collection.find():
            userList.append(user)        
        return render_template("database.html", usr=session["user"], userList=userList, currentUsr=session["user"], form=form)
```

A simple list is generated for the webpage to iterate over to display the username, user ID and if they are an admin or not.

***
## New Entry
The new entry page is very similar in syntax to the signup form, however, it operates on a different form entirely to not risk the possibility of some random user becoming an admin

```python
@admin_bp.route("/database/newEntry/<usr>", methods=["GET", "POST"])
def newEntry(usr):
    form = RegisterForm()
    if usr != "admin":
        if "user" in session:
            return redirect(url_for("content.userHome", usr=session["user"], currentUsr=session["user"]))
        else:
            return redirect(url_for("auth.login", usr=default))
    if request.method == "POST" and form.validate_on_submit():
        try:
            validate_csrf(form.csrf_token.data, app.secret_key)
        except ValidationError:
            return redirect(url_for("error_bp.errorhandler(400)", usr=session["user"], error="Invalid CSRF token."))
        username = form.username.data
        email = form.email.data
        password = form.password.data
        password_conf = form.passwordConf.data
        adminTxt = form.admin.data

        # Call the create_user function
        result = auth_func.registerAccount(username, email, password, password_conf, adminTxt)

        if result.startswith("Error"):
            # If there was an error, redirect to newEntry with an error message
            return redirect(url_for("admin.newEntry", usr=session["user"], error=result))
        else:
            # If successful, redirect to database
            return redirect(url_for("admin.database", usr=session["user"]))
    else:
        return render_template("newEntry.html", usr=session["user"], form=form)
```
The external function of registering an account is more of an automated version of the code used in the signup document.


***
## editEntry
The editEntry function is a Flask view function that allows an admin user to edit the details of a specific user in the database.

The function is triggered when a user accesses the "/database/editEntry/<usr>/<usrEdit>" endpoint, where "usr" refers to the username of the admin user and "usrEdit" refers to the username of the user whose details need to be edited. The function accepts GET and POST requests.

The function first retrieves the user details from the database using the "usrEdit" parameter. It then creates an instance of the EditUserForm form, passing the user details as an argument.

If the user making the request is not an admin, they are redirected to either the user homepage or the login page depending on whether they are logged in or not.

If the user making the request is an admin, and the request method is POST and the form data is valid, the function attempts to update the user details in the database by calling the update_user function from the admin_func module. If the form data is not valid, the user is redirected to an error page.

If the request method is not POST, or the form data is not valid, the function renders the "editEntry.html" template, passing the admin username, the user details, and the form as arguments.

Note that adding additional arguments to your user element within the database will require you to edit the given schema.
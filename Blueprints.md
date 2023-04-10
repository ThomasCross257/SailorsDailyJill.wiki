This page uses blueprints in order to keep everything managed as neatly as possible given the style I've chosen for my codebase. There are three in in particular that should be of note:

Admin: Manages the administrative dashboards and backend for moderators.

Auth: Manages the authentication of logging in, signing up, and logging out of a given system.

Content: Manages the general user experience of displaying content. Content is defined as user posts and user accounts, as well as the means of finding, consuming and interacting with such posts.

# Structure
Each folder is structured as follows:
> Blueprints
> > blueprint_name
> > > templates
> > > > page.html
> > > blueprint_name.py

Note that your blueprint's name should be the same name you use for the python folder that controls it.

# Admin
The admin folder manages the handling viewing, and management of accounts. As well as the creation of new accounts in the database. New functions should follow a similar style to what you see in there.

Always implement error checking to make sure a standard user cannot access this page at all.

# Auth
The auth folder manages the authentication elements of the website, such as authenticating logins and logouts, as well as integrating 

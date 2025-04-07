## User Roles
### Guest (the basic user with all restrictions, by default wordpress assigns this to non logged in users)
* Non Logged in users can browse site 
* View pages, profile features will be restricted and requires login
* Able to view recipe blog and comment on blog posts
* Prompted to login/signup when attempting to access blocked user content
* Unable to save recipes

### Subscriber (customised)
* Logged in users who can browse site 
* View pages, profile features unrestricted 
* Able to view recipe blog and comment on blog posts
* Able to save recipes, access to saved recipes post type and then edit this personal copy
* Able to create Meal Plans
* Able to take part in challenges
* Restricted access to editing recipes, challenges and wordpress features such as editing/viewing roles and settings
### Recipe Author (customised)
* Access to recipes post type  (create/edit)
* Unable to access challenges and saved recipes in dashboard (restricted access)
### Event Master (customised)
* Create challenges, access to challenges post type
### Admin
* Able to approve user comments
* Able to manage user roles
* Able to delete recipes/users
* Able to delete challenges

### Post types
* Recipe: A public post type, viewed by all users whether logged in or not but only edited by recipe author role
* Saved Recipe: A private post type based off of the original recipe post type information, for each logged in user
* Challenges
* Meal Plan: A private post type for the Meal Plan instance for each logged in user

## Queries
* ### Recipe Buddy:
Queries an array containing the recipe post id and the user id to ascertain whether the user saved a recipe or not. If the recipe id is not present, it creates a new post of type saved recipe associated with the user and can only be accessed by the user. If the post is already saved, the user now has the option to instead remove the post from saved recipes.
* ### Meal planner: 
Queries the existing meal plan post type for the user to display the ‘container’ or create one if it does not exist. The meal planner plugin queries existing recipes to display for selection in the modal when a slot is clicked.


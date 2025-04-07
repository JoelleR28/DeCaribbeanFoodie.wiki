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
* Access to recipes post type (create/edit)
* Unable to access challenges and saved recipes in dashboard (restricted access)

### Challenge Moderator (customised)
* Create challenges, either saves it as draft or publish it
* Able to delete or edit challenges
* Able to access challenges post type
* Able to view recipes (published or private)

### Admin
* Able to approve user comments
* Able to manage user roles
* Able to delete recipes/users
* Able to delete challenges

### Post types
* Recipe: A public post type, viewed by all users whether logged in or not but only edited by recipe author role
* Saved Recipe: A private post type based off of the original recipe post type information, for each logged in user
* Challenges: A public post type, viewed by all users but only logged in users can interact and is edited by Challenge Moderator
* Meal Plan: A private post type for the Meal Plan instance for each logged in user

## Plugins
* ### Meal planner/calorie tracker: 
Allows a logged in user to select from existing recipes and add them to a meal plan. The meal plan displays the calories per serving for a recipe and the total calories in the meal plan.
* ### RecipeBuddy: 
Edit, delete and add new saved recipes to a collection, and search for recipe suggestions based on an ingredient inputted by the user. Allow users to like a recipe and then it tracks the like count, displaying it on a post.
* ### FoodieFaceOff: 
Allows all users to view the challenges but only logged in users can participate. A logged in user can view the challenge description, follow the rules of the challenge, use the appropriate tag when uploading and click 'mark as complete' when done. This will automatically give them a point per challenge and a badge after every 5 points. The points and badges are saved and tracked to display the top 10 users in the leaderboard. 

## Queries
* ### Recipe Buddy:
Queries an array containing the recipe post id and the user id to ascertain whether the user saved a recipe or not. If the recipe id is not present, it creates a new post of type saved recipe associated with the user and can only be accessed by the user. If the post is already saved, the user now has the option to instead remove the post from saved recipes.
* ### Meal planner: 
Queries the existing meal plan post type for the user to display the ‘container’ or create one if it does not exist. The meal planner plugin queries existing recipes to display for selection in the modal when a slot is clicked.
* ### FoodieFaceOff:
Queries the custom post type challenge to display available challenges and automatically publishes one draft daily. User-specific metadata queries like get_user_meta and update_user_meta are used to track and then update points, badges, and challenge completion status accordingly. It also queries and updates weekly and monthly point totals and resets them using scheduled events.

## Unique Interactive Features 
* ### Meal planner: 
On the Profile page, users can select recipes for a meal plan on their Profile page. Calorie and serving information for added recipes is displayed based on their selections.
* ### Foodie Faceoff: 
Users participate in monthly food challenges in which users make a dish based on a theme, ingredient or can engage in creating food trends/memes. There's also a Leaderboard to showcase user rankings, levels and achievements.
* ### Recipe Buddy: 
From the Profile page, users can view their saved recipes which consist of all the recipe blog posts saved by the user. In addition, the user can input an ingredient for example “salt”, and recipes that contain this ingredient are displayed to the user for easier browsing. 

## Search
* A user is able to search the name of an ingredient, which returns all the recipes that contain this ingredient in its recipe ingredients list. This search does not include saved recipes as this is a private post type. (Recipe-Buddy Plugin)


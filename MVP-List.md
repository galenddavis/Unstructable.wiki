Unstructable, an Instructables clone, is a DIY site that allows users to publicly share guides and tutorials for projects, big and small, that they will get excited about, start, and then never finish. 

### 1. Hosting on Heroku (1/19/2021)
[Heroku Link](https://dashboard.heroku.com/apps/unstructable)

### 2. New Account creation, login, and demo login (2 days)
* Users can create an account, log in, and logout. (All return to basic (for now) homepage on completion. 
  * User sign up to take basic info in that will later show up on Profile in addition to username/password.
    * Input fields: website, About, Occupation(drop down list)
* There will be a demo account to try the site. (auto logs in with guest/password dummy account. 
* Certain features are locked behind login. (favoriting projects, commenting) (Will prompt account creation)
* All published projects can be viewed without logging in. 
  * Basic (for now) Homepage has gallery of recent or top projects from various users. \

### 3. Creating and Editing Projects (3 days)
* Users can create a new project. (Open project creation form)
  *Projects are given a category and tags that will later be used in the search function. 
  * Main create page will have list of steps with default step titles. 
    * Clicking one will bring user to an edit page for the specific step. 
* Users can edit/delete their old projects. 
  * Clicking user icon brings dropdown w/ links to profile and projects pages. 
    * Create edit button on projects page. (brings user to create page preloaded with project info)
      * Add drop down with option to delete project. 
* Users can tag their projects. 
  * When they are in the create/edit page, there will be an input to add keywords/tags. 
* Users can save a project unfinished and publish it later. (Bonus feature 3)

### 4. Comment on Projects
* From project view page:
  * Users can comment on other user's projects. 
     * User comments will be A Tip/Question/Comment (questions and tips will have flair, comments will not)
  * Users can reply to other comments. 
  * Users can edit and delete their own comments.

### 5. Adding media to projects (
* Refactor project creation and editing to allow for embedding of videos and images. 
* Integrate Active storage and AWS S3 for holding multimedia. 

### 6. Searching (2 days)
* Users can search projects by username or project tags.
* Add nav bar feature that will hold the search field as well as basic navigation buttons. 
* Nav bar stays at the top of screen throughout the site. 
* Links: 
  * Homepage, (Basic page created in step 2) 
  * Profile, (Basic page created in step 2)
  * Search field 
  * User's personal projects page, (Basic <ul> of projects made by current user)
  * Publish project button (Will load project creation page => (built out in next step))
  

### 3. User Profile(2 days)

* Profile will show followed Users and their newest projects. 
  * (Will load user's page or project view page)
* Profile will show current User's favorited projects. 

### 6. Project View Page(1 day)
* Display following project properties (default 0):
  * Page will show how many favorites a page has. 
  * Page will show how many times a project has been viewed. 
  * Page will show how many comments there are on a project. 
* Page will have basic Discussion section at the bottom of page. 
  * Placeholder buttons for adding comments/questions/tips if logged in.
* Page will have banner:
  * Creator's profile, 
  * Placeholder follow button

### 7. Production README (1/29/2021, 0.5 day)

### Bonus 1: Dark Mode(1 day)
* Can switch site to dark mode without needing to be signed in. 
* Dark mode will toggle between CSS sheets (light and dark color scheme.)



### Bonus 3: In-progress projects (1 day)
* Refactor create project page to allow users to save projects unfinished and come back later.  

### Bonus 4: Project Categories (2 days)
* User can add category on project create page. 
* Add category links to nav-bar. 
  * Category pages will feature only projects from that category. 


### Bonus 5: User Interaction(2 days)
* Users can follow other users. 
  * Follows will display on user's profile. 

 
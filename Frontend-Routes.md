Overall structure of the site:

* `Root`
   * `App`
      * `Header`
         * `Search, Profile dropdown, List of project categories`
      * `Footer`

***
Everything below falls into App and will be rendered between the header and footer.

* `/` - No splash page. Index is the same logged in or logged out. 
  * `ProjectsCategoriesIndex` - Not sure what to call this. Index has a few featured projects per category. 
    * `FeaturedProjectsItems` - The few featured projects per category. 
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/logout`
  * `redirect_to /`
* `/users/id`
  * `userShow` - profile page
  * `/followers/following_id` - List of followed users available from profile. 
  * `/edit` - User edit profile page
  * `/favoritesIndex` - Favorited project section of page. 
    * `favoritesIndexItem` - Mapped list of favorited projects. 
  * `userProjects` - List of projects published by user. 

* `projects/new`
  * `project/create` - Splash page for creation. Overview of project creation. Link to form. 
  * `projectForm`
  * Modal - Prompts name of project. Form underneath is same as project edit. Modal only shows up for new projects. 
    *Once this closes, new/edit forms are the same. 
  
* `project/edit/project/id`
  * `projectEditForm`
    * Media upload modal. 
  * `/steps/id` - Step edit received from inside project edit form. 
    * `stepEditForm`

* `projects/id`
  * `projectShow`
    * `StepsIndex` - Steps overall object on project show page
      * `stepsIndexItems` - mapped list of steps corresponding to this project. 
    * `commentsIndex`
      * `commentsIndexItems` - mapped list of comments.
      * `comments/new` - 
        * `newCommentForm`

* `projects/:category` - Specific project category Index
  * `categoryItems` - Mapped list of projects in that category. 




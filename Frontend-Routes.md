Overall structure of the site:

* `Root`
   * `App`
      * `Header`
         * `Search and Profile dropdown`
      * `Footer`

* Note for Josh. I liked how you structured this overview in the docs you showed us so I tried to recreate it. I hope that doesn't count as plagiarism but I can change it if it does. 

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
* `projects/new`
  * `projectForm`
* `project/edit/project:id`
  * `projectEditForm`
  * `/steps/id` - Step edit received from inside project edit form. 
    * `stepEditForm`


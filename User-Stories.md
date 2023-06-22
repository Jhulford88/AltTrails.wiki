# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, preferred password, and other required information on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
 
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries
 

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries 

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
     
### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the landing page.

## Trails

### Create Trail Detail Pages

* As a logged in user, I want to be able to post a new trail detail page. I should see a Create new Trail button in the navbar that leads to the new trail form.
  * When I'm on the `/trails/new` page:
    * I can fill out a form to submit a new trail that includes trail name, trail description, trail image(s), and additional information
  

### Read Trail Detail Pages

* As a logged in _or_ logged out user, I want to be able to discover new trails that are registered on the website
  * When I'm on the `/` page:
    * I can view all trails and view trails grouped with the following filters:
      * Hiking
      * Biking
      * Running
      * Walking


* As a logged in _or_ logged out user, I want to be able to view a specific Trail and its associated Reviews and General Information.
  * When I'm on the `/trails/:trail_id` page:
    * I can view the content of the trail detail page, as well as the associated Reviews and General Information.
      

### Updating Trail Detail Pages

* As a logged in user, I want to be able to edit my trail detail pages by clicking an Edit button associated with the trail from my 'My Trails' page that is accessible from the navbar upon login.
  * When I'm on the `/trails/current` page:
    * I can click "Update" to make permanent changes to trails I have posted.
    

### Deleting Trail Detail Pages

* As a logged in user, I want to be able to delete my trail detail pages by clicking a Delete button associated with the trail from my 'My Trails' page that is accessible from the navbar upon login.
  * When I'm on the `/trails/current` page:
    * I can click "Delete" to permanently delete a trail I have posted with a modal that checks if I really want to delete it.
   

## Trail Detail Page Reviews

### Create Review

* As a logged in user, I want to be able to post new reviews on a trail detail page.
  * When I'm on the `/trails/:trailId` page:
    * I can write and submit a new review
      

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a trails existing reviews.
  * When I'm on the `/trails/:trailId` page:
    * I can view the 15 most recent reviews.
      


### Updating Reviews

* As a logged in user, I want to be able to edit my own reviews by clicking an Edit button associated with the review in the reviews section of the trail detail page.
  * When I'm on the `/trails/:trailId` page:
    * I can click "update" to make permanent changes to reviews I have posted.
     

### Deleting Reviews

* As a logged in user, I want to be able to delete my review(s) by clicking a Delete button associated with the review in the reviews section of the trail detail page.
  * When I'm on the `/trails/:trailId` page:
    * I can click "Delete" to permanently delete a review I have posted.
   

## Favorites

### Creating favorite designation on a trail

* As a logged in user, I want to be able to be able to click a button from the trail detail page which will designate that trail a "favorite"
  

### Reading favorite designations

* As a logged in user, I can read a list of all the spots that I have favorited on the 'My Trails' page.
    

### Deleting favorites designation

* As a logged in user, I can remove favorited trails from my favorites list by clicking a delete favorite button on the 'My Trails' page.

## Collections feature (Coming soon!)

### Creating a collection
* As a logged in user, I can add any listed trail to a custom collection by clicking the plus button on the trail tile or on the trail detail page

### Reading the collections
* As a logged in or logged out user, I can view collections posted by other users from the landing page

### Updating a collection
* As a logged in user I can update the details of collections I have created by clicking the update button on the collection detail page

### Deleting a collection
* As a logged in user I can delete any collection which I have created by clicking the delete button on the collections detail page

## Search Feature (Coming soon!)

### Use the search bar to make an initial site-wide search for trails

* As a logged in _or_ logged out user, I want to be able to search the AltTrails site for trails with keywords like a category or name
  * When I'm on any page:
    * I can type my search term into the search bar in the nav bar, which will lead me to a search results page at `/discover`.
    

### Use the category buttons to search with prebuilt options

* As a logged in _or_ logged out user, I want to be able to search the AltTrails site for trails by category
  * When I'm on the landing page:
    * I can see a list of category buttons in the navbar that opens a dropdown menu with the list of project categories, which will lead me to a search results page at `/discover`.
      
# List of user stories for each feature and their respective acceptance criteria

## Users

### Registering
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a registration form.
    * When I'm on the ```/register``` page:
        * I would like to be able to enter my email, name, age, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
### Logging in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form accessed by a button on the navigation bar.
    * When I'm on the ```/login``` page:
        * I would like to be able to enter my username and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the login form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the login form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid username.
            * So that I can try again without needing to refill the field I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the ```/register``` and ```/login``` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the ```/register``` or ```/login``` pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Logging Out
* As any user, I want to log out via an easy-to-find logout button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to homepage.
            * So that I can easily log out to keep my information secure.

## Collections
* As a logged in user, I want to be able add sauces to my three default collections.
    * By default:
        * I get 3 collections when I register (Top 10, Wishlist, Want-to-try)
            * So that I can add sauces to my collections immediately.
    * When I'm on the ```/sauce/:sauceId``` page:
        * I can add a sauce to each collection by clicking one of three buttons.
            * So that I can keep track of the sauces I have tried/liked/want to try.
### Viewing Collections
* As a logged in user, I want to be able to view the sauces in my collections.
    * When I'm on the ```/users/:id``` page:
        * I can view all of the sauces in my collection
            * So that I can read and interact with my own sauce collection
* As a logged in user, I want to be able to view a specific collection and all sauces contained in it.
    * When I'm on the ```/collections/:id``` page:
        * I can view the content of the collection, as well as the name of the collection, and when it was last updated
            * So that I can discover new sauces and keep updated on what I have tried.

### Updating Shelves
* As a logged in user, I want to be able to edit the sauces in my collection by clicking a button associated with each sauce
    * When I'm on the ```/users/:id``` pages:
        * I can click "Remove" to remove sauce from whatever collection I am on.

## Sauces
### Adding Sauces to Collections
* As a logged in user, I want to be able to add sauces to one of three collections.
    * When I'm on the ```/sauces/:id``` page:
        * I can click a button to add a sauce to specific collection (dropdown).
            * So that I can curate different collections.
### Viewing Sauce Details
* As any user, I want to be able to view all of the content available for the sauce.
    * When I'm on any page that shows the sauce image/title:
        * I can click the image/title to view all the details of the sauce with that id.
            * So that I can learn about different sauces and determine if that sauce should be added to a collection.
### Creating a new Sauce
* As a logged in user, I want to be able to add a sauce to the application.
    * When I on the ```/```:
        * I can click an add sauce button that pulls up a modal for filling out details of a sauce to be added
            * So our sauce database stays current and relevant.
            * So that I can share my favorite sauce with other users
### Editing a submitted sauce
* As a logged in user, I want to be able to edit the sauces I submitted in case I made a mistake
    * When I on the ```/users/:userId```:
        * I can view the sauces I have submitted and can click an edit button that pulls up a modal for editing the sauce
            * So our sauce database stays accurate.
### Deleting a submitted sauce
* As a logged in user, I want to be able to delete the sauces I submitted in case I made a mistake or no longer want them on my profile
    * When I on the ```/users/:userId```:
        * I can view the sauces I have submitted and can click a delete button that pulls up a modal for deleting the sauce
            * So our sauce database stays accurate and profiles remain uncluttered
            
## Reviews
### Creating Reviews
* As a logged in user, I want to be able to review a sauce.
    * When I'm on the ```/sauces/:id``` page:
        * I can click on the "Review" button to open a form to rate and review that sauce
            * So that preserve and share my opinion of that sauce.
### Viewing Reviews
* As any user, I want to be able to read the reviews for any sauce.
    * When I'm on the ```/sauces/:id``` page:
        * I can view a list of all reviews.
        * I can see the sauce's aggregate rating.

### Updating Reviews
* As a logged in user, I want to be able to edit my reviews by clicking an Edit button associated with the review. If I have already left a review on a sauce, I cannot make another one ("Edit" button replaces "Add Review" button on sauces page.
    * When I'm on the ```/sauces/:id```
        * I can click "Edit" to update the text of that review and/or my rating.
        * When I open the form to edit, it will repopulate my original review's details (maybe).
            * So that I can easily fix typos and express change of opinion of my reviews.
### Deleting Reviews
* As a logged in user, I want to be able to delete my review.
    * When I'm on the ```/reviews/:id``` page:
        * I can click "Delete" to remove my review.
        * Upon deletion, I regain the option to submit a new review.
            * So that my review is no longer visible to other users.
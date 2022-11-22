## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### Log in
  * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
  * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent FauxTweets.
        * So that I can easily log out to keep my information secure.
## Fast-Forwards
### Upload Fast-Forwards
* As a logged in user, I want to be able to post new Fast-Forward videos.
  * When I'm on the /new-fast-forward page:
    * I can upload a new video.
      * So that I can share my content with the world.
### Viewing Fast-forwards
* As a logged in or logged out user, I want to be able to view a feed of the top Fast-Forwards.

* When I'm on the / page:
  * I can view a feed of recent or high-performing Fast-Forwards that I can scroll.
    * So that I can veiw and interact with the Fast-Forwards of other content-creators around the world.

* When I'm on the profile page of another creator (/@username) page:
  * I can view the Fast-Forwards that this creator has uploaded, as well as the associated likes and comments.
### Updating FastForwards
* As a logged in user, I want to be able to edit my Fast-Forwards by clicking an Edit button associated with the Fast-Forward from my profile page.
  * When I'm on my profile page (@username):
    * I can click "Edit" to make permanent changes to the caption, or the visibility to the Fast-Forward I have posted.
      * So that I can fix any errors I make in my Fast-Forwards.
### Deleting Fast-Forwards
* As a logged in user, I want to be able to delete my Fast-Forwards by clicking a Delete button associated with the Fast-Forward on my profile page.
  * When I'm on my profile page (@username):
    * I can click "Delete" to permanently delete a Fast-Forward I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.
## Comments
### Add Comments
* As a logged in user, I want to be able to add comments to posts and have other creators see those comments.
  * When I'm on the /fast-forward/:id page of a Fast-Forward:
    * I can click a button to add a comment.
      * So that I can post a comment to that creator's Fast-Forward.
### Viewing Comments
* When I'm on the /fast-forward/:id page:
  * I can view a feed of comments posted to the creator's Fast-Forward that I can scroll.
    * So that I can view and interact with the content of other content-creators.
### Edit Comments
* As a logged in user, I want to be able to edit comments on fast-Forward posts.
  * When I'm on the /fast-forward/:id page:
    * I can click a button to edit a comment that is mine.
      * So that I can fix any errors in my comment.
### Deleting Comments
* As a logged in user, I want to be able to delete my comments on a creator's Fast-Forward.
  * When I'm on a content-creators post:
    * I can click an icon under my comments that will allow. my to delete that comment.
      * so that I can remove any unwanted comments from creator's posts.

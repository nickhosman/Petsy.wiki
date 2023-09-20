## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the site via a sign-up form
  * When I am viewing the sign up modal:
    * I would like to be able to enter my email, username, and password on a clearly laid out form
    * I would like to be logged in to the website upon successful submission of the sign-up form
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the site to inform me of any validations I failed to pass, and repopulate the form with my valid entries
      * So that I can try again without needing to refill fields I entered valid data into

### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When viewing the log in modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful submission of the form
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the site to inform me of the validations I failed to pass, and repopulate the form with my valid entries
      * So that I can try again without needing to refill fields I entered valid data for

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the log in and sign up forms that allows me to visit the site as a guest without signing up or logging in
  * When I'm viewing either the sign up or login forms:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying product listings
      * So that I can easily log out to keep my information secure

## Product Listings
### Create Listing
* As a logged in user, I want to be able to list a new product via an easy to find menu option on the navigation bar.
  * While on any page of the site:
    * I can click on a 'List a Product' button on a dropdown menu to be taken to the /new-listing page
      * So I can easily navigate to the new listing page
  * While I'm viewing the 'new-listing' form:
    * I would like to be able to enter the product name, a description, a price, and choose from a selection of Categories that fit the product on a clearly laid out form
    * I would like to be redirected to the '/my-products' page upon successful submission of the form
      * So I can easily view my new listing
  * When I enter invalid data on the new listing form:
    * I would like the site to inform me of the validations I failed to pass, and repopulate the form with my valid entries
      * So that I can try again without needing to refill fields I entered valid data into

### Viewing Listings
* As a logged in _or_ logged out user, I want to be able to view a selection of products
  * When I am on the '/' page:
    * I can view __________ listed products

* As a logged in _or_ logged out user, I want to be able to search and filter listings through search terms and tags
  * When I am on any page of the site:
    * I should be able to type into a clearly visible search bar to find products related to my search terms
  * When I am on the '/search' page:
    * I would like to be able to choose the order of the displayed products through a drop down menu labelled "Order by"
      * So that I can more easily find what I'm looking for
    * I would like to be able to filter the search results by categories or tags through a drop down menu labelled "Filter by"
      * So that I can more easily find what I'm looking for

* As a logged in _or_ logged out user, I want to be able to view a specific Product and it's associated reviews
  * When I am on the '/products/:id' page:
    * I can view information about the product, as well as associated reviews

* As a logged in user, I want to be able to view all of the products that I have listed
  * When I am on any page of the site:
    * I should be able to open a dropdown menu from the navigation bar that includes the option "Manage Products" that, when clicked, will navigate me to the '/products/manage' page
      * So that I can easily find a collection of my own listings
    

### Updating Listings
* As a logged in user, I want to be able to edit my listings by clicking on an Edit button associated with the listing
  * When on the '/products/manage' page:
    * I can click "Edit" to make permanent changes to Products I have listed
      * So that I can fix any errors I make in my product listing

### Deleting Listings
* As a logged in user, I want to be able to delete my listings by clicking on a Delete button associated with the listing
  * When on the '/products/manage' page:
    * I can click "Delete" to permanently delete a product listing I have posted
      * So that I can easily remove a product
      


# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
   * When I'm on the `/signup` page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
         * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form.
            * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
          * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear demo user button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/signup` or `/login` pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to the home page
         * So that I can easily log out to keep my information secure.

## Projects
### Viewing Projects
* As a logged in or logged out user, I want to be able to view projects 
   * When I'm on the `/projects` page:
      * I can view and filter for projects to join that are not past their deadline
          * So I can find a projects to join
   * When I'm on the `/users/:user_id/projects` page:
      * I can view projects that I own, even if it is past the deadline
          * So I can view all the projects that I own

### Creating Projects
* As a logged in user, I want to be able to create a project
   * When I'm on any page (because the nav bar will always be visible):
      * I can create a project
          * So I can attract potential team members to join

### Editing Projects
* As a logged in user, I want to be able to edit a project that I own
   * When I'm on the `/projects/:project_id` page:
      * I can edit the project data
          * So I can change the project's information

### Deleting Projects
* As a logged in user, I want to be able to delete a project that I own
   * When I'm on the `/projects/:project_id` page:
      * I can delete the project
          * So I can delete the project

## Roles
### Viewing Roles
* As a logged in user, I want to be able to view roles associated with a project
   * When I'm on the `/projects/:project_id` page:
      * I can view the roles for the project
          * So I can see the roles associated with the project

### Creating Roles
* As a logged in user, I want to be able to create roles for a project that I own
   * When I'm on the `/projects/:project_id` page:
      * I can create a role
          * So I can create a role for the project

### Editing Roles 
* As a logged in user, I want to be able to edit a role for a project that I own
   * When I'm on the `/project/:project_id` page:
      * I can edit the role's data
          * So I can edit the role's data

### Deleting Roles
* As a logged in user, I want to be able to edit a role that I own
   * When I'm on the `/projects/:project_id` page:
      * I can delete the role
          * So I can delete the role


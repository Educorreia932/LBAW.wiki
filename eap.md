# EAP: Architecture Specification and Prototype

> Project vision

## A7: High-level architecture. Privileges. Web resources specification

The architecture of the web application to develop is documented indicating the catalogue of resources and the properties of each resource, including: references to the graphical interfaces, and the format of JSON responses. 

This page presents the documentation for Trade-a-Bid, including the following operations over data: create, read, update, and delete.

This specification adheres to the [OpenAPI](https://swagger.io/specification/) standard using YAML.

### 1. Overview

The modules that will be part of the application.  

| Module                                     | Description                                                                                                                                                                                                                                                                                                                |
|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| M01: Authentication and Individual Profile | Web resources associated with user authentication and individual profile management, includes the following system features: sign in/sign out, registration, credential recovery, viewing and editing personal information and change settings.                                                                            |
| M02: Auctions                              | Web resources associated with auctions, includes the following system features: auction listing and search, view and edit auction details, create and delete auctions, bookmark auctions.                                                                                                                                  |
| M03: User                                  | Web resources associated with user, includes the following system features: user listing and search, view user profile, review user, follow user.                                                                                                                                                                          |
| M04: User Administration and Static pages  | Web resources associated with user management, includes the following system features: restrict and ban users, delete user accounts, edit and terminate auctions, change user information, and view system access details for each user. Web resources with static content are associated with this module: About and FAQ. |


### 2. Permissions

Permissions used by each module, necessary to access its data and features.  

<table>
<tbody>
  <tr>
    <td><span style="font-weight:bold">PUB</span></td>
    <td>Public</td>
    <td>Users without privileges</td>
  </tr>
  <tr>
    <td><span style="font-weight:bold">USR</span></td>
    <td>User</td>
    <td>Authenticated users</td>
  </tr>
  <tr>
    <td><span style="font-weight:bold">OWN</span></td>
    <td>Owner</td>
    <td>Owner</td>
  </tr>
  <tr>
    <td><span style="font-weight:bold">ADM</span></td>
    <td>Administrator</td>
    <td>Administrators</td>
  </tr>
</tbody>
</table>

### 3. OpenAPI Specification

This section includes the complete API specification in OpenAPI (YAML).

Additionally there is a link to the OpenAPI YAML file in the group's repository.

Also included is a link to the Swagger generated documentation (for easy navigation).

[Trade-a-Bid Open API specification in Gitlab repository](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/blob/master/openapi.yaml)
[Trade-a-Bid Open API specification in Swagger](https://app.swaggerhub.com/apis/lbaw2112/Trade-a-Bid/1.0)

```yaml
openapi: 3.0.0

info:
  version: "1.0"
  title: "Trade-a-Bid"
  description: "Web Resources Specification (A7) for Trade-a-Bid"
  
servers:
  # Added by API Auto Mocking Plugin
  - description: SwaggerHub API Auto Mocking
    url: https://virtserver.swaggerhub.com/lbaw2112/Trade-a-Bid/1.0
  - url: http://lbaw2112-piu.lbaw-prod.fe.up.pt/
    description: "Production server"

externalDocs:
  description: "Find more info here."
  url: https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/eap
  
tags:
  - name: "M01: Authentication and Individual Profile"
  - name: "M02: Auctions"
  - name: "M03: Users"
  - name: "M04: User Administration and Static pages"
  
paths:
  # M01: Authentication and Individual Profile
  /login:
    get:
      operationId: R101
      summary: "R101: Login Form"
      description: "Provide login form. Access: PUB"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show [UI04 Sign-in](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui04-sign-in)"
    post:
      operationId: R102
      summary: "R102: Login Action"
      description: "Processes the login form submission. Access: PUB"
      tags: 
        - "M01: Authentication and Individual Profile"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:          
                  type: string
                  format: email
                password:    
                  type: string
                  format: password
              required:
                - email
                - password
      responses:
        "302":
          description: "Redirect after processing the login credentials."
          headers:
            location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Successful authentication, redirecting to home page"
                  value: "/"
                302Error:
                  description: "Failed to authenticate. Returning to login form"
                  value: "/login"
  
  /logout:
    post:
      operationId: R103
      summary: "R103: Sign-out"
      description: "Sign-out the current authenticated user. Access: USR, ADM"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "302":
          description: "Redict after processing sign-out"
          headers:
            location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Sign-out successful. Redirecting to home page"
                  value: "/"
  
  /register:
    get:
      operationId: R104
      summary: "R104: Register Form"
      description: "Provide a new user registration form. Access: PUB"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show [UI05 Sign-up](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui05-sign-up)"
    
    post:
      operationId: R105
      summary: "R105: Register new user"
      description: "Processes the form information to register new user. Access: PUB"
      tags:
        - "M01: Authentication and Individual Profile"
      
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                username:
                  type: string
                email:
                  type: string
                  format: email
                phone:
                  type: string
                  format: phone
                password:
                  type: string
                  format: password
                confirmationPassword:
                  type: string
                  format: password
                termsService:
                  type: boolean
              required:
                - name
                - username
                - email
                - phone
                - password
                - confirmationPassword
                - termsService

      responses:
        "302":
          description: "Redirect after processing new user information"
          headers:
            location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Sucessful registration. Redirecting to home page"
                  value: "/"
                302Error:
                  description: "Failed registration. Redirecting back to register form"
                  value: "/register"
      
  /users/me:
    get: 
      operationId: R106
      summary: "R106: View your profile"
      description: "Show user profile Access: USR"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show [UI04 Sign-in](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui10-public-profile)"
  
  /user/settings_account:
    get:
      operationId: R107
      summary: "R107: Edit user profile"
      description: "Provide a form with the user's data to be edited. Access: USR"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show [UI04 Sign-in](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui11-settings)"

    post:
      operationId: R108
      summary: "R108: Edit user profile"
      description: "Processes the form information to update user information. Acess: USR"
      tags:
       - "M01: Authentication and Individual Profile"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name: 
                  type: string
                username: 
                  type: string
                email: 
                  type: string
                  format: email
                image:
                  type: string
                  format: binary
      responses:
        "302":
          description: 'Redirect after processing new account settings.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Account settings saved. Redirect to profile page."
                  value: "/user/{id}"
                302Failure:
                  description: "Couldn't save settings. Redirect to settings page."
                  value: "/user/settings_account"
                  
  /user/settings_account/delete:
    post:
      operationId: R113
      summary: "R113: Delete account"
      description: "Deletes all your personal information and account"
      responses:
        "302":
          description: 'Redirect after processing account deletion.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Account deleted. Redirect to home page."
                  value: "/"
                302Failure:
                  description: "Couldn't delete account. Redirect to settings page."
                  value: "/user/settings_account"

  /user/settings_privacy:
    get:
      operationId: R109
      summary: "R109: Edit privacy settings"
      description: "Provide a form with the user's privacy settings to be edited. Access: USR"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show [UI04 Sign-in](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui11-settings)"

    post:
      operationId: R110
      summary: "R110: Edit privacy settings"
      description: "Processes the form information to update user information. Acess: USR"
      tags:
       - "M01: Authentication and Individual Profile"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                switch-nsf: 
                  type: boolean
                switch-use-data: 
                  type: boolean
                email: 
                  type: string
                switch-notifications:
                  type: boolean
                switch-outbid-notifications:
                  type: boolean
                switch-start-auction-notifications:
                  type: boolean
                switch-user-activity-notifications:
                  type: boolean
      responses:
        "302":
          description: 'Redirect after processing privacy settings.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Privacy settings saved. Redirect to profile page."
                  value: "/user/{id}"
                302Failure:
                  description: "Couldn't save privacy settings. Redirect to profile page."
                  value: "/user/{id}"

  /user/settings_security:
    get:
      operationId: R111
      summary: "R111: Edit security settings"
      description: "Provide a form with passwords fields to be edited. Access: USR"
      tags:
        - "M01: Authentication and Individual Profile"
      responses:
        "200":
          description: "Ok. Show [UI04 Sign-in](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui11-settings)"
                  
    post:
      operationId: R112
      summary: "R112: Edit security settings"
      description: "Processes the form information to update user's password. Acess: USR"
      tags:
       - "M01: Authentication and Individual Profile"
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                pwd: 
                  type: string
                  format: password
                pwd-new:
                  type: string
                  format: password
                pwd-confirmed:
                  type: string
                  format: passowrd         
      responses:
        "302":
          description: 'Redirect after processing security changes.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Security settings saved. Redirect to profile page."
                  value: "/user/{id}"
                302Failure:
                  description: "Couldn't save security settings. Redirect to profile page."
                  value: "/user/{id}"

  # M02: Auctions

  /auction/create_auction:
    get:
      operationId: R107
      summary: "R107: Create auction form"
      description: "Provide a new auction registration form. Access: USR"
      tags:
        - "M02: Auctions"
      responses:
        "200":
          description: "Ok. Show [UI08 Create Auction](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui08-create-auction)"

    post:
      operationId: R108
      summary: "R108: Create an auction"
      description: "Processes the form information to create an auction. Access: USR"
      tags:
        - "M02: Auctions"
      
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                description:
                  type: string
                startDate:
                  type: string
                  format: date
                startTime:
                  type: string
                  format: time
                endDate:
                  type: string
                  format: date
                endTime:
                  type: string
                  format: time
                startingBid:
                  type: number
                increment:
                  type: number
                isPercentual:
                  type: boolean
                category:
                  type: string
                nsfw:
                  type: boolean
                images:
                  type: array
                  items:
                    type: string
                    format: binary
              required:
                - name
                - description
                - startDate
                - startTime
                - endDate
                - endTime
                - startingBid
                - increment
                - isPercentual
                - category
                - nsfw
                - images
          
      responses:
        "302":
          description: 'Redirect after processing the new auction information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: "Auction created successfully. Redirect to auction page."
                  value: "/auctions/{id}"
                302Failure:
                  description: "Auction couldn't be created. Redirect to create auction form."
                  value: "/auctions/create_auction"
  
  /auction/{id}:
    get:
      operationId: R109
      summary: "R109: View an auction"
      description: "Show auction page. Access: PUB"
      tags:
        - "M02: Auctions"
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
      responses:
        "200":
          description: "Ok. Show [UI07 Auction](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui07-auction)"
  
  /auction/search_results:
    get:
      operationId: R110
      summary: "R110: Search Auctions"
      description: "Searches for auctions and returns the search results as JSON. Access: PUB"
      tags:
        - "M02: Auctions"
      parameters:
        - in: query
          name: category
          description: "Categories to search for"
          schema:
            type: array
            items:
              type: string
          required: false
        - in: query
          name: min_bid_value
          description: "Minimum value for the current bid of an auction"
          schema:
            type: number
            format: money
          required: false
        - in: query
          name: max_bid_value
          description: "Maximum value for the current bid of an auction"
          schema:
            type: number
            format: money
          required: false
        - in: query
          name: followed_users
          description: "Boolean with the flag to search for followed users"
          schema:
            type: boolean
          required: false
        - in: query
          name: status
          description: "Specific auction status, i.e. Open and/or Scheduled auctions"
          schema:
            type: array
            items:
              type: string
          required: false
        - in: query
          name: username
          description: "Search for specific usernames"
          schema:
            type: string
          required: false
        - in: query
          name: search_text
          description: "String to use for full-text search"
          schema:
            type: string
          required: false
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    title:
                      type: string
                    seller:
                      type: string
                    current_bid:
                      type: number
                      format: money
                    personal_bid:
                      type: number
                      format: money
                    start_date:
                      type: string
                      format: date
                    end_date:
                      type: string
                      format: date
                    bookmarked:
                      type: boolean
                    thumb_image:
                      type: string
                      format: binary
                    status:
                      type: string
              example:
                - id: 1
                  title: "Foo Fighters - Greatest Hits MP3"
                  seller: "ffighters"
                  current_bid: 125.3
                  personal_bid: 123.59
                  start_date: "2021-03-13 12:00:00"
                  end_date: "2021-03-27 12:00:00"
                  bookmarked: true
                  thumb_image: image
                  status: "Open"
                - id: 6
                  title: "Fighters Legacy - STEAM KEY"
                  seller: "ppenguin"
                  current_bid: 103.03
                  personal_bid: null
                  start_date: "2021-02-12 12:00:00"
                  end_date: "2021-03-20 12:00:00"
                  bookmarked: false
                  thumb_image: image
                  status: "Open"

  # M03: Users
  /users/{username}:
    get:
      operationId: R114
      summary: "R114: User profile"
      description: "Shows a user profile. Access: PUB"
      tags:
        - "M03: Users"
      parameters:
        - in: path
          name: username
          schema:
            type: string
          required: true
      responses:
        "200":
          description: "Ok. Show [UI10 Public Profile](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/wikis/er#ui10-public-profile)"

  /users/search_results:
    get:
      operationId: R111
      summary: "R111: Search Users"
      description: "Searches for users and returns the search results as JSON. Access: PUB"
      tags:
        - "M03: Users"
      parameters:
        - in: query
          name: has_auctions           # TODO maybe add more options?
          description: "Search only for users who have auctions"
          schema:
            type: boolean
          required: false
        - in: query
          name: followed_users
          description: "Boolean indicating if only followed users should be displayed"
          schema:
            type: boolean
          required: false
        - in: query
          name: min_rating
          description: "Minimum value for a user's rating"
          schema:
            type: integer
          required: false
        - in: query
          name: max_rating
          description: "Maximum value for a user's rating"
          schema:
            type: integer
          required: false
        - in: query
          name: min_register_date
          description: "Minimum account creation date"
          schema:
            type: string
            format: date
          required: false
        - in: query
          name: max_register_date
          description: "Maximum account creation date"
          schema:
            type: string
            format: date
          required: false
        - in: query
          name: search_text
          description: "String to use for full-text search"
          schema:
            type: string
          required: false
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    name:
                      type: string
                    username:
                      type: string
                    profile_image:
                      type: string
                      format: binary
                    joined:
                      type: string
                      format: date
                    followed:
                      type: boolean
                    rating:
                      type: integer
              example:
                - id: 4
                  name: "Old Monk"
                  username: "old_monk"
                  profile_image: image
                  joined: "2021-04-15 16:00:00"
                  followed: true
                  rating: 56
                - id: 9
                  name: "Farm Worker"
                  username: "ppenguin"
                  profile_image: image
                  joined: "2021-03-01 15:30:00"
                  followed: false
                  rating: 343

  # M04  User Administration and Static pages
  /admin/user_management:
    get:
      operationId: R112
      summary: "R112: Manage banned users"
      description: "Displays banned users to be managed by an administrator. Access: ADM"
      tags:
        - "M04: User Administration and Static pages"
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    username:
                      type: string
                    permissions:   # boolean?
                      type: array
                      items:
                        type: boolean 
                    reason:
                      type: string
                      format: category
                    joined:
                      type: string
                      format: date
              example:
                - id: 5
                  username: "markhamill"
                  permissions:
                    - true
                    - false
                    - false    
                  reason: "Fraudulent Behaviour"
                  joined: "2021-04-15 16:00:00"
                - id: 7
                  username: "johndoe"
                  permissions:
                    - false
                    - false
                    - true    
                  reason: "Fraudulent Behaviour"
                  joined: "2021-04-15 17:00:00"
  
  /admin/reported_users:
    get:
      operationId: R113
      summary: "R113: View reported users"
      description: "Displays all reported users. Access: ADM"
      tags:
        - "M04: User Administration and Static pages"
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    username:
                      type: string
                    reason:
                      type: string
                      format: category
                    details:
                      type: string
                    date:
                      type: string
                      format: date
              example:
                - id: 5
                  username: "markhamill"
                  reason: "Fraudulent Behaviour"   
                  details: "Improper username"
                  date: "2021-02-12 17:00:00"
                - id: 7
                  username: "johndoe"    
                  reason: "Fraudulent Behaviour"
                  details: "Improper profile image"
                  date: "2021-04-15 18:00:00"
  
  /admin/auction_management:
    get:
      operationId: R114
      summary: "R114: Manage reported auctions"
      description: "Displays all auctions to be managed by an administrator. Access: ADM"
      tags:
        - "M04: User Administration and Static pages"
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    title:
                      type: string
                    status:         # boolean?
                      type: array
                      items:
                        type: boolean 
                    details:
                      type: string
                    start_date:
                      type: string
                      format: date
                    end_date:
                      type: string
                      format: date
              example:
                - id: 5
                  title: "Siksong Steam Key"
                  status:
                    - true
                    - false
                    - false
                    - false
                  details: "Attempt to sell unreleased game"
                  start_date: "2021-02-12 17:00:00"
                  end_date: "2021-02-14 17:00:00"
                - id: 7
                  title: "Hades Steam Key"    
                  status:
                  - false
                  - true
                  - false
                  - false
                  details: "Using images from other games"
                  start_date: "2021-02-14 12:00:00"
                  end_date: "2021-02-15 12:00:00"

  /admin/reported_auctions:
    get:
      operationId: R115
      summary: "R115: View all reported auctions"
      description: "Displays all auction reports. Access: ADM"
      tags:
        - "M04: User Administration and Static pages"
      responses:
        "200":
          description: "Success"
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    title:
                      type: string
                    reason:
                      type: string
                      format: category
                    details:
                      type: string
                    date:
                      type: string
                      format: date
              example:
                - id: 5
                  title: "Siksong Steam Key"
                  reason: "Fraudulent Behaviour"
                  details: "Attempt to sell unreleased game"
                  date: "2021-02-12 17:00:00"
                - id: 4
                  title: "Hades Steam Key"    
                  reason: "Improper auction pictures"
                  details: "Using images from other games"
                  date: "2021-02-15 12:00:00"
```

---


## A8: Vertical prototype

The Vertical Prototype includes the implementation of two or more user stories (the simplest) and aims to validate the architecture presented, also serving to gain familiarity with the technologies used in the project.

The implementation is based on the [LBAW Framework](https://git.fe.up.pt/lbaw/template-laravel) and include work on all layers of the architecture of the solution to implement: user interface, business logic and data access. The prototype includes the implementation of pages of visualization, insertion, edition and removal of information; the control of permissions in the access to the implemented pages; and a presentation of error and success messages.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US001                | See Home               | High                       | As a *User*, I want to access the home page, so I can have a general view of the website|
| US005      | View auction                  | High     | As a *User*, I want to check auctions' information, so that I'm informed in greater detail about it|
| US006      | View user profile             | High     | As a *User*, I want to check a user's profile, so that I'm informed about their rating, name, description, and auctions|
| US007      | See About                     | Medium   | As a *User*, I want to access the About page, so I can see the website's complete description|
| US010      | See FAQ                       | Low      | As a *User*, I want to access the FAQ, so that I can see the frequently asked questions to clarify common issues|
| US101      | Sign-up       | High     | As a *Guest*, I want to register a new account, so I can authenticate myself|
| US102      | Sign-in       | High     | As a *Guest*, I_ want to authenticate into the system, so that I access privileged information and participate in auctions|
| US207      | Sign-out                          | High     | As an *Authenticated Member*, I want to log out from the system, so that my session is terminated |
| US208      | Consult bookmarked auctions       | High     | As an *Authenticated Member*, I want to consult my bookmarked auctions, so that I can easily remember what auctions I saved|
| US210      | Consult auctions history          | High     | As an *Authenticated Member*, I want to consult previous auctions I created, so that I can easily revisit them|
| US213      | Follow User                       | Medium   | As an *Authenticated Member*, I want to follow a user, so that I can reach their profile easier and stay informed about their auctions                                       |
| US214      | Unfollow User                     | Medium   | As an *Authenticated Member*, I want to unfollow a user, so that I'm no longer notified about their activity                                                                |
| US303      | Bookmark add           | High     | As a *Bidder*, I want to add auctions to my bookmarks, so I can easily keep track of their updates           |
| US304      | Bookmark remove        | High     | As a *Bidder*, I want to remove auctions from my bookmarks, so I can stop keeping track of their updates     |
| US401      | Create an auction                             | High     | As a *Seller*, I want to create an auction, so that I can sell my product             |
| US402      | Set base price for auction                    | High     | As a *Seller*, I want to set the base price for an auction, so the product doesn't get lowballed|
| US403      | Delete auction                                | High     | As a *Seller*, I want to delete an auction, so that it isn't available anymore        |
| US506      | Sign-out                | High     | As an *Admin*, I want to log out from the system, so that my session is terminated                          |



...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

> Module M01: Module Name

| Web Resource Reference      | URL                          |
| --------------------------- | ---------------------------- | 
| R101: Login Form            | /login                       |
| R102: Login Action          | /POST/login                  |
| R103: Logout                | logout                       | 
| R104: Register Form         | /register                    |
| R105: Register Action       | /POST/register               | 
| R106: View your profile     | /users/me                    | 
| R201: Create Auction        | /auction/create_auction      | 
| R202: Create Auction Action | /POST/auction/create_auction | 
| R203: View an Auction       | /auction/{id}                |
| R205: Delete an Auction     | /auction/{id}/delete         | 
| R206: Edit Auction Form     | /auction/{id}/edit           |
| R207: Edit Auction Action   | /POST/auction/{id}/edit      |
| R208: Report Auction Form   | /auction{id}/report          |
| R209: Report Auction Action | /auction/{id}/report         | 


> Module M02: Auctions

| Web Resource Reference      | URL                          |
| --------------------------- | ---------------------------- | 
| R201: Create Auction        | /auction/create_auction      | 
| R202: Create Auction Action | /POST/auction/create_auction | 
| R203: View an Auction       | /auction/{id}                |
| R205: Delete an Auction     | /auction/{id}/delete         | 
| R206: Edit Auction Form     | /auction/{id}/edit           |
| R207: Edit Auction Action   | /POST/auction/{id}/edit      |
| R208: Report Auction Form   | /auction{id}/report          |
| R209: Report Auction Action | /auction/{id}/report         |


> Module M03: Auctions

| Web Resource Reference      | URL                          |
| --------------------------- | ---------------------------- | 
| R201: Create Auction        | /auction/create_auction      | 



> Module M04: User Administration and Static pages

| Web Resource Reference      | URL                          |
| --------------------------- | ---------------------------- | 
| R301: User Public Profile   | /faq      | 
| R406: About                 | /about | 


### 2. Prototype

The prototype is available at http://lbaw2112-piu.lbaw-prod.fe.up.pt/

Credentials:

**Admin user:** admin@fe.up.pt/password 
**Regular user:** userx@fe.up.pt/password 

The code is available at https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112

---

## Revision history

Changes made to the first submission:

- None so far

***

GROUP2112, 30/04/2021

* Eduardo Correia, up201806433@fe.up.pt 
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt
* Tiago Silva, up201806516@fe.up.pt

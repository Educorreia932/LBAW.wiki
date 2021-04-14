# EAP: Architecture Specification and Prototype

> Project vision

## A7: High-level architecture. Privileges. Web resources specification

The architecture of the web application to develop is documented indicating the catalogue of resources and the properties of each resource, including: references to the graphical interfaces, and the format of JSON responses. This page presents the documentation for MediaLibrary, including the following operations over data: create, read, update, and delete.

This specification adheres to the OpenAPI standard using YAML.

### 1. Overview

> Identify and overview the modules that will be part of the application.  


| Module                                     | Description                                                                                                                                                                                                                 |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M01: Authentication and Individual Profile | Web resources associated with user authentication and individual profile management, includes the following system features: sign in/sign out, registration, credential recovery, viewing and editing personal information and change settings. |
| M02: Auctions                              | Web resources associated with auctions, includes the following system features: auction listing and search, view and edit auction details, create and delete auctions, bookmark auctions.                                   |
| M03: User                                  | Web resources associated with user, includes the following system features: user listing and search, view user profile, review user, follow user.                                                                           |
| M04: User Administration and Static pages  | Web resources associated with user management, includes the following system features: restrict and ban users, delete user accounts, edit and terminate auctions, change user information, and view system access details for each user. Web resources with static content are associated with this module: About and FAQ.                                  |


### 2. Permissions

> Define the permissions used by each module, necessary to access its data and features.  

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

OpenAPI specification in YAML format to describe the web application's web resources.

Link to the `.yaml` file in the group's repository.

Link to the Swagger generated documentation (e.g. `https://app.swaggerhub.com/apis-docs/...`).

```yaml
openapi: 3.0.0

...
```

---


## A8: Vertical prototype

> Brief presentation of the artefact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01                 | Name of the user story | Priority of the user story | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

> Module M01: Module Name  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name  

...

### 2. Prototype

> URL of the prototype plus user credentials necessary to test all features.  
> Link to the prototype source code in the group's git repository.  


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP21gg, DD/MM/2021
 
* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...

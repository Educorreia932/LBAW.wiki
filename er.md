# ER: Requirements Specification Component

> Project vision

## A1: Trade-a-Bid

This project intends to specify, develop and promote an online auction platform for users to buy and sell all kinds of digital products, such as e-Books, digital keys or subscriptions, through a bidding system.

Currently, most websites that provide auction services focus on physical items that must be transported from the seller to the buyer, which entails various complications such as creating false addresses to bypass shipping costs and using built-in or third party messaging applications to transfer the item bought. Therefore we seek to explore this untapped market and create a web platform to auction exclusively digital products.

Our platform will provide an array of useful features for the users, such as tracking, saving, planning, searching (with different criteria) and creating auctions, with a fluent, responsive, straightforward design in mind, focusing on the ease of use and the general user experience. Users will be able to rate and review each other in order to build their reputations and allow other users to feel safer on the platform.

Users will be categorized by groups with different permissions, such as unregistered, registered and admin. The unregistered users are only allowed the browse the website, without participating, whereas registered users might both sell products or bid on open auctions. The admins are superuser accounts whose role is to manage and regulate any anomaly or discrepancy within the platform. As these accounts' sole purpose is management, they are not allowed to participate in auctions. Registered users might have their account linked to an external OAuth API.

---


## A2: Actors and User stories

> Brief presentation of the product.  
> Brief presentation of the artefact goals.

### 1. Actors

For the **Trade-a-Bid** system, the actors are represented in *Figure 1* and described in *Table 1*.

> Diagram identifying actors and their relationships.  
> Table identifying actors, including a brief description and examples.

![Actors Diagram](https://i.imgur.com/oECBbkq.png)

Figure 1: Actors.

| Name      | Description                                                                                                                   | Examples |
| --------- |:----------------------------------------------------------------------------------------------------------------------------- | -------- |
| User      | Generic user that has access to public information and can perform actions such as search, view auctions, and user profiles   | N/A      |
| Guest     | Unauthenticated user that can register itself (sign-up) or login (sign-in) in the system                                      | N/A      |
| Member    | Authenticated user that is logged in its personal account                                                                     | janedoe  |
| Bidder    | Authenticated user that participates on an auction as a potential buyer                                                       | janedoe  |
| Seller    | Authenticated user that puts up an item their are selling for bidding                                                         | janedoe  |
| Admin     | Authenticated user that is responsible for the management of users and for some specific supervisory and moderation functions | admin    |
| OAuth API | External OAuth API that is used to manage the registration and authentication into the system                                 | Github   |

Table 1: Actor's description

### 2. User Stories

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended structure).

#### 2.1. User

| Identifier | Name                         | Priority | Description                                                                                                                        |
| ---------- | ---------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| US01       | See Home                     | High     | As a *User*, I want to access the home page, so I can have a general view of the website                                           |
| US02       | See About                    | Medium   | As a *User*, I want to access the about page, so I can see the website's complete description                                      |
| US03       | See Contact                  | Medium   | As a *User*, I want to access contacts about the system's maintainers, so that I can report any technical issues and give feedback |
| US04       | See FAQ                      | Low      | As an User, I want to access the FAQ, so that I can see Frequently Asked Questions                                                 |
| US05       | Search                       | High     | As a *User*, I want to search for auctions using different criteria                                                                |
| US06       | Consult auctions             | High     | As a *User*, I want to check auctions' information, so that I'm informed in greater detail about it                                |
| US07       | Consult user profiles        | High     | As a *User*, I want to check other user profiles, so that I'm informed about their rating, name, description and auctions          |
| US08       | Filter inappropriate content | Medium   | As a *User*, I want to filter auctions by their content's mature rating, so that I can be in control of my experience              |
| US09       | See statistics               | Medium   | As an User I want to check usage statistics (for example the most bidded auctions), so that I stay informede                       |

Table 2: User's user stories

#### 2.2. Guest

| Identifier | Name          | Priority | Description                                                                                                                                                        |
| ---------- | ------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| US11       | Sign-up       | High     | As a *Guest*, I want to register a new account, so I can authenticate myself                                                                                       |
| US12       | Sign-in       | High     | As a *Guest*, I want to authenticate into the system, so that I access priviledged information and participate in auctions                                         |
| US13       | OAuth Sign-up | Low      | As a *Guest*, I want to register a new account linked to an external account service, so I can authenticate myself                                                 |
| US14       | OAuth Sign-in | Low      | As a *Guest*, I want to authenticate into the system through an external account service, so that I can access priviledged information and participate in auctions |

Table 3: Guest's user stories

#### 2.3. Member

| Identifier | Name               | Priority | Description                                                                                                           |
| ---------- | ------------------ | -------- | --------------------------------------------------------------------------------------------------------------------- |
| US21       | Edit profile       | High     | As a *Member*, I want to edit my profile information, so it can always be updated                                     |
| US22       | Report user        | High     | As a *Member*, I want to report users, so the platform is kept safe and friendly                                      |
| US23       | Rate user          | High     | As a *Member*, I want to rate users, so I can reward good sellers and punish bad ones                                 |
| US24       | Consult statistics | Medium   | As a *Member*, I want to consult personal statistics, so that I'm informed about how much I've spent and earnt so far |
| US25 | Delete account | High | As a *Member*, I want to delete my account, "so I'm not a member anymore lmao"

Table 4: Member's user stories

#### 2.4. Bidder

| Identifier | Name                   | Priority | Description                                                                                                         |
| ---------- | ---------------------- |:-------- | ------------------------------------------------------------------------------------------------------------------- |
| US31       | Bid                    | High     | As a *Bidder*, I want to bid on current auctions, so I can aquire the item in question                              |
| US32       | Notify outbid          | High     | As a *Bidder*, I want to be notified when I am outbidded in an auction, so I may make another bid                   |
| US33       | Bookmark add           | High     | As a *Bidder*, I want to add auctions to my bookmarks, so I can easily keep track of its updates                    |
| US34       | Bookmark remove        | High     | As a *Bidder*, I want to remove auctions from my bookmarks, so I can stop keeping track of of its updates           |
| US35       | Notify auction opening | High     | As a *Bidder*, I want to be notified when an auction I have bookmarked opens, so I may take action and place my bid |

Table 5: Buyer's user stories

#### 2.5. Seller

| Identifier | Name                                          | Priority | Description                                                                                                       |
| ---------- | --------------------------------------------- | -------- |:----------------------------------------------------------------------------------------------------------------- |
| US41       | Create an auction to sell an item             | High     | As a *Seller*, I want to create an auction, so that I can sell my product                                         |
| US42       | Get notification about the auctions I created | Medium   | As a *Seller*, I want to receive notifications about the auctions I created, so that I can keep track of the bids |
| US43       | Schedule auctions                             | Medium   | As a *Seller*, I want to schedule auctions for my items, so I can inform possible buyers beforehand               |
| US44       | Set base price for auction                    | High     | As a *Seller*, I want to set the base price for an auction, so the product doesn't get lowballed                  |

Table 6: Seller's user stories

#### 2.6. Admin

| Identifier | Name             | Priority | Description                                                                                                                       |
| ---------- | ---------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| US51       | Restrict user    | High     | As an *Admin*, I want to restrict users, so that they are prohibited from participating in auctions or create new ones            |
| US52       | Ban/Restore user | High     | As an *Admin*, I want to ban users who do not comply with the rules of the site, so they cannot access the site's functionalities |
| US54       | Accept user      | High     | As an *Admin*, I want to accept the registration of a new system user, so that he can access restricted content                   |

Table 7: Administrator's user stories


### 3. Supplementary Requirements

> Annex including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

| Identifier | Name              | Description                                                                                                                  |
| ---------- |:----------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| BR01       | Auction identity  | The same member cannot bid on an auction they created                                                                        |
| BR02       | Selling date      | The selling date must be greater than the date the item was put to sale                                                      |
| BR03       | Auction duration  | The auction must have a specified duration, within a limit, after which it will close and the item either is sold or not     |
| BR04       | Digital items     | All items sold in auctions must have a digital nature and must not require shipping for the buyer to adquire them            |
| BR05       | Payment Guarantee | The winning bidder of an auction must be sure they are able to pay the quantity they bidded within an acceptable time period |

#### 3.2. Technical requirements

| Identifier | Name                 | Description                                                                                                                                              |
| ---------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TR01       | Availability         | The system must be available 99 percent of the time in each 24-hour period                                                                               |
| TR02       | Accessibility        | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use (except IE). |
| TR03       | Database             | The system must used a PostgreSQL 13.2 database management                                                                                               |
| TR04       | Framework limitation | The system should only use complex frameworks after the prototype has been developed                                                                     |
| TR05       | Performance          | The system should have response times shorter than 2s to retain the user's attention                                                                     |
| TR06       | Robustness           | The system must be prepared to handle and continue operating when runtime errors occur                                                                   |
| TR07       | Portability          | The server-side system should work across multiple platforms (Windows, Linux, Mac OS, etc.)                                                              |
| TR08       | Scalability          | The system must be prepared to deal with the growth in the number of users and their actions                                                             |
| TR09       | Security             | The system shall protect information from unauthorised access through the use of an authentication and verification system                               |
| TR10       | Utility              | The system must be useful, otherwise people wouldn't use it                                                                                              |
| TR11       | Usability            | The system should be simple and easy to use                                                                                                              |
| TR12       | Web application      | The system should be implemented as a web application with dynamic pages using the most up to date technologies (HTML5, CSS3, JavaScript,and PHP)        |

#### 3.3. Restrictions

| Identifier | Name                 | Description                                                                           |
| ---------- | -------------------- |:------------------------------------------------------------------------------------- |
| C01        | Deadline             | The system should be ready before the end of the semester                             |


---
|

## A3: User Interface Prototype

> Brief presentation of the product.  
> Brief presentation of the artefact goals.


### 1. Interface and common features

> Screenshots highlighting the main elements of the interface, for desktop and mobile.


### 2. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each screen must be identified in the sitemap.  
> Multiple pages of the same screen (e.g. student profile in SIGARRA) are presented as page stacks.


### 3. Storyboards

> Storyboards for the main use cases of the system.  
> Do not include trivial use cases.


### 4. Interfaces

> Screenshots, structured in subsections, including a reference, a description and a URL to the working version.

#### UI01: Home

#### UI02: About


### 4. Hand-made materials

> Include digitization of the hand-made materials, particularly the wireflows. 


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ...

***
GROUP2112, 09/02/2021

* Eduardo Correia, up201806433@fe.up.pt
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt
* Tiago Silva, up201806516@fe.up.pt
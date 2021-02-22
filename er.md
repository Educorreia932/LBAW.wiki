# ER: Requirements Specification Component

## A1: Trade-a-Bid

This project intends to specify, develop and promote an online auction platform for users to buy and sell all kinds of digital products, such as e-Books, digital keys or subscriptions, through a bidding system.

Currently, most websites that provide auction services focus on physical items that must be transported from the seller to the buyer, which entails various complications such as creating false addresses to bypass shipping costs and using built-in or third party messaging applications to transfer the item bought. Therefore we seek to explore this untapped market and create a web platform to auction exclusively digital products.

Our platform will provide an array of useful features for the users, such as tracking, saving, planning, searching (with different criteria) and creating auctions, with a fluent, responsive, straightforward design in mind, focusing on the ease of use and the general user experience. Users will be able to rate and review each other in order to build their reputations and allow other users to feel safer on the platform.

Users will be categorized by groups with different permissions, such as unregistered, registered and admin. The unregistered users are only allowed the browse the website, without participating, whereas registered users might both sell products or bid on open auctions. The admins are superuser accounts whose role is to manage and regulate any anomaly or discrepancy within the platform. As these accounts' sole purpose is management, they are not allowed to participate in auctions. Registered users might have their account linked to an external OAuth API.

---


## A2: Actors and User stories

This artifact contains the specification of the actors and their users stories, serving as agile documentation of project requirements.

### 1. Actors

For the **Trade-a-Bid** system, the actors are represented in *Figure 1* and described in *Table 1*.

![Actors Diagram](https://i.imgur.com/LpnvsQp.png)

Figure 1: Actors.

| Name      | Description                                                                                                                 | Examples         |
| --------- |:--------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| User      | Generic user that has access to public information and can perform actions such as search, view auctions, and user profiles | N/A              |
| Guest     | Unauthenticated user that can register itself (sign-up) or login (sign-in) in the system                                    | N/A              |
| Member    | Authenticated user that is logged in its personal account                                                                   | janedoe          |
| Bidder    | Authenticated user that participates on an auction as a potential buyer                                                     | janedoe          |
| Seller    | Authenticated user that puts up an item their are selling for bidding                                                       | janedoe          |
| Admin     | Authenticated user that is responsible for the management, supervision and moderation of users and auctions                 | admin            |
| OAuth API | External OAuth API that is used to manage the registration and authentication into the system                               | Github OAuth API |

Table 1: Actor's description

### 2. User Stories

#### 2.1. User

| Identifier | Name                         | Priority | Description                                                                                                                        |
| ---------- | ---------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| US01       | See Home                     | High     | As a *User*, I want to access the home page, so I can have a general view of the website                                           |
| US02       | Search  by name              | High     | As a *User*, I want to search for auctions and users using the search bar, so that I can easily find them                          |
| US03       | Filter search results        | High     | As a *User*, I want to filter search results using different criteria, so that I can further narrow down what I'm searching for    |
| US04       | Sort search results          | High     | As a *User*, I want to sort the search results using different criteria, so that they are ordered                                  |
| US05       | Consult auctions             | High     | As a *User*, I want to check auctions' information, so that I'm informed in greater detail about it                                |
| US06       | Consult user profiles        | High     | As a *User*, I want to check other user profiles, so that I'm informed about their rating, name, description and auctions          |
| US07       | See About                    | Medium   | As a *User*, I want to access the about page, so I can see the website's complete description                                      |
| US08       | See Contact                  | Medium   | As a *User*, I want to access contacts about the system's maintainers, so that I can report any technical issues and give feedback |
| US09       | Consult statistics           | Medium   | As a *User*, I want to check usage statistics (for example the most bidded auctions), so that I stay informed                      |
| US10       | Filter inappropriate content | Medium   | As a *User*, I want to filter auctions by their content's mature rating, so that I can be in control of my experience              |
| US11       | See FAQ                      | Low      | As a *User*, I want to access the FAQ, so that I can see Frequently Asked Questions                                                |
| US12       | Top auctions                 | Low      | As a *User*, I want to check the most popular auctions at the moment, so I have an idea of the current trends                      |

Table 2: User's user stories

#### 2.2. Guest

| Identifier | Name          | Priority | Description                                                                                                                                                        |
| ---------- | ------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| US13       | Sign-up       | High     | As a *Guest*, I want to register a new account, so I can authenticate myself                                                                                       |
| US14       | Sign-in       | High     | As a *Guest*, I_ want to authenticate into the system_, so that I access priviledged information and participate in auctions                                       |
| US15       | OAuth Sign-up | Low      | As a *Guest*, I want to register a new account linked to an external account service, so I can authenticate myself                                                 |
| US16       | OAuth Sign-in | Low      | As a *Guest*, I want to authenticate into the system through an external account service, so that I can access priviledged information and participate in auctions |

Table 3: Guest's user stories

#### 2.3. Member

| Identifier | Name                        | Priority | Description                                                                                                                       |
| ---------- | --------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------- |
| US17       | Edit profile                | High     | As a *Member*, I want to edit my profile information (eg. name, description, profile picture, etc...) so it can always be updated |
| US18       | Report user                 | High     | As a *Member*, I want to report users, so the platform is kept safe and friendly                                                  |
| US19       | Report auction              | High     | As a *Member*, I want to report auctions, so the platform is kept free from fraudalent or indecent auctions                       |
| US20       | Rate user                   | High     | As a *Member*, I want to rate users, so I can reward good sellers and punish bad ones                                             |
| US21       | Delete account              | High     | As a *Member*, I want to delete my account, so my right to be forgotten is respected                                              |
| US22       | Sign-out                    | High     | As a *Member*, I want to log out from the system, so that my session is terminated                                                |
| US23       | Consult bookmarked auctions | High     | As a *Member*, I want to consult my bookmarked auctions, so that I can easily remember what the auctions I saved                  |
| US24       | Consult bidding history     | High     | As a *Member*, I want to consult previous auctions I bidded on, so that I can easily revisit them                                 |
| US25       | Consult auctions history    | High     | As a *Member*, I want to consult previous auctions I created, so that I can easily revisit them                                   |
| US26       | Consult personal statistics | Medium   | As a *Member*, I want to consult personal statistics, so that I'm informed about how much I've spent and earnt so far             |


Table 4: Member's user stories

#### 2.4. Bidder

| Identifier | Name                   | Priority | Description                                                                                                         |
| ---------- | ---------------------- |:-------- | ------------------------------------------------------------------------------------------------------------------- |
| US27       | Bid                    | High     | As a *Bidder*, I want to bid on current auctions, so I can aquire the item in question                              |
| US28       | Notify outbid          | High     | As a *Bidder*, I want to be notified when I am outbidded in an auction, so I may make another bid                   |
| US29       | Bookmark add           | High     | As a *Bidder*, I want to add auctions to my bookmarks, so I can easily keep track of its updates                    |
| US30       | Bookmark remove        | High     | As a *Bidder*, I want to remove auctions from my bookmarks, so I can stop keeping track of of its updates           |
| US31       | Notify auction opening | High     | As a *Bidder*, I want to be notified when an auction I have bookmarked opens, so I may take action and place my bid |

Table 5: Bidder's user stories

#### 2.5. Seller

| Identifier | Name                                          | Priority | Description                                                                                                       |
| ---------- | --------------------------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------- |
| US32       | Create an auction to sell an item             | High     | As a *Seller*, I want to create an auction, so that I can sell my product                                         |
| US33       | Set base price for auction                    | High     | As a *Seller*, I want to set the base price for an auction, so the product doesn't get lowballed                  |
| US34       | Delete auction                                | High     | As a *Seller*, I want to delete an auction, so that it isn't available anymore                                    |
| US35       | Schedule auctions                             | Medium   | As a *Seller*, I want to schedule auctions for my items, so I can inform possible buyers beforehand               |
| US36       | Get notification about the auctions I created | Medium   | As a *Seller*, I want to receive notifications about the auctions I created, so that I can keep track of the bids |

Table 6: Seller's user stories

#### 2.6. Admin

| Identifier | Name                    | Priority | Description                                                                                                                       |     |
| ---------- | ----------------------- | -------- |:--------------------------------------------------------------------------------------------------------------------------------- | --- |
| US37       | Restrict user           | High     | As an *Admin*, I want to restrict users, so that they are prohibited from participating in auctions or create new ones            |     |
| US38       | Ban user                | High     | As an *Admin*, I want to ban users who do not comply with the rules of the site, so they cannot access the site's functionalities |     |
| US39       | Unban user              | High     | As an *Admin*, I want to unban previously banned users, so they can acess the site's functionalities                              |     |
| US40       | Cancel auction          | High     | As an *Admin*, I want to cancel an auction, so I can prevent fraudulent auctions                                                  |     |
| US41       | Check reported auctions | Medium   | As an *Admin*, I want to see all the reported auctions, so I can take the most appropriate measures                                |     |
| US42       | Check reported users    | Medium   | As an *Admin*, I want to have access to all the reported users, so I can take the most apropriate action                          |     |

Table 7: Administrator's user stories


### 3. Supplementary Requirements

#### 3.1. Business rules

| Identifier | Name              | Description                                                                                                                  |
| ---------- |:----------------- |:---------------------------------------------------------------------------------------------------------------------------- |
| BR01       | Auction identity  | The same member cannot bid on an auction they created                                                                        |
| BR02       | Selling date      | The selling date must be greater than the date the item was put to sale                                                      |
| BR03       | Auction duration  | The auction must have a specified duration, within a limit, after which it will close and the item either is sold or not     |
| BR04       | Digital items     | All items sold in auctions must have a digital nature and must not require shipping for the buyer to adquire them            |
| BR05       | Payment guarantee | The winning bidder of an auction must be sure they are able to pay the quantity they bidded within an acceptable time period |
| BR06       | Delete account    | A member may not delete their account, if they have any decurring auctions or bids                                           |
| BR07       | User information  | When a user account is deleted, all user information is erased from the database after a certain period of time              |

#### 3.2. Technical requirements

| Identifier | Name                 | Description                                                                                                                                                        |
| ---------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| TR01       | Availability         | The system must be available 99 percent of the time in each 24-hour period                                                                                         |
| TR02       | Accessibility        | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use (except IE).           |
| TR03       | Ethics               | The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it) |
| TR04       | Database             | The system must used a PostgreSQL 13.2 database management                                                                                                         |
| TR05       | Framework limitation | The system should only use complex frameworks after the prototype has been developed                                                                               |
| TR06       | Performance          | The system should have response times shorter than 2s to retain the user's attention                                                                               |
| TR07       | Robustness           | The system must be prepared to handle and continue operating when runtime errors occur                                                                             |
| TR08       | Portability          | The server-side system should work across multiple platforms (Windows, Linux, Mac OS, etc.)                                                                        |
| TR09       | Scalability          | The system must be prepared to deal with the growth in the number of users and their actions                                                                       |
| TR10       | Security             | The system shall protect information from unauthorised access through the use of an authentication and verification system                                         |
| TR11       | Utility              | The system must be useful, otherwise people wouldn't use it                                                                                                        |
| TR12       | Usability            | The system should be simple and easy to use                                                                                                                        |
| TR13       | Web application      | The system should be implemented as a web application with dynamic pages using the most up to date technologies (HTML5, CSS3, JavaScript,and PHP)                  |

#### 3.3. Restrictions

| Identifier | Name                 | Description                                                                           |
| ---------- | -------------------- |:------------------------------------------------------------------------------------- |
| C01        | Deadline             | The system should be ready before the end of the semester                             |


---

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
GROUP2112, 16/02/2021

* Eduardo Correia, up201806433@fe.up.pt
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt
* Tiago Silva, up201806516@fe.up.pt
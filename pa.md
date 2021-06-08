# PA: Product and Presentation

> Project vision

## A9: Product

> Brief presentation of the product developed.  

### 1. Installation

> Link to the release with the final version of the source code in the group's git repository.  
> Full Docker command to test the group's Docker Hub image using the DBM database.  

> Source code of the final version of the project: https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/tree/PA


> docker run -it -p 8000:80 -e DB_DATABASE="lbaw21gg" -e DB_USERNAME="lbaw21gg" -e DB_PASSWORD="PASSWORD" <DOCKER_USERNAME>/lbaw21gg

### 2. Usage

> URL to the product: http://lbaw2112.lbaw-prod.fe.up.pt  

#### 2.1. Administration Credentials

> Administration URL: URL  

| Username | Password |
| -------- | -------- |
| toilmo   | gacha    |

#### 2.2. User Credentials

| Type          | Username | Password |
| ------------- | -------- | -------- |
| basic account | user 1   | password |
| news editor   | user 1   | password |

### 3. Application Help

> Describe where help has been implemented, pointing to working examples.  

### 4. Input Validation

> Describe how input data was validated, and provide examples to scenarios using HTML validation and server-side validation.  

### 5. Check Accessibility and Usability

> Provide the results of accessibility and usability tests (as PDF files included in the submitted ZIP file on Moodle), using respectively the following checklists:  
> https://ux.sapo.pt/checklists/acessibilidade/  
> https://ux.sapo.pt/checklists/usabilidade/  

### 6. HTML & CSS Validation

> Provide the results (as PDF files included in the submitted ZIP file on Moodle) of the validation of the HTML and CSS code using the following tools:  
> HTML: https://validator.w3.org/nu/  
> CSS: https://jigsaw.w3.org/css-validator/  

### 7. Revisions to the Project

> Describe the revisions made to the project since the requirements specification stage.  

### 8. Implementation Details

#### 8.1. Libraries Used

> Include reference to all the libraries and frameworks used in the product.  
> Include library name and reference, description of the use, and link to the example where it's used in the product.  

Pusher, Anchor.js, Chart.js, NoUISlider.js
Throughout our application, 4 extra libraries were used:
- Anchor.js
  - 


#### 8.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below. 

> If there are new user stories, also include them in this table. 
> The owner of the user story should have the name in **bold**.
> This table should be updated when a user story is completed and another one started. 

| US Identifier | Name                                          | Module                                | Priority  | Team Members       | State |
| ------------- | --------------------------------------------- | ------------------------------------- | --------- | ------------------ | ----- |
| US001         | See Home                                      | Other                                 | Mandatory | **TS**, EC, TB, IS | 100%  |
| US102         | Sign-in                                       | Authentication and Individual Profile | Mandatory | **IS**, EC, TS     | 100%  |
| US101         | Sign-up                                       | Authentication and Individual Profile | Mandatory | **IS**, EC, TS     | 100%  |
| US207         | Sign-out                                      | Authentication and Individual Profile | Mandatory | **IS**, EC, TS     | 100%  |
| US506         | Sign-out (Admin)                              | Administration                        | Mandatory | **IS**, EC, TS     | 100%  |
| US005         | View auction                                  | Auctions                              | Mandatory | **TS**, EC, IS     | 100%  |
| US401         | Create an auction                             | Auctions                              | Mandatory | **IS**             | 100%  |
| US404         | Schedule auctions                             | Auctions                              | Mandatory | **IS**             | 100%  |
| US402         | Set base price for auction                    | Auctions                              | Mandatory | **IS**             | 100%  |
| US301         | Bid                                           | Auctions                              | Mandatory | **TS**             | 100%  |
| US201         | See Dashboard                                 | Authentication and Individual Profile | Mandatory | **EC**, TS         | 95%   |
| US202         | Edit profile                                  | Authentication and Individual Profile | Mandatory | **TB**             | 100%  |
| US208         | Consult bookmarked auctions                   | Auctions                              | Mandatory | **EC**             | 100%  |
| US209         | Consult bidding history                       | Auctions                              | Mandatory | **EC**             | 100%  |
| US210         | Consult auctions history                      | Auctions                              | Mandatory | **EC**, IS         | 80%   |
| US006         | View user profile                             | Users                                 | Mandatory | **TB**, TS         | 100%  |
| US205         | Rate user                                     | Users                                 | Mandatory | **EC**             | 100%  |
| US002         | Search by keywords                            | Users and Auctions                    | Mandatory | **IS**, TS         | 100%  |
| US003         | Filter search results                         | Users and Auctions                    | Mandatory | **IS**, TS         | 100%  |
| US004         | Sort search results                           | Users and Auctions                    | Important | **IS**, TS         | 60%   |
| US203         | Report user                                   | Users                                 | Mandatory | **TB**             | 20%   |
| US204         | Report auction                                | Auctions                              | Mandatory | **EC**             | 80%   |
| US012         | View auction bidding history                  | Auctions                              | Mandatory | **TS**, EC         | 100%  |
| US303         | Bookmark add                                  | Auctions                              | Important | **TS**             | 100%  |
| US304         | Bookmark remove                               | Auctions                              | Important | **TS**             | 100%  |
| US403         | Cancel auction                                | Auctions                              | Mandatory | **IS**, EC         | 70%   |
| US213         | Follow User                                   | Users                                 | Important | **TS**             | 100%  |
| US214         | Unfollow User                                 | Users                                 | Important | **TS**             | 100%  |
| US013         | Send message                                  | Users                                 | Important | **TS**, EC         | 100%  |
| US014         | Receive message                               | Users                                 | Important | **TS**, EC         | 100%  |
| US215         | Consult notifications                         | Authentication and Individual Profile | Important | **EC**, IS, TS     | 0%    |
| US302         | Notify outbid                                 | Auctions                              | Important | **EC**, TS         | 50%   |
| US305         | Notify auction opening                        | Auctions                              | Important | **EC**, TS         | 0%    |
| US406         | Edit auction                                  | Authentication and Individual Profile | Important | **EC**, IS, TS     | 90%   |
| US206         | Delete account                                | Authentication and Individual Profile | Mandatory | **TB**             | 20%   |
| US011         | View top auctions                             | Other                                 | --------- | -----------------  | ----  |
| US405         | Get notification about the auctions I created | Auctions                              | Important | **EC**, TS         | 0%    |
| US501         | Restrict user                                 | Administration                        | Mandatory | **IS**             | 100%  |
| US502         | Unrestrict user                               | Administration                        | Mandatory | **IS**             | 100%  |
| US503         | Ban user                                      | Administration                        | Mandatory | **IS**             | 100%  |
| US504         | Unban user                                    | Administration                        | Mandatory | **IS**             | 100%  |
| US507         | Check reported auctions                       | Administration                        | Important | **IS**             | 100%  |
| US508         | Check reported users                          | Administration                        | Important | **IS**             | 100%  |
| US505         | Terminate auction                             | Administration                        | Mandatory | **IS**             | 100%  |
| US216         | Filter inappropriate auctions                 | Auctions                              | Important | **TS**, IS         | 100%  |
| US007         | See About                                     | Other                                 | Important | **TS**             | 100%  |
| US008         | See Contact                                   | Other                                 | Important | **TS**             | 100%  |
| US010         | See FAQ                                       | Other                                 | Important | **TS**             | 100%  |
| US211         | Consult personal statistics                   | Authentication and Individual Profile | Optional  | **TS**, TB         | 0%    |
| US212         | Consult recently visited auctions             | Auctions                              | Optional  | **TB**             | 0%    |
| US103         | OAuth Sign-up                                 | Authentication and Individual Profile | Optional  | **EC**             | 100%  |
| US104         | OAuth Sign-in                                 | Authentication and Individual Profile | Optional  | **EC**             | 100%  |
| US009         | See statistics                                | Other                                 | Optional  | **TS**             | 0%    |


US0013 and US0014 are new User stories US406

---


## A10: Presentation
 
> This artefact (A10 - Product Presentation) must be submitted as a PDF on Moodle.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).  

> URL to the product: http://lbaw21gg.lbaw-prod.fe.up.pt  

### 2. Video presentation

> Screenshot of the video plus the link to the lbaw21gg.mp4 file  

> - Upload the lbaw21gg.mp4 file to the video uploads' [Google folder](https://drive.google.com/drive/folders/1HDNOZ4y834m7pXgJ0XjNa_ZC26e9-Xge?usp=sharing "Videos folder"). You need to use a Google U.Porto account to upload the video.   
> - The video must not exceed 2 minutes.  


---


## Revision history

Changes made to the first submission:

- None so far

***

GROUP2112, 08/05/2021

* Eduardo Correia, up201806433@fe.up.pt
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt
* Tiago Silva, up201806516@fe.up.pt
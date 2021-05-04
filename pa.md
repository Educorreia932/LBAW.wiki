# PA: Product and Presentation

> Project vision

## A9: Product

> Brief presentation of the product developed.  

### 1. Installation

> Link to the release with the final version of the source code in the group's git repository.  
> Full Docker command to test the group's Docker Hub image using the DBM database.  

### 2. Usage

> URL to the product: http://lbaw21gg.lbaw-prod.fe.up.pt  

#### 2.1. Administration Credentials

> Administration URL: URL  

| Username | Password |
| -------- | -------- |
| admin    | password |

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

#### 8.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below. 

> If there are new user stories, also include them in this table. 
> The owner of the user story should have the name in **bold**.
> This table should be updated when a user story is completed and another one started. 

| US Identifier | Name                                          | Module                                | Priority  | Team Members       | State |
| ------------- | --------------------------------------------- | ------------------------------------- | --------- | ------------------ | ----- |
| US001         | See Home                                      | Other                                 | Mandatory | **TB**, EC, TS, IS | 70%   |
| US005         | View auction                                  | Auctions                              | Mandatory | **TS**, EC, IS     | 80%   |
| US002         | Search by keywords                            | Users and Auctions                    | Mandatory | **IS**             | 20%   |
| US003         | Filter search results                         | Users and Auctions                    | Mandatory | **IS**             | 20%   |
| US004         | Sort search results                           | Users and Auctions                    | Important | **IS**             | 20%   |
| US006         | View user profile                             | Users                                 | Mandatory | **TB**             | 50%   |
| US007         | See About                                     | Other                                 | Important | **TS**             | 100%  |
| US008         | See Contact                                   | Other                                 | Important | **TS**             | 100%  |
| US009         | See statistics                                | Other                                 | Optional  | **TS**             | 0%    |
| US010         | See FAQ                                       | Other                                 | Important | **TS**             | 100%  |
| US011         | View top auctions                             | Other                                 | Important | **TB**             | 20%   |
| US012         | View auction bidding history                  | Auctions                              | Mandatory | **EC**, TS         | 100%  |
| US101         | Sign-up                                       | Authentication and Individual Profile | Mandatory | **IS**, EC, TS     | 100%  |
| US102         | Sign-in                                       | Authentication and Individual Profile | Mandatory | **IS**, EC, TS     | 90%   |
| US103         | OAuth Sign-up                                 | Authentication and Individual Profile | Optional  | **IS**, EC         | 5%    |
| US104         | OAuth Sign-in                                 | Authentication and Individual Profile | Optional  | **IS**, EC         | 5%    |
| US201         | See Dashboard                                 | Authentication and Individual Profile | Mandatory | **EC**             | 70%   |
| US202         | Edit profile                                  | Authentication and Individual Profile | Mandatory | **TB**             | 60%   |
| US203         | Report user                                   | Users                                 | Mandatory | **TB**             | 20%   |
| US204         | Report auction                                | Auctions                              | Mandatory | **EC**             | 80%   |
| US205         | Rate user                                     | Users                                 | Mandatory | **EC**             | 10%   |
| US206         | Delete account                                | Authentication and Individual Profile | Mandatory | **TB**             | 20%   |
| US207         | Sign-out                                      | Authentication and Individual Profile | Mandatory | **IS**, EC, TS     | 100%  |
| US208         | Consult bookmarked auctions                   | Auctions                              | Mandatory | **EC**             | 100%  |
| US209         | Consult bidding history                       | Auctions                              | Mandatory | **EC**             | 100%  |
| US210         | Consult auctions history                      | Auctions                              | Mandatory | **EC**, IS         | 80%   |
| US211         | Consult personal statistics                   | Authentication and Individual Profile | Important | **TS**, TB         | 0%    |
| US212         | Consult recently visited auctions             | Auctions                              | Optional  | **TB**             | 0%    |
| US213         | Follow User                                   | Users                                 | Important | **TS**             | 100%  |
| US214         | Unfollow User                                 | Users                                 | Important | **TS**             | 100%  |
| US215         | Consult notifications                         | Authentication and Individual Profile | Important | **EC**, IS         | 0%    |
| US216         | Filter inappropriate auctions                 | Auctions                              | Important | **IS**             | 10%   |
| US301         | Bid                                           | Auctions                              | Mandatory | **TS**             | 10%   |
| US302         | Notify outbid                                 | Auctions                              | Important | **EC**             | 50%   |
| US303         | Bookmark add                                  | Auctions                              | Important | **TS**             | 100%  |
| US304         | Bookmark remove                               | Auctions                              | Important | **TS**             | 100%  |
| US305         | Notify auction opening                        | Auctions                              | Important | **EC**             | 0%    |
| US401         | Create an auction                             | Auctions                              | Mandatory | **IS**             | 100%  |
| US402         | Set base price for auction                    | Auctions                              | Mandatory | **IS**             | 100%  |
| US403         | Delete auction                                | Auctions                              | Mandatory | **IS**, EC         | 70%   |
| US404         | Schedule auctions                             | Auctions                              | Important | **IS**             | 100%  |
| US405         | Get notification about the auctions I created | Auctions                              | Important | **EC**             | 10%   |
| US501         | Restrict user                                 | Administration                        | Mandatory | **TB**             | 50%   |
| US502         | Unrestrict user                               | Administration                        | Mandatory | **TB**             | 50%   |
| US503         | Ban user                                      | Administration                        | Mandatory | **TB**             | 50%   |
| US504         | Unban user                                    | Administration                        | Mandatory | **TB**             | 50%   |
| US505         | Cancel auction                                | Administration                        | Mandatory | **EC**             | 20%   |
| US506         | Sign-out                                      | Authentication and Individual Profile | Mandatory | **IS**, EC, TS     | 100%  |
| US507         | Check reported auctions                       | Administration                        | Important | **EC**             | 20%   |
| US508         | Check reported users                          | Administration                        | Important | **TB**             | 20%   |
| US013         | Send message                                  | Authentication and Individual Profile | Important | **EC**             | 20%   |
| US014         | Receive message                               | Authentication and Individual Profile | Important | **EC**             | 20%   |
| US406         | Edit auction                                  | Authentication and Individual Profile | Important | **EC**, IS         | 80%   |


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
1. Item 1
1. ..

***
GROUP21gg, DD/MM/2021

* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...
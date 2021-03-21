# EBD: Database Specification Component

> Project vision

## A4: Conceptual Data Model

> Brief presentation of the artefact goals.

The Conceptual Domain Model contains the identification and description of the entities of the domain and the relationships between them in an UML class diagram.

The diagram of *Figure 1* presents the main organisational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for *Trade-a-Bid*.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

![](A4/A4.png)

### 2. Additional Business Rules
 
> Business rules can be included in the UML diagram as UML notes or in a table in this section.


---


## A5: Relational Schema, validation and schema refinement

This artifact contains the Relational Schema obtained by mapping from the Conceptual Data Model.

### 1. Relational Schema

The Relational Schema includes the relation schema, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.

Relation schemas are specified in the compact notation:

| Relation reference | Relation Compact Notation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|--------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R01                | member(<ins>id</ins>, username **UK** **NN**, email **UK** **NN**, password **NN**, name **NN**, bio, joined **NN** **DF** *Today*, credit **NN** **DF** 0 **CK** *credit >= 0*, profile_picture → image, data_consent **NN** **DF** *false*, notifications **NN** **DF** *true*, outbid_notifications **NN** **DF** *true*, start_auction_notifications **NN** **DF** *true*, followed_user_activity **NN** **DF** *true*, bid_permission **NN** **DF** *true*, sell_permission **NN** **DF** *true*, banned **NN** **DF** *false*)                                                                             |
| R02                | auction(<ins>id</ins>, title **NN**, description **NN**, starting_bid **NN** **CK** starting_bid >= 0, increment_fixed **CK** increment_fixed == NULL \|\| increment_fixed >= 0, increment_percent **CK** (*increment_fixed != NULL XOR increment_percent != NULL*) **CK** increment_percent == NULL \|\| (increment_percent >= 0 && increment_percent <= 0.5), start_date **NN**, end_date **NN** **CK** *end_date > start_date*, status **NN** **CK** status IN auction_status, category **NN** **CK** category IN auction_category, nsfw **NN** **DF** *false*, seller_id → member) |
| R03                | follow(<ins>id</ins>, follower → member, followed → member)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| R04                | bid(<ins>id</ins>, value **NN** **CK** value >= 0, date **NN**, auction_id → auction **NN**, bidder_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| R05                | message(<ins>id</ins>, body **NN**, thread_id → message_thread **NN**, sender_id → member **NN**, timestamp **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| R06                | message_thread(<ins>id</ins>, topic)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| R07                | message_thread_participant(<ins>thread_id</ins> → message_thread **NN**, <ins>sender_id</ins> → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| R08                | auction_report(<ins>id</ins>, reason **NN** **CK** reason IN AuctionReport, description, timestamp **NN**, reporter_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| R09                | user_report(<ins>id</ins>, reason **NN** **CK** reason IN UserReport, description, timestamp **NN**, reporter_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| R10                | rating(<ins>id</ins>, value **CK** value == 1 \|\| value == -1, ratee_id → auction, rater_id → member **CK** ratee_id != rater_id)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| R11                | admin(<ins>id</ins>, username **UK** **NN**, email **UK** **NN**, password **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| R12                | bookmarked_auction(<ins>auction_id</ins> → auction, <ins>member_id</ins> → member)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| R13                | notification(<ins>id</ins>, type **NN**, time **NN** **DF** Today, read **DF** *false*, member_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| R14                | auction_notification(<ins>id</ins> → notification, auction_id → auction **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| R15                | user_notification(<ins>id</ins> → notification, member_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| R16                | message_notification(<ins>id</ins> → notification, message_id → message **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| R17                | image(<ins>id</ins>, url **UK** **NN** )                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| R18                | auction_image(<ins>auction_id</ins> → auction, <ins>image_id</ins> → image)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

**Note:** ***UK*** means *Unique Key*, ***NN*** means *Not Null*, ***DF*** means *Default* and ***CK*** means *Check*

### 2. Domains

The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name   | Domain Specification                                                                      |
|:--------------|-------------------------------------------------------------------------------------------|
| Today         | DATE DEFAULT CURRENT_DATE                                                                 |
| Category      | ENUM('Games', 'Software', 'E-Books', 'Music', 'Skins', 'Others')                          |
| Status        | ENUM('Open', 'Closed', 'Scheduled', 'Terminated', 'Cancelled')                            |
| AuctionReport | ENUM('Fraudaulent auction', 'Improper product images', 'Improper auction title', 'Other') |
| UserReport    | ENUM('Fraud', 'Improper profile image', 'Improper username', 'Other')                     |

### 3. Schema validation

To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| Table R01 (member)                        |      |
| ----------------------------------------- | ---- |
| **Keys:** { id }, { username }, { email } |      |
| **Functional Dependencies**               |      |
| FD0101                                    |      |
| **Normal Form**                           | BCNF |

| Table R01 (member)                        |                                                                                                                                                                                                                                     |
| ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Keys:** { id }, { username }, { email } |                                                                                                                                                                                                                                     |
| **Functional Dependencies**               |                                                                                                                                                                                                                                     |
| FD0101                                    | { id } → { username, email, password, name, bio, joined, credit, profile_picture, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned } |
| FD0102                                    | { username } → { id, email, password, name, bio, joined, credit, profile_picture, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned } |
| FD0103                                    | { email } → { id, username, password, name, bio, joined, credit, profile_picture, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned } |
| **Normal Form**                           | BCNF                                                                                                                                                                                                                                |

| Table R02 (auction)         |                                                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Keys:** { id }            |                                                                                                                                            |
| **Functional Dependencies** |                                                                                                                                            |
| FD0201                      | { id } → { title, description, starting_bid, increment_fixed, increment_percent, start_date, end_date, status, category, nsfw, seller_id } |
| **Normal Form**             | BCNF                                                                                                                                       |

| Table R03 (follow)          |                                 |
| --------------------------- | ------------------------------- |
| **Keys:** { id }            |                                 |
| **Functional Dependencies** |                                 |
| FD0301                      | { id } → { follower, followed } |
| **Normal Form**             | BCNF                            |

| Table R04 (bid)             |                                                 |
| --------------------------- | ----------------------------------------------- |
| **Keys:** { id }            |                                                 |
| **Functional Dependencies** |                                                 |
| FD0401                      | { id } → { value, date, auction_id, bidder_id } |
| **Normal Form**             | BCNF                                            |

| Table R05 (message)         |                                                    |
| --------------------------- | -------------------------------------------------- |
| **Keys:** { id }            |                                                    |
| **Functional Dependencies** |                                                    |
| FD0501                      | { id } → { body, thread_id, sender_id, timestamp } |
| **Normal Form**             | BCNF                                               |

| Table R06 (message_thread)  |                    |
| --------------------------- | ------------------ |
| **Keys:** { id }            |                    |
| **Functional Dependencies** |                    |
| FD0601                      | { id } → { topic } |
| **Normal Form**             | BCNF               |

| Table R07 (message_thread_participant) |      |
| -------------------------------------- | ---- |
| **Keys:** { thread_id, sender_id }     |      |
| **Normal Form**                        | BCNF |

| Table R08 (auction_report)  |                                                          |
| --------------------------- | -------------------------------------------------------- |
| **Keys:** { id }            |                                                          |
| **Functional Dependencies** |                                                          |
| FD0801                      | { id } → { reason, description, timestamp, reporter_id } |
| **Normal Form**             | BCNF                                                     |

| Table R09 (user_report)     |                                                          |
| --------------------------- | -------------------------------------------------------- |
| **Keys:** { id }            |                                                          |
| **Functional Dependencies** |                                                          |
| FD0901                      | { id } → { reason, description, timestamp, reporter_id } |
| **Normal Form**             | BCNF                                                     |

| Table R10 (rating)                       |                                        |
| ---------------------------------------- | -------------------------------------- |
| **Keys:** { id }, { ratee_id, rater_id } |                                        |
| **Functional Dependencies**              |                                        |
| FD1001                                   | { id } → { value, ratee_id, rater_id } |
| FD1002                                   | { ratee_id, rater_id } → { id, value } |
| **Normal Form**                          | BCNF                                   |

| Table R11 (admin)                         |                                        |
| ----------------------------------------- | -------------------------------------- |
| **Keys:** { id }, { username }, { email } |                                        |
| **Functional Dependencies**               |                                        |
| FD1101                                    | { id } → { username, email, password } |
| FD1102                                    | { username } → { id, email, password } |
| FD1103                                    | { email } → { id, username, password } |
| **Normal Form**                           | BCNF                                   |

| Table R12 (bookmarked_auction)      |      |
| ----------------------------------- | ---- |
| **Keys:** { auction_id, member_id } |      |
| **Normal Form**                     | BCNF |

| Table R13 (notification)    |                                          |
| --------------------------- | ---------------------------------------- |
| **Keys:** { id }            |                                          |
| **Functional Dependencies** |                                          |
| FD1301                      | { id } → { type, time, read, member_id } |
| **Normal Form**             | BCNF                                     |

| Table R14 (auction_notification) |                         |
| -------------------------------- | ----------------------- |
| **Keys:** { id }                 |                         |
| **Functional Dependencies**      |                         |
| FD1401                           | { id } → { auction_id } |
| **Normal Form**                  | BCNF                    |

| Table R15 (user_notification) |                        |
| ----------------------------- | ---------------------- |
| **Keys:** { id }              |                        |
| **Functional Dependencies**   |                        |
| FD1501                        | { id } → { member_id } |
| **Normal Form**               | BCNF                   |

| Table R16 (message_notification) |                         |
| -------------------------------- | ----------------------- |
| **Keys:** { id }                 |                         |
| **Functional Dependencies**      |                         |
| FD1601                           | { id } → { message_id } |
| **Normal Form**                  | BCNF                    |

| Table R17 (image)           |                  |
| --------------------------- | ---------------- |
| **Keys:** { id }, { url }   |                  |
| **Functional Dependencies** |                  |
| FD1701                      | { id } → { url } |
| FD1702                      | { url } → { id } |
| **Normal Form**             | BCNF             |

| Table R18 (auction_image)          |      |
| ---------------------------------- | ---- |
| **Keys:** { auction_id, image_id } |      |
| **Normal Form**                    | BCNF |

As all relations schemas are in the Boyce–Codd Normal Form (BCNF), the relational schema is also in the BCNF and therefore there is no need to be refined using normalisation.

### 4. SQL Code

> SQL code necessary to build (and rebuild) the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.  


---


## A6: Indexes, triggers, user functions, transactions and population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load), organized in subsections.  
 
#### 1.1. Tuple Estimation
 
> Estimate of tuples at each relation.  

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |

#### 1.2. Frequent Queries
 
> Most important queries (SELECT) and their frequency.  

| **Query**       | SELECT01                               |
|-----------------|----------------------------------------|
| **Description** | One sentence describing the query goal |
| **Frequency**   | magnitude per time                     |
| `SQL code`      |                                        |

#### 1.3. Frequent Updates

> Most important updates (INSERT, UPDATE, DELETE) and their frequency.  

| **Query**       | UPDATE01                               |
|-----------------|----------------------------------------|
| **Description** | One sentence describing the query goal |
| **Frequency**   | magnitude per time                     |
| `SQL code`      |                                        |

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.  

| **Index**           | IDX01                                  |
|---------------------|----------------------------------------|
| **Related queries** | SELECT01, ...                          |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`          |                                        |
 
#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX01                                |
|---------------------|--------------------------------------|
| **Related queries** | SELECT01, ...                        |
| **Relation**        | Relation where the index is applied  |
| **Attribute**       | Attribute where the index is applied |
| **Type**            | B-tree, Hash, GiST or GIN            |
| **Clustering**      | Clustering of the index              |
| **Justification**   | Justification for the proposed index |
| `SQL code`          |                                      |

### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**     | TRIGGER01                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | Trigger description, including reference to the business rules involved |
| `SQL code`      |                                                                         |

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference       | Transaction Name                    |
|---------------------|-------------------------------------|
| Justification       | Justification for the transaction.  |
| Isolation level     | Isolation level of the transaction. |
| `Complete SQL Code` |                                     |

### 5. Complete SQL Code
 
> The database script must also include the SQL to populate a database with test data with an amount of tuples suitable for testing and with plausible values for the fields of the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.  

#### 5.1. Database schema

#### 5.2. Database population


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***

GROUP2112, 17/03/2021

* Eduardo Correia, up201806433@fe.up.pt 
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt
* Tiago Silva, up201806516@fe.up.pt


# EBD: Database Specification Component

> Project vision

## A4: Conceptual Data Model

> Brief presentation of the artefact goals.

The Conceptual Domain Model contains the identification and description of the entities of the domain and the relationships between them in an UML class diagram.

The diagram of *Figure 1* presents the main organisational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for *Trade-a-Bid*.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

![Class diagram](A4/A4.png)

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

<table>
    <tr>
        <th colspan="2">Table R01 (member)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong> { id }, { username }, { email }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0101</td>
        <td>{ id } → { username, email, password, name, bio, joined, credit, profile_picture, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned }</td>
    </tr>
    <tr>
        <td>FD0201</td>
        <td>{ username } → { id, email, password, name, bio, joined, credit, profile_picture, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned }</td>
    </tr>
    <tr>
        <td>FD0301</td>
        <td>{ email } → { id, email, password, name, bio, joined, credit, profile_picture, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R02 (auction) </th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong> { id } </td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0201</td>
        <td>{ id } → { title, description, starting_bid, increment_fixed, increment_percent, start_date, end_date, status, category, nsfw, seller_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R03 (follow) </th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0301 </td>
        <td>{ id } → { follower, followed }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R04 (bid) </th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0401</td>
        <td>{ id } → { value, date, auction_id, bidder_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R05 (message)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0501</td>
        <td>{ id } → { body, thread_id, sender_id, timestamp }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R06 (message_thread)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0601</td>
        <td>{ id } → { topic } </td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R07 (message_thread_participant)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ thread_id, sender_id } </td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R08 (auction_report)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ thread_id, sender_id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0801</td>
        <td>{ id } → { reason, description, timestamp, reporter_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R09 (user_report) </th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD0901</td>
        <td>{ id } → { reason, description, timestamp, reporter_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R10 (rating) </th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }, { ratee_id, rater_id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1001</td>
        <td>{ id } → { value, ratee_id, rater_id }</td>
    </tr>
    <tr>
        <td>FD1002</td>
        <td>{ ratee_id, rater_id } → { id, value }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R11 (admin) </th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }, { username }, { email }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1101</td>
        <td>{ id } → { username, email, password }</td>
    </tr>
    <tr>
        <td>FD1102</td>
        <td>{ username } → { id, email, password }</td>
    </tr>
    <tr>
        <td>FD1103</td>
        <td>{ email } → { id, username, password }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R12 (bookmarked_auction)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ auction_id, member_id } </td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R13 (notification)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id } </td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1301</td>
        <td>{ id } → { type, time, read, member_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R14 (auction_notification)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id } </td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1401</td>
        <td>{ id } → { auction_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R15 (user_notification)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id } </td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1501</td>
        <td>{ id } → { member_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R16 (message_notification)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id } </td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1601</td>
        <td>{ id } → { message_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R17 (image)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ id }, { url }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1701</td>
        <td>{ id } → { url } </td>
    </tr>
    <tr>
        <td>FD1702</td>
        <td>{ url } → { id } </td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2">Table R18 (auction_image)</th>
    </tr>
    <tr>
        <td colspan="2"><strong>Keys: </strong>{ auction_id, image_id }</td>
    </tr>
    <tr>
        <td><strong>Normal Form</strong></td>
        <td>BCNF</td>
    </tr>
</table>

> If necessary, description of the changes necessary to convert the schema to BCNF.  
> Justification of the BCNF.  

### 4. SQL Code
The SQL code can be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/blob/development/database/schema.sql)
```sql
DROP TYPE IF EXISTS auction_category;
DROP TYPE IF EXISTS auction_status;
DROP TYPE IF EXISTS auction_report_reason;
DROP TYPE IF EXISTS user_report_reason;
DROP TYPE IF EXISTS notification_type;

DROP TABLE IF EXISTS member;
DROP TABLE IF EXISTS auction;
DROP TABLE IF EXISTS follow;
DROP TABLE IF EXISTS bid;
DROP TABLE IF EXISTS message_thread;
DROP TABLE IF EXISTS message_thread_participant;
DROP TABLE IF EXISTS message;
DROP TABLE IF EXISTS auction_report;
DROP TABLE IF EXISTS user_report;
DROP TABLE IF EXISTS rating;
DROP TABLE IF EXISTS admin;
DROP TABLE IF EXISTS bookmarked_auction;
DROP TABLE IF EXISTS notification;
DROP TABLE IF EXISTS auction_notification;
DROP TABLE IF EXISTS user_notification;
DROP TABLE IF EXISTS message_notification;
DROP TABLE IF EXISTS auction_image;

-- Types

CREATE TYPE auction_category AS ENUM ( 'Games', 'Software', 'E-Books', 'Skins', 'Music', 'Others' );

CREATE TYPE auction_status AS ENUM ( 'Active', 'Closed', 'Scheduled', 'Canceled', 'Frozen', 'Terminated' );

CREATE TYPE auction_report_reason AS ENUM ( 'Fraudalent Auction', 'Improper product pictures', 'Improper auction title', 'Other' );

CREATE TYPE user_report_reason AS ENUM ( 'Fraud', 'Improper profile image', 'Improper username', 'Other' );

CREATE TYPE notification_type AS ENUM ( 'User Followed', 'Message Received', 'Created Auction', 'Auction Outbid', 'Bookmarked Auction' );

-- Tables

CREATE TABLE member (
	id 									SERIAL PRIMARY KEY,
	username 							TEXT UNIQUE,
	email								TEXT UNIQUE,
	password							TEXT,
	name								TEXT,
	bio									TEXT,
	joined								TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
	credit								MONEY NOT NULL CONSTRAINT credit_ck CHECK (credit >= 0::MONEY),
	profile_picture						TEXT,
	data_consent						BOOLEAN DEFAULT FALSE NOT NULL,
	notifications 						BOOLEAN DEFAULT TRUE NOT NULL,
	outbid_notifications 				BOOLEAN DEFAULT TRUE NOT NULL,
	start_auction_notifications 		BOOLEAN DEFAULT TRUE NOT NULL,
	followed_user_activity 				BOOLEAN DEFAULT TRUE NOT NULL,
	bid_permission 						BOOLEAN DEFAULT TRUE NOT NULL,
	sell_permission 					BOOLEAN DEFAULT TRUE NOT NULL,
	banned 								BOOLEAN DEFAULT FALSE NOT NULL
);

CREATE TABLE auction (
	id							SERIAL PRIMARY KEY,
	title						TEXT NOT NULL,
	description			    	TEXT NOT NULL,
	starting_bid				MONEY NOT NULL CONSTRAINT starting_bid_ck CHECK (starting_bid >= 0::MONEY),
	increment_fixed				MONEY CONSTRAINT increment_fixed_ck CHECK (increment_fixed IS NULL OR increment_fixed > 0::MONEY),
	increment_percent			REAL CONSTRAINT increment_percent_ck CHECK (increment_percent IS NULL OR (increment_percent > 0 AND increment_percent <= 0.5)),
	start_date					TIMESTAMP WITH TIME ZONE NOT NULL,
	end_date					TIMESTAMP WITH TIME ZONE NOT NULL,
	status						auction_status NOT NULL,
	category					auction_category NOT NULL,
	nsfw						BOOLEAN NOT NULL DEFAULT FALSE,
	seller_id					INTEGER REFERENCES member(id) NOT NULL,	
	CONSTRAINT increment_xor_ck 	CHECK ((increment_fixed IS NULL AND increment_percent IS NOT NULL) OR (increment_fixed IS NOT NULL AND increment_percent IS NULL)),
	CONSTRAINT dates_ck 		CHECK (end_date < start_date)
);

CREATE TABLE follow (
	id                         SERIAL PRIMARY KEY,       
	follower_id                INTEGER REFERENCES member(id) NOT NULL,
	followed_id                INTEGER REFERENCES member(id) NOT NULL,
	CONSTRAINT member_ck CHECK (follower_id != followed_id)
);

CREATE TABLE bid (
    id						SERIAL PRIMARY KEY,
    value					MONEY NOT NULL CONSTRAINT value CHECK (value >= 0::MONEY),
    "date"					TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    auction_id				INTEGER REFERENCES auction(id) NOT NULL,
	bidder_id 				INTEGER REFERENCES member(id) NOT NULL
);

CREATE TABLE message_thread (
	id 				SERIAL PRIMARY KEY,
	topic			TEXT
);

CREATE TABLE message_thread_participant (
	thread_id			INTEGER REFERENCES message_thread(id) NOT NULL,
	participant_id		INTEGER REFERENCES member(id) NOT NULL,
	PRIMARY KEY (thread_id, participant_id)
);

CREATE TABLE message (
	id                     SERIAL PRIMARY KEY,
	body                   TEXT NOT NULL,
	thread_id	           INTEGER REFERENCES message_thread(id) NOT NULL,
	sender_id              INTEGER REFERENCES member(id) NOT NULL,
	"timestamp"            TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL
);

CREATE TABLE auction_report (
	id					    SERIAL PRIMARY KEY,
	reason                  auction_report_reason NOT NULL,
	description             TEXT,
	"timestamp"             TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
	reporter_id             INTEGER REFERENCES member(id) NOT NULL,
	reported_id     		INTEGER REFERENCES auction(id) NOT NULL
);

CREATE TABLE user_report (
	id					SERIAL PRIMARY KEY,
	reason				user_report_reason NOT NULL,
	description			TEXT,
	"timestamp"			TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
	reporter_id			INTEGER REFERENCES member(id) NOT NULL,
	reported_id			INTEGER REFERENCES member(id) NOT NULL,
	CONSTRAINT same_user_ck CHECK (reporter_id != reported_id)
);

CREATE TABLE rating (
	id                   SERIAL PRIMARY KEY,
	value                INTEGER NOT NULL,
	ratee_id             INTEGER REFERENCES MEMBER(id) NOT NULL,
	rater_id             INTEGER REFERENCES MEMBER(id) NOT NULL,
	CONSTRAINT value_ck CHECK (value = -1 OR value = 1),
	CONSTRAINT member_ck CHECK (ratee_id != rater_id)
);

CREATE TABLE admin (
	id			SERIAL PRIMARY KEY,
	username	TEXT UNIQUE NOT NULL,
	password	TEXT NOT NULL
);

CREATE TABLE bookmarked_auction (
	auction_id       INTEGER REFERENCES auction(id) NOT NULL,
	member_id        INTEGER REFERENCES member(id) NOT NULL,
	PRIMARY KEY (auction_id, member_id)
);

CREATE TABLE notification (
	id              SERIAL PRIMARY KEY,
	type            notification_type NOT NULL,
	time            TIMESTAMP NOT NULL,
	read            BOOLEAN NOT NULL DEFAULT FALSE,
	member_id       INTEGER REFERENCES member(id)
);

CREATE TABLE auction_notification (
	notification_id 	INTEGER REFERENCES notification(id),
	auction_id 			INTEGER REFERENCES auction(id),
	PRIMARY KEY (notification_id, auction_id)
);

CREATE TABLE user_notification (
	notification_id      INTEGER REFERENCES notification(id),
	member_id            INTEGER REFERENCES member(id),
	PRIMARY KEY (notification_id, member_id)
);

CREATE TABLE message_notification (
	notification_id      INTEGER REFERENCES notification(id),
	message_id           INTEGER REFERENCES message(id),
	PRIMARY KEY (notification_id, message_id)
);

CREATE TABLE auction_image (
	id 					SERIAL PRIMARY KEY,
	auction_id			INTEGER REFERENCES auction(id) NOT NULL,
	url					TEXT NOT NULL
);
```  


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

GROUP2112, 21/03/2021

* Eduardo Correia, up201806433@fe.up.pt 
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt
* Tiago Silva, up201806516@fe.up.pt


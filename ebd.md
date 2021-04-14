# EBD: Database Specification Component

The project Trade-a-Bid is an online auction system available over the Web for users to buy and sell digital products.

## A4: Conceptual Data Model

The Conceptual Domain Model contains the identification and description of the entities of the domain and the relationships between them in an UML class diagram.

The diagram of *Figure 1* presents the main organisational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for *Trade-a-Bid*.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

![Class diagram](A4/A4.png)

### 2. Additional Business Rules

 - All information relative to a registered member must not be null except for his bio description which is optional.
 - A member's name and email is unique.
 - A user may not have a negative credit balance.
 - All the data fields of an auction must be defined, except for the minimum increment fields where the user must decide between a fixed or percentual increment.
 - An auction's starting bid must not be negative.
 - The start date of an aution cannot be after the end date.
 - All information relative to a bid must be defined.
 - A bid must not have a negative value.
 - A message must have a body, a target thread and a sender ID.
 - A report, independently of its type, must have a valid reason, a description, a reporter and a reportee.
 - A user cannot rate himself and cannot rate another user more than once.
 - An admin must have defined password and username. The latter must be unique.
  - A notification must have one of the predefined types, creation time and a receiver.

---


## A5: Relational Schema, validation and schema refinement

This artifact contains the Relational Schema obtained by mapping from the Conceptual Data Model.

### 1. Relational Schema

The Relational Schema includes the relation schema, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.

Relation schemas are specified in the compact notation:

| Relation reference | Relation Compact Notation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R01                | member(<ins>id</ins>, username **UK** **NN**, email **UK** **NN**, password **NN**, name **NN**, bio, joined **NN** **DF** *Today*, credit **NN** **DF** 0 **CK** *credit >= 0*, rating, profile_picture, data_consent **NN** **DF** *false*, notifications **NN** **DF** *true*, outbid_notifications **NN** **DF** *true*, start_auction_notifications **NN** **DF** *true*, followed_user_activity **NN** **DF** *true*, bid_permission **NN** **DF** *true*, sell_permission **NN** **DF** *true*, banned **NN** **DF** *false*)                                                |
| R02                | auction(<ins>id</ins>, title **NN**, description **NN**, starting_bid **NN** **CK** starting_bid >= 0, increment_fixed **CK** increment_fixed == NULL \|\| increment_fixed >= 0, increment_percent **CK** (*increment_fixed != NULL XOR increment_percent != NULL*) **CK** increment_percent == NULL \|\| (increment_percent >= 0 && increment_percent <= 0.5), start_date **NN**, end_date **NN** **CK** *end_date > start_date*, status **NN** **CK** status IN auction_status, category **NN** **CK** category IN auction_category, nsfw **NN** **DF** *false*, seller → member) |
| R03                | follow(<ins>follower_id</ins> → member **NN**, <ins>followed_id</ins> → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| R04                | bid(<ins>id</ins>, value **NN** **CK** value >= 0, date **NN**, auction → auction **NN**, bidder → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| R05                | message(<ins>id</ins>, body **NN**, thread_id → message_thread **NN**, sender_id → member **NN**, timestamp **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| R06                | message_thread(<ins>id</ins>, topic)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| R07                | message_thread_participant(<ins>thread_id</ins> → message_thread **NN**, <ins>participant_id</ins> → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| R08                | auction_report(<ins>id</ins>, reason **NN** **CK** reason IN AuctionReport, description, timestamp **NN**, reporter → member **NN**, reported_id → auction **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                     |
| R09                | user_report(<ins>id</ins>, reason **NN** **CK** reason IN UserReport, description, timestamp **NN**, reporter_ids → member **NN**, reported_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                     |
| R10                | rating(<ins>ratee_id</ins> → auction, <ins>rater_id</ins> → member **CK** ratee_id != rater_id, value **CK** value = 1 OR value = -1)                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| R11                | admin(<ins>id</ins>, username **UK** **NN**, password **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| R12                | bookmarked_auction(<ins>auction_id</ins> → auction, <ins>member_id</ins> → member)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| R13                | notification(<ins>id</ins>, notification_type **NN** **CK** notification_type IN NotificationType, time **NN** **DF** Today, read **DF** *false*, member_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                        |
| R14                | auction_notification(<ins>notification_id</ins> → notification, auction_id → auction **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| R15                | user_notification(<ins>notification_id</ins> → notification, member_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| R16                | message_notification(<ins>notification_id</ins> → notification, message_id → message **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| R18                | auction_image(<ins>id</ins>, <ins>auction_id</ins> → auction **UK** **NN**, url **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

**Note:** ***UK*** means *Unique Key*, ***NN*** means *Not Null*, ***DF*** means *Default* and ***CK*** means *Check*

### 2. Domains

The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name           | Domain Specification                                                                                 |
| --------------------- | ---------------------------------------------------------------------------------------------------- |
| Today                 | DATE DEFAULT CURRENT_DATE                                                                            |
| Category              | ENUM('Games', 'Software', 'E-Books', 'Music', 'Skins', 'Others')                                     |
| Status                | ENUM('Open', 'Closed', 'Scheduled', 'Terminated', 'Cancelled')                                       |
| Auction Report Reason | ENUM('Fraudaulent auction', 'Improper product images', 'Improper auction title', 'Other')            |
| User Report Reason    | ENUM('Fraud', 'Improper profile image', 'Improper username', 'Other')                                |
| NotificationType      | ENUM('Created Auction', 'Auction Outbid', 'Bookmarked Auction', 'User Followed', 'Message Received') |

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
        <td>{ email } → { id, username, password, name, bio, joined, credit, profile_picture, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned }</td>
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
        <td colspan="2"><strong>Keys: </strong>{ follower_id, followed_id }</td>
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
        <td colspan="2"><strong>Keys: </strong>{ thread_id, participant_id } </td>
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
        <td colspan="2"><strong>Keys: </strong>{ ratee_id, rater_id }</td>
    </tr>
    <tr>
        <td colspan="2"><strong>Functional Dependencies</strong></td>
    </tr>
    <tr>
        <td>FD1001</td>
        <td>{ ratee_id, rater_id } → { value }</td>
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

As all relations schemas are in the Boyce–Codd Normal Form (BCNF), the relational schema is also in the BCNF and therefore there is no need to be refined using normalisation.

### 4. SQL Code

> SQL code necessary to build (and rebuild) the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.  

The SQL code can be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/blob/development/database/schema.sql)



---

## A6: Indexes, triggers, user functions, transactions and population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load), organized in subsections.  
 
#### 1.1. Tuple Estimation
 
> Estimate of tuples at each relation.  

| **Relation reference** | **Relation Name**    | **Order of magnitude** | **Estimated growth (per day)** |
|:---------------------- |:-------------------- |:---------------------- |:------------------------------ |
| R01                    | auction              | 100k                   | +100                           |
| R02                    | member               | 10k                    | +10                            |
| R03                    | follow               | 10k                    | +10                            |
| R04                    | bid                  | 100k                   | +1000                          |
| R05                    | message              | 1k                     | +100                           |
| R06                    | message_thread       | 1k                     | +100                           |
| R07                    | auction_report       | 10                     | +1                             |
| R08                    | user_report          | 10                     | +1                             |
| R09                    | rating               | 10k                    | +10                            |
| R10                    | admin                | 10                     | +0                             |
| R11                    | bookmarked_auction   | 100k                   | +100                           |
| R12                    | notification         | 10k                    | +100                           |
| R13                    | auction_notification | 10k                    | +100                           |
| R14                    | user_notification    | 10k                    | +100                           |
| R15                    | message_notification | 10k                    | +100                           |
| R16                    | auction_image        | 100k                   | +100                           |

#### 1.2. Most Frequent Queries
 
> Most important queries (SELECT) and their frequency.  

| **Query**       | SELECT01                |
| --------------- | ----------------------- |
| **Description** | Detailed auction access |
| **Frequency**   | 100k per day            |

```sql
SELECT auction.id, auction.title, auction.description, auction.starting_bid, auction.increment_fixed, auction.increment_percent,
        auction.start_date, auction.end_date, auction.status, auction.nsfw, auction.latest_bid, auction.average_increment, member.name, member.rating, member.profile_picture
FROM auction INNER JOIN user ON auction.seller_id = user.id;
```

| **Query**       | SELECT02               |
| --------------- | ---------------------- |
| **Description** | Recent bidded auctions |
| **Frequency**   | 100k per day           |

```sql
SELECT auction.title, auction.latest_bid, auction.end_date, bid.value
FROM    auction 
        INNER JOIN
        (bid INNER JOIN member ON bid.bidder_id = member.id)
        ON auction.id = bid.auction_id

WHERE auction.status = 'Active' AND bid."date" > now()::TIMESTAMP - INTERVAL '1 week' 
GROUP BY auction.id
ORDER BY bid."date" DESC
LIMIT 5;
```

| **Query**       | SELECT03       |
| --------------- | -------------- |
| **Description** | Search results |
| **Frequency**   |                |

| **Query**       | SELECT04                 |
| --------------- | ------------------------ |
| **Description** | User profile information |
| **Frequency**   |                          |

#### 1.3. Most Frequent Updates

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

| **Trigger**     | TRIGGER01                                                                 |
| --------------- | ------------------------------------------------------------------------- |
| **Description** | There must not exist an Admin with the same username or email as a Member |
| `SQL code`      |                                                                           |

```sql
CREATE FUNCTION admin_member_identity() RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM admin WHERE NEW.username = id_user) THEN
        RAISE EXCEPTION 'There must not exist an Admin with the same username or email as a Member.';
    END IF;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER admin_member_identity
    BEFORE INSERT OR UPDATE ON admin 
    FOR EACH ROW 
    EXECUTE PROCEDURE admin_member_identity();
```

| **Trigger**     | TRIGGER02                                                                 |
| --------------- | ------------------------------------------------------------------------- |
| **Description** | There must not exist a Member with the same username or email as an Admin |
| `SQL code`      |                                                                           |

```sql=
CREATE FUNCTION member_admin_identity() RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM admin WHERE NEW.username = id_user) THEN
        RAISE EXCEPTION 'There must not exist a Member with the same username or email as an Admin.';
    END IF;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER admin_member_identity
    BEFORE INSERT OR UPDATE ON admin 
    FOR EACH ROW 
    EXECUTE PROCEDURE admin_member_identity();
```

| **Trigger**     | TRIGGER03                                                                                 |
| --------------- | ----------------------------------------------------------------------------------------- |
| **Description** | A message's author must be a participant in the thread to which the message is being sent |
| `SQL code`      |                                                                                           |

```sql
CREATE FUNCTION message_sent() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NOT EXISTS (
        SELECT participant_id 
        FROM message_thread_participant 
        WHERE NEW.sender_id = participant_id AND NEW.thread_id = message_thread.id
    ) THEN
        RAISE EXCEPTION 'A message''s author must be a participant in the thread to which the message is being sent.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER message_sent
    BEFORE INSERT ON message
    FOR EACH ROW
    EXECUTE PROCEDURE message_sent();
```

| **Trigger**     | TRIGGER04                                             |
| --------------- | ----------------------------------------------------- |
| **Description** | A member cannot bid on an auction they created (BR01) |
| `SQL code`      |                                                       |

```sql
CREATE FUNCTION self_bidding() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM bid NATURAL JOIN auction WHERE NEW.bidder_id = auction.seller_id) THEN
        RAISE EXCEPTION 'A member cannot bid on an auction they created.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER self_bidding
    BEFORE INSERT ON bid
    FOR EACH ROW 
    EXECUTE PROCEDURE self_bidding();
```

| **Trigger**     | TRIGGER05                                                                   |
| --------------- | --------------------------------------------------------------------------- |
| **Description** | A user can only rate another user after they have had an interaction (BR11) |
| `SQL code`      |                                                                             |

```sql
CREATE FUNCTION rate_user() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NOT EXISTS ( 
        SELECT * 
        FROM bid NATURAL JOIN auction 
        WHERE 
            (auction.seller_id = NEW.ratee_id AND bid.bidder_id = NEW.rater_id)
            OR
            (auction.seller_id = NEW.rater_id AND bid.bidder_id = NEW.ratee_id)
    ) THEN
        RAISE EXCEPTION 'A user can only rate another user after they have had an interaction.';
    END IF;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER rate_user
    BEFORE INSERT ON rating
    FOR EACH ROW
    EXECUTE PROCEDURE rate_user();
```

| **Trigger**     | TRIGGER06                                                                     |
| --------------- | ----------------------------------------------------------------------------- |
| **Description** | A user can only report another user after they have had an interaction (BR12) |
| `SQL code`      |                                                                               |

```sql=
CREATE FUNCTION report_user() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NOT EXISTS ( 
        SELECT * 
        FROM bid NATURAL JOIN auction 
        WHERE 
            NEW.reason = 'Fraud'::user_report_reason 
            AND
            (auction.seller_id = NEW.reportee_id AND bid.bidder_id = NEW.reporter_id)
    ) THEN
        RAISE EXCEPTION 'A user can only report another user after they have had an interaction.';
    END IF;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER report_user
    BEFORE INSERT ON user_report
    FOR EACH ROW
    EXECUTE PROCEDURE report_user();
```

| **Trigger**     | TRIGGER07                                                               |
| --------------- | ----------------------------------------------------------------------- |
| **Description** | Whenever a user rates another, its rating must be automatically updated |
| `SQL code`      |                                                                         |

```sql
CREATE FUNCTION update_rating() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE member
    SET rating = rating + NEW.value
    WHERE member.id = NEW.ratee_id;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER update_rating
    AFTER INSERT ON rating 
    FOR EACH ROW
    EXECUTE PROCEDURE update_rating()
```

| **Trigger**     | TRIGGER08                                                                                                                           |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **Description** | When a new auction is created, a *Created Auction* notification is generated for each user that is following that auction's creator |
| `SQL code`      |                                                                                                                                     |

```sql
DROP FUNCTION IF EXISTS created_auction_notification CASCADE;
CREATE FUNCTION created_auction_notification() RETURNS TRIGGER AS
$BODY$
DECLARE 
	temprow RECORD;
BEGIN
	FOR temprow IN
        SELECT member_id 
		FROM auction NATURAL JOIN member
		WHERE seller_id = NEW.seller_id
    LOOP
        WITH notification_id AS (
			INSERT INTO notification (notification_type, member_id)
			VALUES ('Created Auction'::NotificationType, NEW.seller_id)
			RETURNING id 
		)

		INSERT INTO auction_notification (notification_id, member_id)
		VALUES (notification_id, member_id);
    END LOOP;	
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER created_auction_notification
    AFTER INSERT ON auction
    FOR EACH ROW
    EXECUTE PROCEDURE created_auction_notification()
```

| **Trigger**     | TRIGGER09                                                                                                          |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Description** | When a user is outbidded in an auction they bidded on, an *Auction Outbid* notification is generated for that user |
| `SQL code`      |                                                                                                                    |

```sql
DROP FUNCTION IF EXISTS auction_outbid_notification CASCADE;
CREATE FUNCTION auction_outbid_notification() RETURNS TRIGGER AS
$BODY$
DECLARE 
	temprow RECORD;
BEGIN
	FOR temprow IN
        SELECT bidder_id, value 
		FROM bid
		WHERE id = NEW.id
    LOOP
		IF NEW.value > temprow.value AND NEW.bidder_id <> temprow.bidder_id THEN
			WITH notification_id AS (
				INSERT INTO notification (notification_type, member_id)
				VALUES ('Auction Outbid'::NotificationType, NEW.seller_id)
				RETURNING id 
			)

			INSERT INTO auction_notification (notification_id, member_id)
			VALUES (notification_id, temprow.bidder_id);
		END IF;
    END LOOP;	
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER auction_outbid_notification
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE auction_outbid_notification()
```

TODO: Create trigger to change auction's state

| **Trigger**     | TRIGGER10                                                                                               |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| **Description** | When a user's bookmarked auction starts, a *Bookmarked Auction* notification is generated for that user |
| `SQL code`      |                                                                                                         |

```sql

```

| **Trigger**     | TRIGGER11                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------ |
| **Description** | When a user receives a new follower, an *User Followed* notification is generated for that user |
| `SQL code`      |                                                                                                  |

```sql
DROP FUNCTION IF EXISTS user_followed_notification CASCADE;
CREATE FUNCTION user_followed_notification() RETURNS TRIGGER AS
$BODY$
BEGIN
	WITH notification_id AS (
		INSERT INTO notification (notification_type, member_id)
		VALUES ('User Followed'::NotificationType, NEW.followed_id)
		RETURNING id 
	)

	INSERT INTO user_notification (notification_id, member_id)
	VALUES (notification_id, NEW.follower_id);
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER user_followed_notification 
    AFTER INSERT ON follow
    FOR EACH ROW
    EXECUTE PROCEDURE user_followed_notification()
```

| **Trigger**     | TRIGGER12                                                                                        |
| --------------- | ------------------------------------------------------------------------------------------------ |
| **Description** | When a user receives a new message, a *Message Received* notification is generated for that user |
| `SQL code`      |                                                                                                  |

```sql
DROP FUNCTION IF EXISTS message_received_notification CASCADE;
CREATE FUNCTION message_received_notification() RETURNS TRIGGER AS
$BODY$
DECLARE 
	temprow RECORD;
BEGIN
	FOR temprow IN
        SELECT participant_id, value 
		FROM message_thread_participant
		WHERE thread_id = NEW.thread_id
    LOOP
		IF NEW.sender_id <> temprow.participant_id THEN
			WITH notification_id AS (
				INSERT INTO notification (notification_type, member_id)
				VALUES ('Message Received'::NotificationType, temprow.participant_id)
				RETURNING id 
			)

			INSERT INTO message_notification (notification_id, message_id)
			VALUES (notification_id, NEW.id);
		END IF;
	END LOOP;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER message_received_notification 
    AFTER INSERT ON message
    FOR EACH ROW
    EXECUTE PROCEDURE message_received_notification()
```

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference       | Transaction Name                    |
|---------------------|-------------------------------------|
| Justification       | Justification for the transaction.  |
| Isolation level     | Isolation level of the transaction. |
| `Complete SQL Code` |                                     |

### 5. Views

TODO: Falar da materialized view para os featured auctions

### Annex A. SQL Code
 
> The database script must also include the SQL to populate a database with test data with an amount of tuples suitable for testing and with plausible values for the fields of the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.  

#### A.1. Database schema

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
	rating								INTEGER DEFAULT 0 NOT NULL,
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
	average_increment			MONEY DEFAULT 0 NOT NULL, 
	CONSTRAINT increment_xor_ck 	CHECK ((increment_fixed IS NULL AND increment_percent IS NOT NULL) OR (increment_fixed IS NOT NULL AND increment_percent IS NULL)),
	CONSTRAINT dates_ck 		CHECK (end_date < start_date)
);

CREATE TABLE follow (       
	follower_id                INTEGER REFERENCES member(id) NOT NULL,
	followed_id                INTEGER REFERENCES member(id) NOT NULL,
	CONSTRAINT member_ck CHECK (follower_id != followed_id),
	PRIMARY KEY (follower_id, followed_id)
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
	value                INTEGER NOT NULL,
	ratee_id             INTEGER REFERENCES MEMBER(id) NOT NULL,
	rater_id             INTEGER REFERENCES MEMBER(id) NOT NULL,
	CONSTRAINT value_ck CHECK (value = -1 OR value = 1),
	CONSTRAINT member_ck CHECK (ratee_id != rater_id),
	PRIMARY KEY (rater_id, ratee_id)
);

CREATE TABLE admin (
	id			SERIAL PRIMARY KEY,
	username	TEXT UNIQUE,
	email		TEXT UNIQUE,
	password	TEXT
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

#### A.2. Database population

---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***

GROUP2112, 30/03/2021

* Eduardo Correia, up201806433@fe.up.pt 
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt
* Tiago Silva, up201806516@fe.up.pt

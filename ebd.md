# EBD: Database Specification Component

The project Trade-a-Bid is an online auction system available over the Web for users to buy and sell digital products.

## A4: Conceptual Data Model

The Conceptual Domain Model contains the identification and description of the entities of the domain and the relationships between them in an UML class diagram.

The diagram of *Figure 1* presents the main organisational entities, the relationships between them, attributes and their domains, and the multiplicity of relationships for *Trade-a-Bid*.

### 1. Class diagram

UML class diagram containing the classes, associations, multiplicity and roles. 

For each class, the attributes, associations and constraints are included in the class diagram.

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

| Relation reference | Relation Compact Notation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| R01                | member(<ins>id</ins>, username **UK** **NN**, email **UK** **NN**, password **NN**, name **NN**, bio, joined **NN** **DF** *Today*, credit **NN** **DF** 0 **CK** *credit >= 0*, rating, data_consent **NN** **DF** *false*, notifications **NN** **DF** *true*, outbid_notifications **NN** **DF** *true*, start_auction_notifications **NN** **DF** *true*, followed_user_activity **NN** **DF** *true*, bid_permission **NN** **DF** *true*, sell_permission **NN** **DF** *true*, banned **NN** **DF** *false*)                                                                                    |
| R02                | auction(<ins>id</ins>, title **NN**, description **NN**, starting_bid **NN** **CK** starting_bid >= 0, increment_fixed **CK** increment_fixed == NULL \|\| increment_fixed >= 0, increment_percent **CK** (*increment_fixed != NULL XOR increment_percent != NULL*) **CK** increment_percent == NULL \|\| (increment_percent >= 0 && increment_percent <= 0.5), start_date **NN**, end_date **NN** **CK** *end_date > start_date*, status **NN** **CK** status IN auction_status, category **NN** **CK** category IN auction_category, nsfw **NN** **DF** *false*, seller → member, latest_bid -> bid) |
| R03                | follow(<ins>follower_id</ins> → member **NN**, <ins>followed_id</ins> → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| R04                | bid(<ins>id</ins>, value **NN** **CK** value >= 0, date **NN**, auction → auction **NN**, bidder → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| R05                | message(<ins>id</ins>, body **NN**, thread_id → message_thread **NN**, sender_id → member **NN**, timestamp **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| R06                | message_thread(<ins>id</ins>)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| R07                | message_thread_participant(<ins>thread_id</ins> → message_thread **NN**, <ins>participant_id</ins> → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| R08                | auction_report(<ins>id</ins>, reason **NN** **CK** reason IN AuctionReport, description, timestamp **NN**, reporter → member **NN**, reported_id → auction **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| R09                | user_report(<ins>id</ins>, reason **NN** **CK** reason IN UserReport, description, timestamp **NN**, reporter_ids → member **NN**, reported_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| R10                | rating(<ins>ratee_id</ins> → auction, <ins>rater_id</ins> → member **CK** ratee_id != rater_id, value **CK** value = 1 OR value = -1)                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| R11                | admin(<ins>id</ins>, username **UK** **NN**, password **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| R12                | bookmarked_auction(<ins>auction_id</ins> → auction, <ins>member_id</ins> → member)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| R13                | notification(<ins>id</ins>, notification_type **NN** **CK** notification_type IN NotificationType, time **NN** **DF** Today, read **DF** *false*, member_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                           |
| R14                | auction_notification(<ins>notification_id</ins> → notification, auction_id → auction **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| R15                | user_notification(<ins>notification_id</ins> → notification, member_id → member **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| R16                | message_notification(<ins>notification_id</ins> → notification, message_id → message **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| R18                | auction_image(<ins>id</ins>, <ins>auction_id</ins> → auction **UK** **NN**)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

**Note:** ***UK*** means *Unique Key*, ***NN*** means *Not Null*, ***DF*** means *Default* and ***CK*** means *Check*

### 2. Domains

The specification of additional domains can also be made in a compact form, using the notation:  

| Domain Name           | Domain Specification                                                                                 |
|-----------------------|------------------------------------------------------------------------------------------------------|
| Today                 | DATE DEFAULT CURRENT_DATE                                                                            |
| Category              | ENUM('Games', 'Software', 'E-Books', 'Music', 'Skins', 'Others')                                     |
| Status                | ENUM('Open', 'Closed', 'Scheduled', 'Terminated', 'Cancelled')                                       |
| Auction Report Reason | ENUM('Fraudaulent auction', 'Improper product images', 'Improper auction title', 'Other')            |
| User Report Reason    | ENUM('Fraud', 'Improper profile image', 'Improper username', 'Other')                                |
| NotificationType      | ENUM('Created Auction', 'Auction Outbid', 'Bookmarked Auction', 'User Followed', 'Message Received') |

### 3. Schema validation

To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. 

Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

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
        <td>{ id } → { username, email, password, name, bio, joined, credit, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned }</td>
    </tr>
    <tr>
        <td>FD0201</td>
        <td>{ username } → { id, email, password, name, bio, joined, credit, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned }</td>
    </tr>
    <tr>
        <td>FD0301</td>
        <td>{ email } → { id, username, password, name, bio, joined, credit, data_consent, notifications, outbid_notifications, start_auction_notifications, followed_user_activity, bid_permission, sell_permission, banned }</td>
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
        <td>{ id } → { title, description, starting_bid, increment_fixed, increment_percent, start_date, end_date, status, category, nsfw, seller_id, latest_bid }</td>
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
        <td>{ id } → { } </td>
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
        <th colspan="2">Table R17 (auction_image)</th>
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

---

## A6: Indexes, triggers, user functions, transactions and population

This artefact contains the physical schema of the database, the identification and characterisation of the indexes, the support of data integrity rules with triggers and the definition of the database user-defined functions. 

This artefact also contains the database's workload as well as the complete database creation script, including all SQL necessary to define all integrity constraints, indexes and triggers.

### 1. Database Workload
 
A study of the predicted database load.
 
#### 1.1. Tuple Estimation
 
Estimate of tuples at each relation.

| **Relation reference** | **Relation Name**    | **Order of magnitude** | **Estimated growth (per day)** |
|:-----------------------|:---------------------|:-----------------------|:-------------------------------|
| R01                    | auction              | 10k                    | +100                           |
| R02                    | member               | 10k                    | +100                           |
| R03                    | follow               | 100k                   | +100                           |
| R04                    | bid                  | 100k                   | +1000                          |
| R05                    | message              | 10k                    | +100                           |
| R06                    | message_thread       | 1k                     | +10                            |
| R07                    | auction_report       | 10                     | +1                             |
| R08                    | user_report          | 10                     | +1                             |
| R09                    | rating               | 10k                    | +10                            |
| R10                    | admin                | 10                     | +0                             |
| R11                    | bookmarked_auction   | 100k                   | +100                           |
| R12                    | notification         | 100k                   | +1000                          |
| R13                    | auction_notification | 10k                    | +1000                          |
| R14                    | user_notification    | 10k                    | +100                           |
| R15                    | message_notification | 10k                    | +100                           |
| R16                    | auction_image        | 10k                    | +100                           |

#### 1.2. Most Frequent Queries
 
Most important queries and their frequency.

| **Query**       | SELECT01                |
|-----------------|-------------------------|
| **Description** | Detailed auction access |
| **Frequency**   | 100k per day            |

```sql
-- Detailed auction access
SELECT auction.id, auction.title, auction.description, auction.starting_bid, auction.increment_fixed, auction.increment_percent,
        auction.start_date, auction.end_date, auction.status, auction.nsfw, auction.latest_bid, member.name, member.rating
FROM auction INNER JOIN member ON auction.seller_id = member.id WHERE auction.id = $auction_id;
```

| **Query**       | SELECT02               |
|-----------------|:-----------------------|
| **Description** | Recent bidded auctions |
| **Frequency**   | 100k per day           |

```sql
-- Recently biddded auctions
SELECT auction.title, auction.latest_bid, auction.end_date, MAX(bid.value)
FROM    auction 
        INNER JOIN
        (bid INNER JOIN member ON bid.bidder_id = member.id)
        ON auction.id = bid.auction_id

WHERE $user_id = member.id AND auction.status = 'Active' AND bid."date" > now()::TIMESTAMP - INTERVAL '1 week'
GROUP BY auction.id
ORDER BY MAX(bid.date) DESC
LIMIT 5;
```

| **Query**       | SELECT03       |
|-----------------|:---------------|
| **Description** | Search results |
| **Frequency**   | 100k per day   |

```sql
-- User search results
SELECT member.id, ts_rank(member.ts_search, plainto_tsquery('english', $search_text)) as "rank"
FROM member
	INNER JOIN follow ON follow.follower_id = $user_id AND member.id = follow.followed_id
	INNER JOIN auction ON auction.seller_id = member.id
WHERE
	member.rating >= $min_rating AND
	member.joined >= $min_join_date AND
	member.joined <= $max_join_date AND
	member.ts_search @@ plainto_tsquery('english', $search_text)
GROUP BY member.id
ORDER BY "rank" DESC;


-- Auction search results
SELECT auction.id, ts_rank(auction.ts_search, plainto_tsquery('english', $text_search)) as "rank"
    FROM auction
		INNER JOIN follow ON follow.follower_id = $user_id AND auction.seller_id = follow.followed_id
		INNER JOIN bid ON auction.latest_bid = bid.id
	WHERE
		auction.category IN ($category1, $category2, ...) AND
		auction.status IN ($status1, $status2) AND
		bid.value >= $min_bid_value::money AND
		bid.value <= $max_bid_value::money AND
		auction.ts_search @@ plainto_tsquery('english', $text_search)
	ORDER BY "rank" DESC;
```


| **Query**       | SELECT04                 |
|-----------------|:-------------------------|
| **Description** | User profile information |
| **Frequency**   | 10K per day              |

```sql
-- User profile information
SELECT id, username, email, name, bio, joined, credit, rating
    FROM member
    WHERE $username = username;
```

| **Query**       | SELECT05                   |
|-----------------|:---------------------------|
| **Description** | Auction's most recent bids |
| **Frequency**   | 100K per day               |

```sql
-- fetch bid history for a given auction
SELECT member.username as username, bid.value as value, bid.date as "date"
	FROM bid 
	INNER JOIN member 
	ON member.id = bid.bidder_id AND bid.auction_id = $auction_id
	ORDER BY value DESC LIMIT 10;
```


| **Query**       | SELECT06               |
|-----------------|:-----------------------|
| **Description** | Messages from a thread |
| **Frequency**   | 10k a day              |

```sql
-- Messages from a thread
SELECT body, message.timestamp, member.name AS sender_name
	FROM message
        INNER JOIN member ON member.id = message.sender_id
	WHERE thread_id = $thread_id
    ORDER BY message.timestamp DESC;
```

| **Query**       | SELECT07         |
|-----------------|:-----------------|
| **Description** | Auction's images |
| **Frequency**   | 100K a day       |

```sql
-- Auction's images
SELECT id
	FROM auction_image
	WHERE auction_image.auction_id = $auction_id;
```

| **Query**       | SELECT08                 |
|-----------------|:-------------------------|
| **Description** | User bookmarked auctions |
| **Frequency**   | 100K a day               |

```sql
-- User bookmarked auctions
SELECT auction_id
    FROM bookmarked_auction
    WHERE bookmarked_auction.member_id = $member_id;
```

| **Query**       | SELECT09                        |
|-----------------|:--------------------------------|
| **Description** | Users who bookmarked an auction |
| **Frequency**   | 100K a day                      |

```sql
-- Users who bookmarked an auction
SELECT member_id
	FROM bookmarked_auction
	WHERE bookmarked_auction.auction_id = $auction_id;
```


#### 1.3. Most Frequent Updates

Most important updates and their frequency.  

| **Query**       | UPDATE01              |
|-----------------|:----------------------|
| **Description** | Edit user information |
| **Frequency**   | 100 per month         |

```sql
-- Edit user information
UPDATE member
SET username = $username, email = $email, password = $password, name = $name, bio = $bio
WHERE id = $id;
```

| **Query**       | UPDATE02                 |
|-----------------|:-------------------------|
| **Description** | Edit auction information |
| **Frequency**   | 100s per month           |

```sql
-- Edit auction information
UPDATE auction
SET title = $tile, description = $description, increment_fixed = $increment_fixed, increment_percent = $increment_percent, start_date = $start_date, end_date = $end_date, category = $category, nsfw = $nsfw;
WHERE id = $id;
```

| **Query**       | INSERT01          |
|-----------------|:------------------|
| **Description** | Register new user |
| **Frequency**   | 100s per month    |

```sql
-- Register new user
INSERT INTO member (username, email, password, name, bio, joined, data_consent)
VALUES ($username, $email, $password, $name, $bio, $joined, $data_consent);
```

| **Query**       | INSERT02           |
|-----------------|:-------------------|
| **Description** | Create new auction |
| **Frequency**   | 1000s per month    |

```sql
-- Create new auction
INSERT INTO auction (title, description, starting_bid, increment_fixed, increment_percent, start_date, end_date, status, category, nsfw, seller_id)
VALUES ($title, $description, $starting_bid, $increment_fixed, $increment_percent, $start_date, $end_date, $status, $category, $nsfw, $seller_id);
```

| **Query**       | INSERT03     |
|-----------------|:-------------|
| **Description** | Place bid    |
| **Frequency**   | 1000 per day |

```sql
-- Place bid
INSERT INTO bid (value, "date", auction_id, bidder_id)
VALUES ($value, $date, $auction_id, $bidder_id);
```

| **Query**       | INSERT04      |
|-----------------|:--------------|
| **Description** | Follow user   |
| **Frequency**   | 10000 per day |

```sql
-- Follow user
INSERT INTO follow (follower_id, followed_id)
VALUES ($follower_id, $followed_id);
```

| **Query**       | INSERT05                       |
|-----------------|:-------------------------------|
| **Description** | Send a message to another user |
| **Frequency**   | 1000 per day                   |

```sql
-- Send a message to another user
INSERT INTO message (body, thread_id, sender_id, "timestamp")
VALUES ($body, $thread_id, $sender_id, $timestamp);
```

| **Query**       | INSERT06      |
|-----------------|:--------------|
| **Description** | Rate user     |
| **Frequency**   | 10000 per day |

```sql
-- Rate user
INSERT INTO rating (value, ratee_id, rater_id)
VALUES ($value, $ratee_id, $rater_id);
```

| **Query**       | DELETE01       |
|-----------------|:---------------|
| **Description** | Delete auction |
| **Frequency**   | 100 per month  |

```sql
-- Delete auction
DELETE auction where auction.id = $id;
```

| **Query**       | DELETE02             |
|-----------------|:---------------------|
| **Description** | Delete auction image |
| **Frequency**   | 10 per day           |

```sql
-- Delete auction image
DELETE auction_image where auction_image.id = $id;
```

### 2. Proposed Indices

#### 2.1. Performance Indices

Proposed indices to improve performance of the identified queries in the previous section.

| **Index**           | IDX01                                                                                                                                                                                                              |
|---------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT05                                                                                                                                                                                                           |
| **Relation**        | bid                                                                                                                                                                                                                |
| **Attribute**       | auction_id                                                                                                                                                                                                         |
| **Type**            | Hash                                                                                                                                                                                                               |
| **Cardinality**     | high                                                                                                                                                                                                               |
| **Clustering**      | yes                                                                                                                                                                                                                |
| **Justification**   | Table is very large; QUERY SELECT05 is executed every time an auction's page is oppened, so it needs to be fast; Cardinality is high because each auction has multiple bids; it's a good candidate for clustering. |

```sql
CREATE INDEX bid_auction_index on bid USING hash(auction_id);
```

| **Index**           | IDX02                                                                                                                                                                                                              |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT05                                                                                                                                                                                                           |
| **Relation**        | bid                                                                                                                                                                                                                |
| **Attribute**       | bidder_id                                                                                                                                                                                                          |
| **Type**            | Hash                                                                                                                                                                                                               |
| **Cardinality**     | high                                                                                                                                                                                                               |
| **Clustering**      | yes                                                                                                                                                                                                                |
| **Justification**   | Table is very large; QUERY SELECT05 is executed every time an auction's page is oppened, so it needs to be fast; Cardinality is high because each auction has multiple bids; it's a good candidate for clustering. |

```sql
CREATE INDEX bid_bidder_index on bid USING hash(bidder_id);
```

| **Index**           | IDX03                                                                                                                                                                                              |
|---------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT06                                                                                                                                                                                           |
| **Relation**        | message                                                                                                                                                                                            |
| **Attribute**       | thread_id                                                                                                                                                                                          |
| **Type**            | Hash                                                                                                                                                                                               |
| **Cardinality**     | medium                                                                                                                                                                                             |
| **Clustering**      | yes                                                                                                                                                                                                |
| **Justification**   | QUERY SELECT06 is executed every time a thread is accessed in order to fetch every message; Cardinality is medium because each thread has multiple messages; it's a good candidate for clustering. |

```sql
CREATE INDEX message_thread_index on message USING hash(thread_id);
```

| **Index**           | IDX04                                                                                                                                                                                                                                                |
|---------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT07                                                                                                                                                                                                                                             |
| **Relation**        | auction_image                                                                                                                                                                                                                                        |
| **Attribute**       | auction_id                                                                                                                                                                                                                                           |
| **Type**            | Hash                                                                                                                                                                                                                                                 |
| **Cardinality**     | low                                                                                                                                                                                                                                                  |
| **Clustering**      | yes                                                                                                                                                                                                                                                  |
| **Justification**   | Images table is ver large; QUERY SELECT07 is executed every time an auction is accessed in order to fetch every image paths; Cardinality is low because each auction only contains a limited number of images; it's a good candidate for clustering. |

```sql
CREATE INDEX image_auction_index on auction_image USING hash(auction_id);
```

| **Index**           | IDX05                                                                                                                                                                                                                         |
|---------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT08                                                                                                                                                                                                                      |
| **Relation**        | bookmarked_auction                                                                                                                                                                                                            |
| **Attribute**       | member_id                                                                                                                                                                                                                     |
| **Type**            | Hash                                                                                                                                                                                                                          |
| **Cardinality**     | medium                                                                                                                                                                                                                        |
| **Clustering**      | yes                                                                                                                                                                                                                           |
| **Justification**   | bookmarked_auction table is very large; QUERY SELECT08 is executed every time a user's profile is accessed; Cardinality is medium because each auction can be bookmarked by many users; it's a good candidate for clustering. |

```sql
CREATE INDEX bookmark_member_index on bookmarked_auction USING hash(member_id);
```

| **Index**           | IDX06                                                                                                                                                                                                                                                             |
|---------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT09                                                                                                                                                                                                                                                          |
| **Relation**        | bookmarked_auction                                                                                                                                                                                                                                                |
| **Attribute**       | auction_id                                                                                                                                                                                                                                                        |
| **Type**            | Hash                                                                                                                                                                                                                                                              |
| **Cardinality**     | medium                                                                                                                                                                                                                                                            |
| **Clustering**      | yes                                                                                                                                                                                                                                                               |
| **Justification**   | bookmarked_auction table is very large; QUERY SELECT09 is executed every time a notification is sent to each user who has bookmarked an auction; Cardinality is medium because each auction can be bookmarked by many users; it's a good candidate for clustering |

```sql
CREATE INDEX bookmark_auction_index on bookmarked_auction USING hash(auction_id);
```
 
#### 2.2. Full-text Search Indices 

The developed system will provide full-text search features supported by PostgreSQL. 

Thus, the fields where full-text search will be available and the associated setup (all necessary configurations, indexes definitions and other relevant details) are here specified.

| **Index**           | IDX07                                                                                                                                                                                   |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT03                                                                                                                                                                                |
| **Relation**        | auction, member                                                                                                                                                                         |
| **Attribute**       | title, description, username, name                                                                                                                                                      |
| **Type**            | GIN                                                                                                                                                                                     |
| **Clustering**      | no                                                                                                                                                                                      |
| **Justification**   | To improve the performance and results of full text searches while searching for auctions (alonside their sellers); GIN because it will be accessed very frequently and rarely updated. |

```sql
CREATE INDEX auction_tsvector_index ON auction USING GIN(ts_search);
```


| **Index**           | IDX08                                                                                                                                                        |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | SELECT03                                                                                                                                                     |
| **Relation**        | member                                                                                                                                                       |
| **Attribute**       | username, name, bio                                                                                                                                          |
| **Type**            | GIN                                                                                                                                                          |
| **Clustering**      | no                                                                                                                                                           |
| **Justification**   | To improve the performance and results of full text searches while searching for members;GIN because it will be accessed very frequently and rarely updated. |

```sql
CREATE INDEX member_tsvector_index ON member USING GIN(ts_search);
``` 

| **Index**           | IDX09                                                                                                                                                                                                                                                                                        |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Related queries** | Message searches (not included above)                                                                                                                                                                                                                                                        |
| **Relation**        | message                                                                                                                                                                                                                                                                                      |
| **Attribute**       | body                                                                                                                                                                                                                                                                                         |
| **Type**            | GiST                                                                                                                                                                                                                                                                                         |
| **Clustering**      | no                                                                                                                                                                                                                                                                                           |
| **Justification**   | To improve the performance of full text searches while searching for messages; GiST is slower to search but it's faster to create, thus as the insertion rate of messages is high, it's preferrable to have faster creation rather than faster search, as the later is also at a lower rate. |

```sql
CREATE INDEX message_tsvector_index ON message USING GIST(ts_search);
```


### 3. Triggers
 
User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server.

| **Trigger**     | TRIGGER01                                                                 |
|-----------------|---------------------------------------------------------------------------|
| **Description** | There must not exist an Admin with the same username or email as a Member |

```sql
DROP FUNCTION IF EXISTS admin_member_identity CASCADE;
CREATE FUNCTION admin_member_identity() RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF EXISTS (SELECT username FROM member WHERE NEW.username = member.username) THEN
        RAISE EXCEPTION 'There must not exist an Admin with the same username as a Member.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS admin_member_identity on admin CASCADE;
CREATE TRIGGER admin_member_identity
    BEFORE INSERT OR UPDATE ON admin 
    FOR EACH ROW 
    EXECUTE PROCEDURE admin_member_identity();

```

| **Trigger**     | TRIGGER02                                                                 |
|-----------------|---------------------------------------------------------------------------|
| **Description** | There must not exist a Member with the same username or email as an Admin |

```sql
DROP FUNCTION IF EXISTS member_admin_identity CASCADE;
CREATE FUNCTION member_admin_identity() RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF EXISTS (SELECT username FROM admin WHERE NEW.username = admin.username) THEN
        RAISE EXCEPTION 'There must not exist a Member with the same username as an Admin.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_admin_identity on member CASCADE;
CREATE TRIGGER member_admin_identity
    BEFORE INSERT OR UPDATE ON member 
    FOR EACH ROW 
    EXECUTE PROCEDURE member_admin_identity();

```

| **Trigger**     | TRIGGER03                                                                                 |
|-----------------|-------------------------------------------------------------------------------------------|
| **Description** | A message's author must be a participant in the thread to which the message is being sent |

```sql
DROP FUNCTION IF EXISTS message_sent CASCADE;
CREATE FUNCTION message_sent() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NOT EXISTS (
        SELECT participant_id 
        FROM message_thread_participant 
        WHERE NEW.sender_id = message_thread_participant.participant_id AND NEW.thread_id = message_thread_participant.thread_id
    ) THEN
        RAISE EXCEPTION 'A message''s author must be a participant in the thread to which the message is being sent.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS message_sent on message CASCADE;
CREATE TRIGGER message_sent
    BEFORE INSERT ON message
    FOR EACH ROW
    EXECUTE PROCEDURE message_sent();

```

| **Trigger**     | TRIGGER04                                             |
|-----------------|-------------------------------------------------------|
| **Description** | A member cannot bid on an auction they created (BR01) |

```sql
DROP FUNCTION IF EXISTS self_bidding CASCADE;
CREATE FUNCTION self_bidding() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT seller_id FROM auction WHERE NEW.bidder_id = auction.seller_id AND NEW.auction_id = auction.id ) THEN
        RAISE EXCEPTION 'A member cannot bid in their own auction.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS self_bidding on bid CASCADE;
CREATE TRIGGER self_bidding
    BEFORE INSERT ON bid
    FOR EACH ROW 
    EXECUTE PROCEDURE self_bidding();

```

| **Trigger**     | TRIGGER05                                        |
|-----------------|--------------------------------------------------|
| **Description** | Set the most recent bid reference on the auction |

```sql
DROP FUNCTION IF EXISTS most_recent_bid CASCADE;
CREATE FUNCTION most_recent_bid() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE auction
        SET latest_bid = NEW.id
        WHERE auction.id = NEW.auction_id;

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS most_recent_bid on bid CASCADE;
CREATE TRIGGER most_recent_bid
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE most_recent_bid();

```

| **Trigger**     | TRIGGER06                                                               |
|-----------------|-------------------------------------------------------------------------|
| **Description** | Whenever a user rates another, its rating must be automatically updated |

```sql
DROP FUNCTION IF EXISTS update_rating_insert CASCADE;
CREATE FUNCTION update_rating_insert() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE member
        SET rating = rating + NEW.value
        WHERE member.id = NEW.ratee_id;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_rating_insert on rating CASCADE;
CREATE TRIGGER update_rating_insert
    AFTER INSERT ON rating
    FOR EACH ROW
    EXECUTE PROCEDURE update_rating_insert();

DROP FUNCTION IF EXISTS update_rating_update CASCADE;
CREATE FUNCTION update_rating_update() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE member
        SET rating = rating - OLD.value + NEW.value
        WHERE member.id = NEW.ratee_id;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_rating_update on rating CASCADE;
CREATE TRIGGER update_rating_update
    AFTER UPDATE ON rating
    FOR EACH ROW
    EXECUTE PROCEDURE update_rating_update();


DROP FUNCTION IF EXISTS update_rating_delete CASCADE;
CREATE FUNCTION update_rating_delete() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE member
        SET rating = rating - OLD.value
        WHERE member.id = OLD.ratee_id;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_rating_delete on rating CASCADE;
CREATE TRIGGER update_rating_delete
    AFTER DELETE ON rating
    FOR EACH ROW
    EXECUTE PROCEDURE update_rating_delete();

```

| **Trigger**     | TRIGGER07                                                                                                                           |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Description** | When a new auction is created, a *Created Auction* notification is generated for each user that is following that auction's creator |

```sql
DROP FUNCTION IF EXISTS created_auction_notification CASCADE;
CREATE FUNCTION created_auction_notification() RETURNS TRIGGER AS
$BODY$
DECLARE temprow RECORD;
DECLARE notif_id INTEGER;
BEGIN
	FOR temprow IN
        (SELECT follower_id 
		    FROM follow
                INNER JOIN auction ON follow.followed_id = auction.seller_id
		    WHERE follow.followed_id = NEW.seller_id)
    LOOP
		INSERT INTO notification (type, member_id)
			VALUES ('Created Auction', temprow.follower_id)
			RETURNING id INTO notif_id;

		INSERT INTO auction_notification (notification_id, auction_id)
		VALUES (notif_id, NEW.id);
    END LOOP;

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS created_auction_notification on auction CASCADE;
CREATE TRIGGER created_auction_notification
    AFTER INSERT ON auction
    FOR EACH ROW
    EXECUTE PROCEDURE created_auction_notification();

```

| **Trigger**     | TRIGGER08                                                                                                                           |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **Description** | When a new auction is created, a *Created Auction* notification is generated for each user that is following that auction's creator |
| `SQL code`      |                                                                                                                                     |

```sql
DROP FUNCTION IF EXISTS created_auction_notification CASCADE;
CREATE FUNCTION created_auction_notification() RETURNS TRIGGER AS
$BODY$
DECLARE temprow RECORD;
DECLARE notif_id INTEGER;
BEGIN
	FOR temprow IN
        (SELECT follower_id 
		    FROM follow
                INNER JOIN auction ON follow.followed_id = auction.seller_id
		    WHERE follow.followed_id = NEW.seller_id)
    LOOP
		INSERT INTO notification (type, member_id)
			VALUES ('Created Auction', temprow.follower_id)
			RETURNING id INTO notif_id;

		INSERT INTO auction_notification (notification_id, auction_id)
		VALUES (notif_id, NEW.id);
    END LOOP;

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS created_auction_notification on auction CASCADE;
CREATE TRIGGER created_auction_notification
    AFTER INSERT ON auction
    FOR EACH ROW
    EXECUTE PROCEDURE created_auction_notification();
```

| **Trigger**     | TRIGGER10                                                                                                          |
|-----------------|--------------------------------------------------------------------------------------------------------------------|
| **Description** | When a user is outbidded in an auction they bidded on, an *Auction Outbid* notification is generated for that user |

```sql
DROP FUNCTION IF EXISTS auction_outbid_notification CASCADE;
CREATE FUNCTION auction_outbid_notification() RETURNS TRIGGER AS
$BODY$
DECLARE notif_id INTEGER;
DECLARE member_id INTEGER;
BEGIN
    SELECT bidder_id INTO member_id
        FROM bid
        WHERE bid.auction_id = NEW.auction_id
            AND bid.bidder_id != NEW.bidder_id
            AND "date" = (
                SELECT MAX("date")
                    FROM bid
                        WHERE bid.auction_id = NEW.auction_id
                        AND bid.bidder_id != NEW.bidder_id
                );
    IF member_id IS NOT NULL THEN
		INSERT INTO notification(type, member_id)
			VALUES ('Auction Outbid', member_id)
            RETURNING id INTO notif_id;
        INSERT INTO auction_notification(notification_id, auction_id)
            VALUES (notif_id, NEW.auction_id);
    END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS auction_outbid_notification on bid CASCADE;
CREATE TRIGGER auction_outbid_notification
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE auction_outbid_notification();
```

| **Trigger**     | TRIGGER11                                                                                               |
|-----------------|---------------------------------------------------------------------------------------------------------|
| **Description** | When a user's bookmarked auction starts, a *Bookmarked Auction* notification is generated for that user |

```sql
DROP FUNCTION IF EXISTS bookmarked_auction_notification CASCADE;
CREATE FUNCTION bookmarked_auction_notification() RETURNS TRIGGER AS
$BODY$
DECLARE 
	temprow RECORD;
BEGIN
	FOR temprow IN
        SELECT member_id
		FROM bookmarked_auction
		WHERE auction_id = NEW.id
    LOOP
		IF NEW.status = "Open" AND OLD.status = "Scheduled" THEN
			WITH notification_id AS (
				INSERT INTO notification (type, member_id)
				VALUES ('Bookmarked Auction', temprow.member_id)
				RETURNING id 
			)

			INSERT INTO auction_notification (notification_id, auction_id)
				VALUES (notification_id, NEW.id);
		END IF;
	END LOOP;

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS bookmarked_auction_notification on auction CASCADE;
CREATE TRIGGER bookmarked_auction_notification
	AFTER UPDATE ON auction
	FOR EACH ROW
	EXECUTE PROCEDURE bookmarked_auction_notification();
```

| **Trigger**     | TRIGGER12                                                                                       |
|-----------------|-------------------------------------------------------------------------------------------------|
| **Description** | When a user receives a new follower, an *User Followed* notification is generated for that user |

```sql
DROP FUNCTION IF EXISTS user_followed_notification CASCADE;
CREATE FUNCTION user_followed_notification() RETURNS TRIGGER AS
$BODY$
DECLARE notif_id INTEGER;
BEGIN
	INSERT INTO notification (type, member_id)
		VALUES ('User Followed', NEW.followed_id)
		RETURNING id INTO notif_id;

	INSERT INTO user_notification (notification_id, member_id)
		VALUES (notif_id, NEW.follower_id);

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS user_followed_notification on follow CASCADE;
CREATE TRIGGER user_followed_notification 
    AFTER INSERT ON follow
    FOR EACH ROW
	EXECUTE PROCEDURE user_followed_notification();
```

| **Trigger**     | TRIGGER13                                                                                        |
|-----------------|--------------------------------------------------------------------------------------------------|
| **Description** | When a user receives a new message, a *Message Received* notification is generated for that user |

```sql
DROP FUNCTION IF EXISTS message_received_notification CASCADE;
CREATE FUNCTION message_received_notification() RETURNS TRIGGER AS
$BODY$
DECLARE temprow RECORD;
DECLARE notif_id INTEGER;
BEGIN
	FOR temprow IN
        SELECT participant_id 
		FROM message_thread_participant
		WHERE thread_id = NEW.thread_id
    LOOP
		IF NEW.sender_id <> temprow.participant_id THEN
			INSERT INTO notification (type, member_id)
				VALUES ('Message Received', temprow.participant_id)
				RETURNING id INTO notif_id; 

			INSERT INTO message_notification (notification_id, message_id)
			VALUES (notif_id, NEW.id);
		END IF;
	END LOOP;

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS message_received_notification on message CASCADE;
CREATE TRIGGER message_received_notification 
    AFTER INSERT ON message
    FOR EACH ROW
    EXECUTE PROCEDURE message_received_notification();
```

| **Trigger**     | TRIGGER14                       |
|-----------------|---------------------------------|
| **Description** | Pre-calculate Auction TS vector |

```sql
DROP FUNCTION IF EXISTS auction_tsvector CASCADE;
CREATE FUNCTION auction_tsvector() RETURNS TRIGGER AS 
$BODY$
DECLARE member_username TEXT;
DECLARE member_name TEXT;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.title = NEW.title AND OLD.description = NEW.description THEN
            RETURN NEW;
        END IF;
    END IF;

    SELECT member.username, member.name
        INTO member_username, member_name
        FROM member
        WHERE member.id = NEW.seller_id;

    NEW.ts_search =
        setweight(to_tsvector('english', coalesce(NEW.title,'')), 'A')    ||
        setweight(to_tsvector('english', coalesce(NEW.description,'')), 'B')  ||
        setweight(to_tsvector('english', coalesce(member_username,'')), 'C') ||
        setweight(to_tsvector('english', coalesce(member_name,'')), 'D');

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS auction_tsvector on auction CASCADE;
CREATE TRIGGER auction_tsvector
    BEFORE INSERT OR UPDATE ON auction 
    FOR EACH ROW 
    EXECUTE PROCEDURE auction_tsvector();
```

| **Trigger**     | TRIGGER15                      |
|-----------------|--------------------------------|
| **Description** | Pre-calculate Member TS vector |

```sql
DROP FUNCTION IF EXISTS member_tsvector CASCADE;
CREATE FUNCTION member_tsvector() RETURNS TRIGGER AS 
$BODY$
DECLARE member_username TEXT;
DECLARE member_name TEXT;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.username <> NEW.username OR OLD.name <> NEW.name OR OLD.bio <> NEW.bio THEN
            NEW.ts_search =
                setweight(to_tsvector('english', coalesce(NEW.username,'')), 'A') ||
                setweight(to_tsvector('english', coalesce(NEW.name,'')), 'B') ||
                setweight(to_tsvector('english', coalesce(NEW.bio,'')), 'C');
        END IF;
        IF OLD.username <> NEW.username OR OLD.name <> NEW.name THEN
            UPDATE auction
                SET auction.ts_search =
                    setweight(to_tsvector('english', coalesce(auction.title,'')), 'A')    ||
                    setweight(to_tsvector('english', coalesce(auction.description,'')), 'B')  ||
                    setweight(to_tsvector('english', coalesce(NEW.username,'')), 'C') ||
                    setweight(to_tsvector('english', coalesce(NEW.name,'')), 'D')
                WHERE auction.seller_id = NEW.id;
        END IF;
    END IF;

    IF TG_OP = 'INSERT' THEN
        NEW.ts_search =
            setweight(to_tsvector('english', coalesce(NEW.username,'')), 'A') ||
            setweight(to_tsvector('english', coalesce(NEW.name,'')), 'B') ||
            setweight(to_tsvector('english', coalesce(NEW.bio,'')), 'C');
    END IF;

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_tsvector on member CASCADE;
CREATE TRIGGER member_tsvector
    BEFORE INSERT OR UPDATE ON member 
    FOR EACH ROW 
    EXECUTE PROCEDURE member_tsvector();
```

| **Trigger**     | TRIGGER16                       |
|-----------------|---------------------------------|
| **Description** | Pre-calculate Message TS vector |

```sql
DROP FUNCTION IF EXISTS message_tsvector CASCADE;
CREATE FUNCTION message_tsvector() RETURNS TRIGGER AS 
$BODY$
DECLARE member_username TEXT;
DECLARE member_name TEXT;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.body = NEW.body THEN
            RETURN NEW;
        END IF;
    END IF;

    NEW.ts_search = setweight(to_tsvector('english', coalesce(NEW.body,'')), 'A');

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS message_tsvector on message CASCADE;
CREATE TRIGGER message_tsvector
    BEFORE INSERT OR UPDATE ON message 
    FOR EACH ROW 
    EXECUTE PROCEDURE message_tsvector();
```

| **Trigger**     | TRIGGER17                                                                  |
|-----------------|----------------------------------------------------------------------------|
| **Description** | A banned member or a member without sell_permission cannot post an auction |

```sql
DROP FUNCTION IF EXISTS member_auction_permission_check CASCADE;
CREATE FUNCTION member_auction_permission_check() RETURNS TRIGGER AS
$BODY$
DECLARE banned BOOLEAN;
DECLARE sell_permission BOOLEAN;
BEGIN
    SELECT member.banned, member.sell_permission
        INTO banned, sell_permission
        FROM member
        WHERE member.id = NEW.seller_id;

    IF banned THEN
        RAISE EXCEPTION 'Member is banned.';
    END IF;

    IF NOT sell_permission THEN
        RAISE EXCEPTION 'Member does not have permission to sell.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_auction_permission_check on auction CASCADE;
CREATE TRIGGER member_auction_permission_check
    BEFORE INSERT ON auction
    FOR EACH ROW 
    EXECUTE PROCEDURE member_auction_permission_check();
```

| **Trigger**     | TRIGGER18                                                            |
|-----------------|----------------------------------------------------------------------|
| **Description** | A banned member or a member without bid_permission cannot post a bid |

```sql
DROP FUNCTION IF EXISTS member_bid_permission_check CASCADE;
CREATE FUNCTION member_bid_permission_check() RETURNS TRIGGER AS
$BODY$
DECLARE banned BOOLEAN;
DECLARE bid_permission BOOLEAN;
BEGIN
    SELECT member.banned, member.bid_permission
        INTO banned, bid_permission
        FROM member
        WHERE member.id = NEW.bidder_id;

    IF banned THEN
        RAISE EXCEPTION 'Member is banned.';
    END IF;

    IF NOT bid_permission THEN
        RAISE EXCEPTION 'Member does not have permission to bid.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_bid_permission_check on auction CASCADE;
CREATE TRIGGER member_bid_permission_check
    BEFORE INSERT ON bid
    FOR EACH ROW 
    EXECUTE PROCEDURE member_bid_permission_check();
```

### 4. Transactions
 
Transactions needed to assure the integrity of the data.

| T01             | Place Auction Bid                                                                                                                                                                                                                                                |
|-----------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Justification   | If an error occurs during the insertion of a new bid, a ROLLBACK is called in order to prevent the removal of funds from the bidder. The isolation level is REPEATABLE READ, because a concurrent insertion in the bid's table could lead to data inconsistency. |
| Isolation level | REPEATABLE READ                                                                                                                                                                                                                                                  |

```sql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- update member credit
UPDATE member SET credit = credit - $value WHERE id = $bidder_id;

-- insert bid 
INSERT INTO bid(value, "date", auction_id, bidder_id);
VALUES ($value, $date, $auction_id, $bidder_id);

COMMIT;
```

| T02             | Get an auction's bid history and highest bid                                                                                                                                                                                                |
|:----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Justification   | During this transaction new bids can be introduced in the bid's table, leading to the retrieval of different values on both selects  resulting in a Phantom read. The isolation level is SERIALIZED READ ONLY because it only uses SELECTs. |
| Isolation level | SERIALIZED READ ONLY                                                                                                                                                                                                                        |

```sql
BEGIN TRANSACTION;
SET TRANSACTION SERIALIZED READ ONLY;

-- fetch bid history for a given auction
SELECT member.username as username, bid.value as value, bid.date as "date"
	FROM bid 
	INNER JOIN member 
	ON member.id = bid.bidder_id AND bid.auction_id = $auction_id
	ORDER BY value DESC LIMIT 10;

-- get highest bid for a given auction
SELECT bid.value as value
	FROM bid
	WHERE auction.id = bid.auction_id
	ORDER BY value DESC LIMIT 1;

COMMIT;
```

### Annex A. SQL Code
 
#### A.1. Database schema

The SQL code for the database schema, triggers, indexes and functions can be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/blob/development/database/init.sql).

```sql
DROP TYPE IF EXISTS auction_category CASCADE;
DROP TYPE IF EXISTS auction_status CASCADE;
DROP TYPE IF EXISTS auction_report_reason CASCADE;
DROP TYPE IF EXISTS user_report_reason CASCADE;
DROP TYPE IF EXISTS notification_type CASCADE;

DROP TABLE IF EXISTS member CASCADE;
DROP TABLE IF EXISTS auction CASCADE;
DROP TABLE IF EXISTS follow CASCADE;
DROP TABLE IF EXISTS bid CASCADE;
DROP TABLE IF EXISTS message_thread CASCADE;
DROP TABLE IF EXISTS message_thread_participant CASCADE;
DROP TABLE IF EXISTS message CASCADE;
DROP TABLE IF EXISTS auction_report CASCADE;
DROP TABLE IF EXISTS user_report CASCADE;
DROP TABLE IF EXISTS rating CASCADE;
DROP TABLE IF EXISTS admin CASCADE;
DROP TABLE IF EXISTS bookmarked_auction CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS auction_notification CASCADE;
DROP TABLE IF EXISTS user_notification CASCADE;
DROP TABLE IF EXISTS message_notification CASCADE;
DROP TABLE IF EXISTS auction_image CASCADE;

-- Types

CREATE TYPE auction_category AS ENUM ( 'Games', 'Software', 'E-Books', 'Skins', 'Music', 'Series & Movies', 'Comics & Manga', 'Others' );

CREATE TYPE auction_status AS ENUM ( 'Active', 'Closed', 'Scheduled', 'Canceled', 'Frozen', 'Terminated' );

CREATE TYPE auction_report_reason AS ENUM ( 'Fraudalent Auction', 'Improper product pictures', 'Improper auction title', 'Other' );

CREATE TYPE user_report_reason AS ENUM ( 'Fraud', 'Improper profile image', 'Improper username', 'Other' );

CREATE TYPE notification_type AS ENUM ( 'User Followed', 'Message Received', 'Created Auction', 'Auction Outbid', 'Bookmarked Auction' );

-- Tables

CREATE TABLE member (
    id                                  SERIAL PRIMARY KEY,
    username                            TEXT UNIQUE,
    email                               TEXT UNIQUE,
    password                            TEXT,
    name                                TEXT,
    bio                                 TEXT,
    joined                              TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    credit                              MONEY NOT NULL CONSTRAINT credit_ck CHECK (credit >= 0::MONEY),
    rating                              INTEGER DEFAULT 0 NOT NULL,
    data_consent                        BOOLEAN DEFAULT FALSE NOT NULL,
    notifications                       BOOLEAN DEFAULT TRUE NOT NULL,
    outbid_notifications                BOOLEAN DEFAULT TRUE NOT NULL,
    start_auction_notifications         BOOLEAN DEFAULT TRUE NOT NULL,
    followed_user_activity              BOOLEAN DEFAULT TRUE NOT NULL,
    bid_permission                      BOOLEAN DEFAULT TRUE NOT NULL,
    sell_permission                     BOOLEAN DEFAULT TRUE NOT NULL,
    banned                              BOOLEAN DEFAULT FALSE NOT NULL,
    ts_search                           TSVECTOR DEFAULT NULL
);

CREATE TABLE auction (
    id                              SERIAL PRIMARY KEY,
    title                           TEXT NOT NULL,
    description                     TEXT NOT NULL,
    starting_bid                    MONEY NOT NULL CONSTRAINT starting_bid_ck CHECK (starting_bid >= 0::MONEY),
    increment_fixed                 MONEY CONSTRAINT increment_fixed_ck CHECK (increment_fixed IS NULL OR increment_fixed > 0::MONEY),
    increment_percent               REAL CONSTRAINT increment_percent_ck CHECK (increment_percent IS NULL OR (increment_percent > 0 AND increment_percent <= 0.5)),
    start_date                      TIMESTAMP WITH TIME ZONE NOT NULL,
    end_date                        TIMESTAMP WITH TIME ZONE NOT NULL,
    status                          auction_status NOT NULL,
    category                        auction_category NOT NULL,
    nsfw                            BOOLEAN NOT NULL DEFAULT FALSE,
    seller_id                       INTEGER REFERENCES member(id) NOT NULL,
    latest_bid                      INTEGER DEFAULT NULL,
    ts_search                       TSVECTOR DEFAULT NULL,
    CONSTRAINT increment_xor_ck     CHECK ((increment_fixed IS NULL AND increment_percent IS NOT NULL) OR (increment_fixed IS NOT NULL AND increment_percent IS NULL)),
    CONSTRAINT dates_ck             CHECK (end_date > start_date)
);

CREATE TABLE bid (
    id                      SERIAL PRIMARY KEY,
    value                   MONEY NOT NULL CONSTRAINT value CHECK (value >= 0::MONEY),
    "date"                  TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    auction_id              INTEGER REFERENCES auction(id) NOT NULL,
    bidder_id               INTEGER REFERENCES member(id) NOT NULL
);

ALTER TABLE auction ADD CONSTRAINT bid_foreign_key FOREIGN KEY(latest_bid) REFERENCES bid(id);

CREATE TABLE follow (       
    follower_id                INTEGER REFERENCES member(id) NOT NULL,
    followed_id                INTEGER REFERENCES member(id) NOT NULL,
    CONSTRAINT member_ck CHECK (follower_id != followed_id),
    PRIMARY KEY (follower_id, followed_id)
);

CREATE TABLE message_thread (
    id                      SERIAL PRIMARY KEY
);

CREATE TABLE message_thread_participant (
    thread_id           INTEGER REFERENCES message_thread(id) NOT NULL,
    participant_id      INTEGER REFERENCES member(id) NOT NULL,
    PRIMARY KEY (thread_id, participant_id)
);

CREATE TABLE message (
    id                     SERIAL PRIMARY KEY,
    body                   TEXT NOT NULL,
    thread_id              INTEGER REFERENCES message_thread(id) NOT NULL,
    sender_id              INTEGER REFERENCES member(id) NOT NULL,
    "timestamp"            TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    ts_search              TSVECTOR DEFAULT NULL
);

CREATE TABLE auction_report (
    id                      SERIAL PRIMARY KEY,
    reason                  auction_report_reason NOT NULL,
    description             TEXT,
    "timestamp"             TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    reporter_id             INTEGER REFERENCES member(id) NOT NULL,
    reported_id             INTEGER REFERENCES auction(id) NOT NULL
);

CREATE TABLE user_report (
    id                     SERIAL PRIMARY KEY,
    reason                 user_report_reason NOT NULL,
    description            TEXT,
    "timestamp"            TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    reporter_id            INTEGER REFERENCES member(id) NOT NULL,
    reported_id            INTEGER REFERENCES member(id) NOT NULL,
    CONSTRAINT same_user_ck CHECK (reporter_id != reported_id)
);

CREATE TABLE rating (
    value                INTEGER NOT NULL,
    ratee_id             INTEGER REFERENCES MEMBER(id) NOT NULL,
    rater_id             INTEGER REFERENCES MEMBER(id) NOT NULL,
    CONSTRAINT value_ck  CHECK (value = -1 OR value = 1),
    CONSTRAINT member_ck CHECK (ratee_id != rater_id),
    PRIMARY KEY (rater_id, ratee_id)
);

CREATE TABLE admin (
	id          SERIAL PRIMARY KEY,
	username    TEXT UNIQUE,
	password    TEXT
);

CREATE TABLE bookmarked_auction (
    auction_id       INTEGER REFERENCES auction(id) NOT NULL,
    member_id        INTEGER REFERENCES member(id) NOT NULL,
    PRIMARY KEY (auction_id, member_id)
);

CREATE TABLE notification (
    id              SERIAL PRIMARY KEY,
    type            notification_type NOT NULL,
    time            TIMESTAMP WITH TIME ZONE DEFAULT now() NOT NULL,
    read            BOOLEAN NOT NULL DEFAULT FALSE,
    member_id       INTEGER REFERENCES member(id)
);

CREATE TABLE auction_notification (
    notification_id     INTEGER REFERENCES notification(id),
    auction_id          INTEGER REFERENCES auction(id),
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
    id                    SERIAL PRIMARY KEY,
    auction_id            INTEGER REFERENCES auction(id) NOT NULL
);

-- Regular indexes
CREATE INDEX bid_auction_index on bid USING hash(auction_id);
CREATE INDEX bid_bidder_index on bid USING hash(bidder_id);
CREATE INDEX message_thread_index on message USING hash(thread_id);
CREATE INDEX image_auction_index on auction_image USING hash(auction_id);
CREATE INDEX bookmark_member_index on bookmarked_auction USING hash(member_id);
CREATE INDEX bookmark_auction_index on bookmarked_auction USING hash(auction_id);

-- FTS indexes
CREATE INDEX auction_tsvector_index ON auction USING GIN(ts_search);
CREATE INDEX member_tsvector_index ON member USING GIN(ts_search);
CREATE INDEX message_tsvector_index ON message USING GIST(ts_search);

-- Trigger 1
-- There must not exist an Admin with the same username as a Member

DROP FUNCTION IF EXISTS admin_member_identity CASCADE;
CREATE FUNCTION admin_member_identity() RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF EXISTS (SELECT username FROM member WHERE NEW.username = member.username) THEN
        RAISE EXCEPTION 'There must not exist an Admin with the same username as a Member.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS admin_member_identity on admin CASCADE;
CREATE TRIGGER admin_member_identity
    BEFORE INSERT OR UPDATE ON admin 
    FOR EACH ROW 
    EXECUTE PROCEDURE admin_member_identity();

-- Trigger 2
-- There must not exist a Member with the same username as an Admin

DROP FUNCTION IF EXISTS member_admin_identity CASCADE;
CREATE FUNCTION member_admin_identity() RETURNS TRIGGER AS 
$BODY$
BEGIN
    IF EXISTS (SELECT username FROM admin WHERE NEW.username = admin.username) THEN
        RAISE EXCEPTION 'There must not exist a Member with the same username as an Admin.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_admin_identity on member CASCADE;
CREATE TRIGGER member_admin_identity
    BEFORE INSERT OR UPDATE ON member 
    FOR EACH ROW 
    EXECUTE PROCEDURE member_admin_identity();

-- Trigger 3
-- A message's author must be a participant in the thread to which the message is being sent

DROP FUNCTION IF EXISTS message_sent CASCADE;
CREATE FUNCTION message_sent() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NOT EXISTS (
        SELECT participant_id 
        FROM message_thread_participant 
        WHERE NEW.sender_id = message_thread_participant.participant_id AND NEW.thread_id = message_thread_participant.thread_id
    ) THEN
        RAISE EXCEPTION 'A message''s author must be a participant in the thread to which the message is being sent.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS message_sent on message CASCADE;
CREATE TRIGGER message_sent
    BEFORE INSERT ON message
    FOR EACH ROW
    EXECUTE PROCEDURE message_sent();

-- Trigger 4
-- A member cannot bid in their own auction (BR01)

DROP FUNCTION IF EXISTS self_bidding CASCADE;
CREATE FUNCTION self_bidding() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT seller_id FROM auction WHERE NEW.bidder_id = auction.seller_id AND NEW.auction_id = auction.id ) THEN
        RAISE EXCEPTION 'A member cannot bid in their own auction.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS self_bidding on bid CASCADE;
CREATE TRIGGER self_bidding
    BEFORE INSERT ON bid
    FOR EACH ROW 
    EXECUTE PROCEDURE self_bidding();

-- Trigger 6
-- Set the most recent bid reference on the auction

DROP FUNCTION IF EXISTS most_recent_bid CASCADE;
CREATE FUNCTION most_recent_bid() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE auction
        SET latest_bid = NEW.id
        WHERE auction.id = NEW.auction_id;

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS most_recent_bid on bid CASCADE;
CREATE TRIGGER most_recent_bid
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE most_recent_bid();

-- Trigger 7
-- Whenever a user rates another, its rating must be automatically updated

DROP FUNCTION IF EXISTS update_rating_insert CASCADE;
CREATE FUNCTION update_rating_insert() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE member
        SET rating = rating + NEW.value
        WHERE member.id = NEW.ratee_id;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_rating_insert on rating CASCADE;
CREATE TRIGGER update_rating_insert
    AFTER INSERT ON rating
    FOR EACH ROW
    EXECUTE PROCEDURE update_rating_insert();

DROP FUNCTION IF EXISTS update_rating_update CASCADE;
CREATE FUNCTION update_rating_update() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE member
        SET rating = rating - OLD.value + NEW.value
        WHERE member.id = NEW.ratee_id;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_rating_update on rating CASCADE;
CREATE TRIGGER update_rating_update
    AFTER UPDATE ON rating
    FOR EACH ROW
    EXECUTE PROCEDURE update_rating_update();


DROP FUNCTION IF EXISTS update_rating_delete CASCADE;
CREATE FUNCTION update_rating_delete() RETURNS TRIGGER AS
$BODY$
BEGIN
    UPDATE member
        SET rating = rating - OLD.value
        WHERE member.id = OLD.ratee_id;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS update_rating_delete on rating CASCADE;
CREATE TRIGGER update_rating_delete
    AFTER DELETE ON rating
    FOR EACH ROW
    EXECUTE PROCEDURE update_rating_delete();

-- Trigger 9
-- When a new auction is created, a *Created Auction* notification is generated for each user that is following that auction's creator

DROP FUNCTION IF EXISTS created_auction_notification CASCADE;
CREATE FUNCTION created_auction_notification() RETURNS TRIGGER AS
$BODY$
DECLARE temprow RECORD;
DECLARE notif_id INTEGER;
BEGIN
	FOR temprow IN
        (SELECT follower_id 
		    FROM follow
                INNER JOIN auction ON follow.followed_id = auction.seller_id
		    WHERE follow.followed_id = NEW.seller_id)
    LOOP
		INSERT INTO notification (type, member_id)
			VALUES ('Created Auction', temprow.follower_id)
			RETURNING id INTO notif_id;

		INSERT INTO auction_notification (notification_id, auction_id)
		VALUES (notif_id, NEW.id);
    END LOOP;

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS created_auction_notification on auction CASCADE;
CREATE TRIGGER created_auction_notification
    AFTER INSERT ON auction
    FOR EACH ROW
    EXECUTE PROCEDURE created_auction_notification();

-- Trigger 10
-- When a user is outbidded in an auction they bidded on, an *Auction Outbid* notification is generated for that user

DROP FUNCTION IF EXISTS auction_outbid_notification CASCADE;
CREATE FUNCTION auction_outbid_notification() RETURNS TRIGGER AS
$BODY$
DECLARE notif_id INTEGER;
DECLARE member_id INTEGER;
BEGIN
    SELECT bidder_id INTO member_id
        FROM bid
        WHERE bid.auction_id = NEW.auction_id
            AND bid.bidder_id != NEW.bidder_id
            AND "date" = (
                SELECT MAX("date")
                    FROM bid
                        WHERE bid.auction_id = NEW.auction_id
                        AND bid.bidder_id != NEW.bidder_id
                );
    IF member_id IS NOT NULL THEN
		INSERT INTO notification(type, member_id)
			VALUES ('Auction Outbid', member_id)
            RETURNING id INTO notif_id;
        INSERT INTO auction_notification(notification_id, auction_id)
            VALUES (notif_id, NEW.auction_id);
    END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS auction_outbid_notification on bid CASCADE;
CREATE TRIGGER auction_outbid_notification
    AFTER INSERT ON bid
    FOR EACH ROW
    EXECUTE PROCEDURE auction_outbid_notification();

-- Trigger 11
-- When a user's bookmarked auction starts, a *Bookmarked Auction* notification is generated for that user

DROP FUNCTION IF EXISTS bookmarked_auction_notification CASCADE;
CREATE FUNCTION bookmarked_auction_notification() RETURNS TRIGGER AS
$BODY$
DECLARE 
	temprow RECORD;
BEGIN
	FOR temprow IN
        SELECT member_id
		FROM bookmarked_auction
		WHERE auction_id = NEW.id
    LOOP
		IF NEW.status = "Open" AND OLD.status = "Scheduled" THEN
			WITH notification_id AS (
				INSERT INTO notification (type, member_id)
				VALUES ('Bookmarked Auction', temprow.member_id)
				RETURNING id 
			)

			INSERT INTO auction_notification (notification_id, auction_id)
				VALUES (notification_id, NEW.id);
		END IF;
	END LOOP;

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS bookmarked_auction_notification on auction CASCADE;
CREATE TRIGGER bookmarked_auction_notification
	AFTER UPDATE ON auction
	FOR EACH ROW
	EXECUTE PROCEDURE bookmarked_auction_notification();

-- Trigger 12
-- When a user receives a new follower, a *User Followed* notification is generated for that user

DROP FUNCTION IF EXISTS user_followed_notification CASCADE;
CREATE FUNCTION user_followed_notification() RETURNS TRIGGER AS
$BODY$
DECLARE notif_id INTEGER;
BEGIN
	INSERT INTO notification (type, member_id)
		VALUES ('User Followed', NEW.followed_id)
		RETURNING id INTO notif_id;

	INSERT INTO user_notification (notification_id, member_id)
		VALUES (notif_id, NEW.follower_id);

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS user_followed_notification on follow CASCADE;
CREATE TRIGGER user_followed_notification 
    AFTER INSERT ON follow
    FOR EACH ROW
	EXECUTE PROCEDURE user_followed_notification();

-- Trigger 13
-- When a user receives a new message, a *Message Received* notification is generated for that user

DROP FUNCTION IF EXISTS message_received_notification CASCADE;
CREATE FUNCTION message_received_notification() RETURNS TRIGGER AS
$BODY$
DECLARE temprow RECORD;
DECLARE notif_id INTEGER;
BEGIN
	FOR temprow IN
        SELECT participant_id 
		FROM message_thread_participant
		WHERE thread_id = NEW.thread_id
    LOOP
		IF NEW.sender_id <> temprow.participant_id THEN
			INSERT INTO notification (type, member_id)
				VALUES ('Message Received', temprow.participant_id)
				RETURNING id INTO notif_id; 

			INSERT INTO message_notification (notification_id, message_id)
			VALUES (notif_id, NEW.id);
		END IF;
	END LOOP;

	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS message_received_notification on message CASCADE;
CREATE TRIGGER message_received_notification 
    AFTER INSERT ON message
    FOR EACH ROW
    EXECUTE PROCEDURE message_received_notification();

-- Trigger 14
-- Pre-calculate auction ts vector
DROP FUNCTION IF EXISTS auction_tsvector CASCADE;
CREATE FUNCTION auction_tsvector() RETURNS TRIGGER AS 
$BODY$
DECLARE member_username TEXT;
DECLARE member_name TEXT;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.title = NEW.title AND OLD.description = NEW.description THEN
            RETURN NEW;
        END IF;
    END IF;

    SELECT member.username, member.name
        INTO member_username, member_name
        FROM member
        WHERE member.id = NEW.seller_id;

    NEW.ts_search =
        setweight(to_tsvector('english', coalesce(NEW.title,'')), 'A')    ||
        setweight(to_tsvector('english', coalesce(NEW.description,'')), 'B')  ||
        setweight(to_tsvector('english', coalesce(member_username,'')), 'C') ||
        setweight(to_tsvector('english', coalesce(member_name,'')), 'D');

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS auction_tsvector on auction CASCADE;
CREATE TRIGGER auction_tsvector
    BEFORE INSERT OR UPDATE ON auction 
    FOR EACH ROW 
    EXECUTE PROCEDURE auction_tsvector();

-- Trigger 15
-- Pre-calculate member ts vector

DROP FUNCTION IF EXISTS member_tsvector CASCADE;
CREATE FUNCTION member_tsvector() RETURNS TRIGGER AS 
$BODY$
DECLARE member_username TEXT;
DECLARE member_name TEXT;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.username <> NEW.username OR OLD.name <> NEW.name OR OLD.bio <> NEW.bio THEN
            NEW.ts_search =
                setweight(to_tsvector('english', coalesce(NEW.username,'')), 'A') ||
                setweight(to_tsvector('english', coalesce(NEW.name,'')), 'B') ||
                setweight(to_tsvector('english', coalesce(NEW.bio,'')), 'C');
        END IF;
        IF OLD.username <> NEW.username OR OLD.name <> NEW.name THEN
            UPDATE auction
                SET auction.ts_search =
                    setweight(to_tsvector('english', coalesce(auction.title,'')), 'A')    ||
                    setweight(to_tsvector('english', coalesce(auction.description,'')), 'B')  ||
                    setweight(to_tsvector('english', coalesce(NEW.username,'')), 'C') ||
                    setweight(to_tsvector('english', coalesce(NEW.name,'')), 'D')
                WHERE auction.seller_id = NEW.id;
        END IF;
    END IF;

    IF TG_OP = 'INSERT' THEN
        NEW.ts_search =
            setweight(to_tsvector('english', coalesce(NEW.username,'')), 'A') ||
            setweight(to_tsvector('english', coalesce(NEW.name,'')), 'B') ||
            setweight(to_tsvector('english', coalesce(NEW.bio,'')), 'C');
    END IF;

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_tsvector on member CASCADE;
CREATE TRIGGER member_tsvector
    BEFORE INSERT OR UPDATE ON member 
    FOR EACH ROW 
    EXECUTE PROCEDURE member_tsvector();

-- Trigger 16
-- Pre-calculate message ts vector

DROP FUNCTION IF EXISTS message_tsvector CASCADE;
CREATE FUNCTION message_tsvector() RETURNS TRIGGER AS 
$BODY$
DECLARE member_username TEXT;
DECLARE member_name TEXT;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        IF OLD.body = NEW.body THEN
            RETURN NEW;
        END IF;
    END IF;

    NEW.ts_search = setweight(to_tsvector('english', coalesce(NEW.body,'')), 'A');

    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS message_tsvector on message CASCADE;
CREATE TRIGGER message_tsvector
    BEFORE INSERT OR UPDATE ON message 
    FOR EACH ROW 
    EXECUTE PROCEDURE message_tsvector();

-- Trigger 17
-- A banned member or a member without sell_permission cannot post an auction

DROP FUNCTION IF EXISTS member_auction_permission_check CASCADE;
CREATE FUNCTION member_auction_permission_check() RETURNS TRIGGER AS
$BODY$
DECLARE banned BOOLEAN;
DECLARE sell_permission BOOLEAN;
BEGIN
    SELECT member.banned, member.sell_permission
        INTO banned, sell_permission
        FROM member
        WHERE member.id = NEW.seller_id;

    IF banned THEN
        RAISE EXCEPTION 'Member is banned.';
    END IF;

    IF NOT sell_permission THEN
        RAISE EXCEPTION 'Member does not have permission to sell.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_auction_permission_check on auction CASCADE;
CREATE TRIGGER member_auction_permission_check
    BEFORE INSERT ON auction
    FOR EACH ROW 
    EXECUTE PROCEDURE member_auction_permission_check();

-- Trigger 18
-- A banned member or a member without bid_permission cannot post a bid

DROP FUNCTION IF EXISTS member_bid_permission_check CASCADE;
CREATE FUNCTION member_bid_permission_check() RETURNS TRIGGER AS
$BODY$
DECLARE banned BOOLEAN;
DECLARE bid_permission BOOLEAN;
BEGIN
    SELECT member.banned, member.bid_permission
        INTO banned, bid_permission
        FROM member
        WHERE member.id = NEW.bidder_id;

    IF banned THEN
        RAISE EXCEPTION 'Member is banned.';
    END IF;

    IF NOT bid_permission THEN
        RAISE EXCEPTION 'Member does not have permission to bid.';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS member_bid_permission_check on auction CASCADE;
CREATE TRIGGER member_bid_permission_check
    BEFORE INSERT ON bid
    FOR EACH ROW 
    EXECUTE PROCEDURE member_bid_permission_check();
```

#### A.2. Database population

The SQL code to populate the database can be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2112/-/blob/development/database/population/example.sql).

**Note:** Since the population script was too big for us to include here, we decided to leave as an attachment.

---

## Revision history

Changes made to the first submission:
- None so far

***

GROUP2112, 19/04/2021

* Eduardo Correia, up201806433@fe.up.pt 
* Ivo Saavedra, up201707093@fe.up.pt
* Telmo Baptista, up201806554@fe.up.pt (editor)
* Tiago Silva, up201806516@fe.up.pt

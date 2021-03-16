# EBD: Database Specification Component

## A4: Conceptual Data Model

![](A4/A4.png)

Figure 1: UML conceptual data model

## A5: Relational Schema, validation and schema refinement

> Brief presentation of the artefact goals.

### 1. Relational Schema

This artifact contains the Relational Schema obtained by mapping from the Conceptual Data Model.

The Relational Schema includes the relation schema, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.

Relation schemas are specified in the compact notation:

| Relation reference | Relation Compact Notation                                                                                                                                                                                                                                                                                                                                                            |
|:------------------ |:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R01                | Member(<ins>id</ins>, username **UK** **NN**, email **UK** **NN**, password **NN**, name **NN**, bio, joined **NN** **DF** *Today*, profile_picture, nsfw **NN** **DF** *false*, data_consent **NN** *false*, notifications **NN** *true*, outbid_notifications **NN** **DF** *true*, start_auction_notifications **NN** **DF** *true*, followed_user_activity **NN** **DF** *true*) |
| R02                | Auction(<ins>id</ins>, title **NN**, description **NN**, starting_bid **NN**, incremented_fixed, incremented_percent **CK** *incremented_fixed != NULL XOR incremented_percent != NULL*, start_date **NN**, end_date **NN** **CK** *end >= start*, status **NN** **CK** status **IN** Status, category **NN** **CK** category **IN** Categories, nsfw **NN** **DF** *false*, product_images, seller_id → Member)                                                                        |
| R03                | Bid(<ins>id</ins>, value **NN**, timestamp NN, auction_id → Auction **NN**, bidder_id → Member **NN**)                                                                                                                                                                                                                                                                               |
| R04                | Message(<ins>id</ins>, body **NN**, sender_id → Member **NN**, receiver_id → Member **NN**)                                                                                                                                                                                                                                                                                          |
| R05                | Report(<ins>id</ins>, description, timestamp **NN**, reporter_id → Member **NN**)                                                                                                                                                                                                                                                                                                    |
| R06                | Rating(<ins>id</ins>, value, auction_id → Auction, member_id → member)                                                                                                                                                                                                                                                                                                               |
| R07                | Admin(<ins>id</ins>, username **UK** **NN**, email **UK** **NN**, password **NN**)                                                                                                                                                                                                                                                                                                   |
| R08                | BookmarkedAuction(<ins>auction_id</ins> → Auction, <ins>member_id</ins> → Member)                                                                                                                                                                                                                                                                                                    |
| R09                | Notification(<ins>id</ins>, type **NN**, time **NN** **DF** Today, read **DF** *false*, member_id → Member **NN**)                                                                                                                                                                                                                                                                   |
| R09                | Permissions(<ins>id</ins>, bid_prohibition **DF** *false*, sell_prohibition **DF** *false*, banned **DF** *false*)                                                                                                                                                                                                                                                                   |

- **UK** - Unique Key
- **NN** - Not Null
- **DF** - Default
- **CK** - Check 
## Database structure

[archive_price](#archive_price)

### reservation

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `reservation` table |
| `organization_id` | int | No | - | Relation to [`party`](#party) record. ID of "organization" (Property Manager) who owns the Product to which this reservation is related |
| `agent_id` | int | No | - | Relation to [`party`](#party) record, ID of Channel Partner's party record. It means who was initialised current reservation process (Portal or Channel) |
| `customer_id` | int | No | - | Relation to [`party`](#party) record of customer (guest) who will rent a Product |
| `product_id` | int | No | - | Relation to [`product`](#product) record (house or room to rent) |
| `state` | varchar(15) | No | `Initial` | Status of record (`Initial`, `Confirmed`, `FullyPaid`, `Cancelled`) |
| `from_date` | date | No | - | Date when booking starts |
| `to_date` | date | No | - | Date when booking ends. This day will be available for another booking |
| `price` | double | No | - | NetRate price for current booking (without commissions, depends on settings) |
| `quote` | double | No | - | Full price for reservation with all the commissions. It's the price the customer pays  |
| `currency` | varchar(3) | No | - | Currency code of payment for reservation |
| `guests` | tinyint | No | `1` | Number of guests for current reservation |
| `notes` | text | Yes | - | Notes or exceptions related to reservation or its processing |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### archive_price

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `archive_price` table |
| `entity_type` | varchar(15) | No | `Reservation` | Type of entity to which this record belongs (`Reservation`, `Payment`, `Modification`) |
| `entity_id` | int | No | - | ID of entity to which this record belongs |
| `name` | varchar(45) | No | - | Name of archived price record or calculation element |
| `state` | varchar(15) | No | `Created` | Status of current record (`Created`, `Final`). `Created` means that current item is active, `Final` means that record was deleted (finalised) |
| `type` | varchar(15) | Yes | `NULL` | Type of record. Can be `TAX`, `FEE`, `PRICE`, `INFO`, `COMMISSION` etc |
| `value` | double | Yes | `NULL` | Value of record if applied |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### reservation_confirmation

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `reservation_confirmation` table |
| `reservation_id` | int | No | - | Relation to [`reservation`](#reservation) record |
| `channel_partner_id` | int | No | - | Relation to [`channel_partner`](#channel_partner) record |
| `confirmation_id` | varchar(45) | No | - | Confirmation number from Channel side. Reservation's alternative ID in Channel Partner 's DB |
| `created_date` | datetime | No | `NOW()` | Date and time when record was created |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |
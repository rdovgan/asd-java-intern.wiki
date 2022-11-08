## Database structure

![DB Scheme](https://github.com/rdovgan/asd-java-intern/blob/master/data/interns%20db.png)


### reservation

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `reservation` table |
| `organization_id` | int | No | - | Relation to [`party`](#party) record. ID of "organization" (Property Manager) who owns the Product to which this reservation is related |
| `agent_id` | int | No | - | Relation to [`party`](#party) record, ID of Channel Partner's party record. It means who was initialised current reservation process (Portal or Channel) |
| `customer_id` | int | No | - | Relation to [`party`](#party) record of customer (guest) who will rent a Product |
| `product_id` | int | No | - | Relation to [`product`](#product) record (house or room to rent) |
| `state` | varchar(15) | No | `Initial` | State of record (`Initial`, `Confirmed`, `FullyPaid`, `Cancelled`) |
| `from_date` | date | No | - | Date when booking starts (included) |
| `to_date` | date | No | - | Date when booking ends (excluded). This day will be available for another booking |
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
| `state` | varchar(15) | No | `Created` | State of current record (`Created`, `Final`). `Created` means that current item is active, `Final` means that record was deleted (finalised) |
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
| `created_date` | datetime | No | `CURRENT_TIMESTAMP` | Date and time when record was created |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### party

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `party` table |
| `name` | varchar(45) | No | - | Name of the party (user, partner, company) |
| `state` | varchar(15) | No | `Initial` | State of current record (`Created`, `Final`, `Initial`, `Suspended`) |
| `postal_address` | varchar(500) | Yes | `NULL` | Address of party (customer, PM, partner, company, agency) |
| `email_address` | varchar(100) | Yes | `NULL` | Email address of party |
| `mobile_phone` | varchar(30) | Yes | `NULL` | Mobile phone |
| `password` | varchar(255) | Yes | `NULL` | Hashed password for authentication |
| `currency` | varchar(3) | Yes | `NULL` | Default currency for usage |
| `user_type` | varchar(15) | Yes | `NULL` | Type of party record: `Administrator`, `PropertyManager`, `ChannelPartner`, `Customer`, `PMS` |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### channel_partner

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `channel_partner` table |
| `party_id` | int | No | - | Relation to [`party`](#party) record |
| `abbreviation` | varchar(6) | No | - | A short identifier of channel partner, three capital letters or more |
| `channel_name` | varchar(45) | No | - | Channel's name |
| `state` | carchar(15) | No | `Created` | State of record: `Created`, `Suspended`, `Initial` |
| `commission` | double | Yes | `NULL` | Commission of Channel, Travel Agent or Agency |
| `bp_commission` | double | No | `3.0` | Commission for reservation changed by BookingPal |
| `funds_holder` | tinyint | No | `0` | Configuration for Channel if it will charge funds for reservation. `0` - is not Funds Holder, funds will charge someone else, `1` - is Funds Holder, will change the funds |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### property_manager_info

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `property_manager_info` table |
| `pm_id` | int | No | - | Relation to [`party`](#party) record |
| `funds_holder` | tinyint | Yes | `NULL` | Configuration for PM if it will charge funds for reservation. `0` - is not Funds Holder, funds will charge someone else, `1` - is Funds Holder, will change the funds |
| `number_of_payments` | tinyint | Yes | `NULL` | Defines payment type for each product for this PM: `1` - Full payment, `2` - Split payment (one or more payments for one reservation will be processed) |
| `payment_amount` | double | Yes | `NULL` | First payment amount (flat or percent) that should be changed. Uses if Split payment is enabled |
| `payment_type` | tinyint | Yes | `NULL` | Type of payment if Split payment was used. `1` - Percentage, `2` - Flat fee, `3` - Nights (Number of nights for split payment) |
| `state` | varchar(15) | No | `Created` | State of PM: `Created`, `Suspended`, `Initial` |
| `commission` | double | Yes | `NULL` | Commission of Property manager |
| `net_rate` | tinyint | No | `0` | Calculation setting to define if commission is included in base price. `0` - Rack rate, `1` - Net rate |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### product

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `product` table |
| `supplier_id` | int | No | - | Relation to [`party`](#party) record. Product owner |
| `name` | varchar(45) | No | - | Name of product or short description |
| `state` | varchar(15) | No | `Created` | State of property: `Created`, `Final`, `Suspended`, `Initial`, `Incomplete` |
| `currency` | varchar(3) | No | - | Local currency for this property |
| `guests` | int | No | `1` | Max guests number for current property |
| `longitude` | double | Yes | `NULL` | Geometry longitude of the product's location |
| `latitude` | double | Yes | `NULL` | geometry latitude of the product's location |
| `physical_address` | varchar(255) | Yes | `NULL` | Detail product's address: street, city, region, postal code, country |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### price

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `price` table |
| `entity_type` | varchar(15) | No | - | Type of entity the price is linked (`Product`) |
| `entity_id` | int | No | - | Relation to [`product`](#product) record, if `Product` is the `entity_type` |
| `name` | varchar(45) | No | - | Name of price or short description |
| `state` | varchar(15) | Yes | `Initial` | State of record (`Initial`, `Created`, `Final` |
| `from_date` | date | No | - | From which date price will apply (included) |
| `to_date` | date | No | - | To which date price will apply (included) |
| `value` | double | No | - | The selling price per day in the specified currency |
| `currency` | varchar(3) | No | - | Currency of current price |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### fee

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `fee` table |
| `fee_type` | tinyint | No | - | Type of fee (`General`, `Mandatory`, `Optional`) |
| `product_id` | int | No | - | Relation to [`product`](#product) record |
| `name` | varchar(15) | Yes | `NULL` | Name of fee or short description |
| `state` | varchar(15) | No | `Initial` | State of record (`Initial`, `Created`, `Final`) |
| `from_date` | date | No | - | From which date fee will be apply (included) |
| `to_date` | date | No | - | To which date fee will be apply (included) |
| `tax_type` | tinyint | No | `1` | Is fee taxable or not taxable. `1` - Taxable, `2` - Not taxable |
| `unit` | tinyint | No | `1` | Defines how fee will be applied. `1` - per stay, `2` - per day, `3` - per person, `4` - per day and per person, `5` - per person extra, `6` - per day and per person extra |
| `value` | double | No | `0.0` | Amount of fee (percent or flat) |
| `value_type` | tinyint | No | `1` | Type of fee value. `1` - flat, `2` - percent |
| `currency` | varchar(3) | No | - | Currency of fee |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### pending_transaction

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `pending_transaction` table |
| `reservation_id` | int | No | - | Relation to [`reservation`](#reservation) record |
| `partial_iin` | varchar(4) | Yes | `NULL` | Last four digits of processed credit card |
| `charge_date` | datetime | No | - | Date and time when a payment will be processed by the payment gateway |
| `charge_amount` | double | No | - | An amount remaining to be charged |
| `status` | varchar(15) | No | - | Status of pending transaction. `1` - Active, Transaction is waiting to be charged; `2` - Pending, Charge was made but not cleared; `3` - Cleared, Charge was made and was cleared; `4` - Failed, Charge was made but failed; `5` - Deleted, Transaction was deleted by Admin; `6` - Canceled, The reservation was canceled by the PMS |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### payment_gateway_provider

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `payment_gateway_provider` table |
| `name` | varchar(25) | No | - | Name of gateway provider |
| `fee` | double | No | `0` | Fee amount for payment processing  |
| `autopay` | tinyint | No | `0` | Type of payment processing. `0` - Manual payment, `1` - Auto payment |
| `support_split_payment` | tinyint | No | `0` | Defines if provider supports split payment. `0` - Full payment only, `1` - Support split payment |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### payment_transaction

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `payment_transaction` table |
| `payment_provider` | int | No | - | Relation to [`payment_gateway_provider`](#payment_gateway_provider) record |
| `created_date` | datetime | No | `CURRENT_TIMESTAMP` | Date and time when this row was created |
| `reservation_id` | int | No | - | Relation to [`reservation`](#reservation) record |
| `funds_holder` | tinyint | No | - | FundsHolder setting value at the time when reservation was processed. `0` - PropertyManager, `1` - BookingPal, `2` - Splitted, `3` - ChannelPartner |
| `partial_iin` | varchar(4) | Yes | `NULL` | Last four digits of credit card used on payment processing |
| `status` | varchar(15) | No | - | Status of payment processing from Gateway provider: (`Failed`, `Accepted`, `Declined`, `Confirmed`) |
| `message` | varchar(1000) | Yes | `NULL` | Message from Gateway provider |
| `partner_id` | int | Yes | `NULL` | Channel partner who provided the reservation. Relation to [`channel_partner`](#channel_partner) record |
| `supplier_id` | int | Yes | `NULL` | Property manager who is the owner of product. Relation to [`party`](#party) record |
| `currency` | varchar(3) | No | - | Currency that was used for transaction processing |
| `total_commission` | double | Yes | `NULL` | Sum of all commissions for related reservation |
| `partner_payment` | double | Yes | `NULL` | Channel partner commission amount |
| `bp_payment` | double | Yes | `NULL` | BookingPal commission amount |
| `credit_card_fee` | double | Yes | `NULL` | Commission amount for using the payment system |
| `final_amount` | double | Yes | `NULL` | Total reservation amount. Equals to `reservation.quote` |
| `charge_type` | varchar(15) | Yes | `NULL` | Type of transaction processing: `Full` – one payment; `Deposit` – first payment, split payment case; `Second` – second payment, split payment case; `Modification` – transaction update, when we need to charge more funds or refund something |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |

### manager_to_channel

| Column | Type | Allow `NULL` | Default value | Description |
| ------ | ---- | ------------ | ------------- | ----------- |
| `id` | int | No | `auto_increment` | ID of `manager_to_channel` table |
| `property_manager_id` | int | No | - | Relation to [`property_manager_info`](#property_manager_info) record |
| `channel_partner_id` | int | No | - | Relation to [`channel_partner`](#channel_partner) record |
| `channel_partner_commission` | double | Yes | `NULL` | Specified Channel Partner's commission percent for linked PM |
| `funds_holder` | tinyint | Yes | `NULL` | Specified *FundsHolder* setting for linked Channel partner and Property Manager |
| `net_rate` | tinyint | Yes | `NULL` | Specified *NetRate* setting for linked Channel partner and Property Manager |
| `version` | timestamp | No | `CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` | Date when record was updated last time |
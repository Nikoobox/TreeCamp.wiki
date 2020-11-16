### Postgres Database Schema

 # users 
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| firstname | string |not null|  
| lastname | string |not null|         
|email	|string	| not null, indexed, unique |
|password_digest|	string|	not null|
|session_token|	string|	not null, indexed, unique|
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|

* add_index: username, unique: true
* add_index: email, unique: true
* add_index: session_token, unique: true



 # spots
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| host_id | integer | not null, foreign key|
| title | string | not null |    
| description | string | not null |
| price | integer | not null |   
| location | string | not null | 
| country | string | not null | 
| rating | integer | not null | 
| latitude | float | not null | 
| longitude | float | not null |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|     

* add_index: host_id, unique: true
* host_id references users


 # areas
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| spot_id | integer | not null, indexed, foreign key|
| num_sites | integer | not_null |
| max_guests | integer | not_null |
| lodging_provided | boolean | not_null |
| lodging | string | not_null |
| parking | boolean | not_null |
| ada_access | boolean | not_null |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|.  
* spot_id references spots
* author_id references users

 # essentials
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| spot_id | integer | not null, indexed, foreign key|
| elevator | boolean | not_null |
| campfire | boolean | not_null |
| toilet | boolean | not_null |
| pets | boolean | not_null |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|.  

* spot_id references spots
* add_index: spot_id, unique: true



 # amenities
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| spot_id | integer | not null, indexed, foreign key|
| portable_water | boolean | not_null |.  
| kitchen | boolean | not_null |
| shower | boolean | not_null |
| wifi | boolean | not_null |
| electricity | boolean | not_null |
| bugs_spray | boolean | not_null |
| zip_line | boolean | not_null |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|

* spot_id references spots
* add_index: spot_id, unique: true

 # details
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| spot_id | integer | not null, indexed, foreign key|
| min_nights | integer | not null |
| check_in | string | not null |
| check_out | string | not null |
| cancelation_policy | string | not null |
| on_arrival | string | not null |
| response_time | string | not null |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|

* spot_id references spots
* add_index: spot_id, unique: true

 # activities
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| spot_id | integer | not null, indexed, foreign key|
| biking | boolean | not null |
| fishing | boolean | not null |
| stargazing | boolean | not null |
| zip_lining | boolean | not null |
| hiking | boolean | not null |
| wildlife_watching | boolean | not null |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|

* spot_id references spots
* add_index: spot_id, unique: true

# bookings
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| spot_id | integer | not null, indexed, foreign key|
| visitor_id | integer | not null, indexed, foreign key|
| num_visitors| integer | not null |
| checkin_date| date | not null |
| checkout_date| date | not null |
| total_cost| integer | not null |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|

* spot_id references spots
* add_index: spot_id, unique: true
* visitor_id references users
* add_index: visitor_id, unique: true


 # reviews
| column name| data type | details |
| --- | --- | --- |
| id | integer | not null, primary key|
| title | string | not null |    
| body | string | not null |          
| author_id|integer| not null, indexed, foreign key |
| spot_id|integer| not null, indexed, foreign key |
|created_at|	datetime|	not null|
|updated_at|	datetime|	not null|

* add_index: author_id, unique: true
* add_index: spot_id, unique: true

  
  

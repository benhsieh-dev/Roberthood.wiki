**# Database Schema**

## users
users		
| column name     | data type | details |
| -----------     | --------- | ------- |
| id	          | integer   | not null, primary key |
| username        | string    | not null, indexed, unique  |
| first_name	  | string    | not null |
| last_name	  | string    | not null |
| session_token	  | string    | not null, indexed, unique  |
| password_digest | string    |	not null |
| created_at	  | datetime  | not null |
| updated_at	  | datetime  | not null | 

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## stocks

| column name	| data type | details  |
| -----------   | --------- | -------  |
| id	        | integer   | not null, primary key |
| investor_id	| integer   | not null, indexed, unique |
| ticker	| string    | not null, indexed, unique |
| company_name	| string    | not null, indexed, unique | 
| stock_price	| decimal   |          | 
| watchlist_id	| integer   | indexed, unique  |
| portfolio_id	| integer   | indexed, unique | 
| company_info  | text      | not null |
| created_at	| datetime  | not null | 
| updated_at	| datetime  | not null |

* index on investor_id, unique: true
* index on ticker, unique: true
* index on company_name, unique: true
* index watchlist_id, unique: true
* index portfolio_id, unique: true

## watchlists 

| column name	| data type	| details  |
| -----------   | ---------     | -------  |
| id	        | integer	| not null, primary key     | 
| name	        | string	| not null | 
| user_id	| integer	| not null, indexed, unique | 
| created_at	| datetime	| not null | 
| updated_at	| datetime	| not null | 

* index on user_id, unique: true




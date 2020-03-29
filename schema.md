**# Database Schema**

## users
users		
| column name     | data type | details |
| -----------     | --------- | ------- |
| id	          | integer   | not null, primary key |
| username        | string    | not null, indexed, unique  |
| email	          | string    | not null, indexed, unique  |
| session_token	  | string    | not null, indexed, unique  |
| password_digest | string    |	not null |
| created_at	  | datetime  | not null |
| updated_at	  | datetime  | not null | 

## stocks

| column name	| data type | details  |
| -----------   | --------- | -------  |
| id	        | integer   | not null, primary key |
| investor_id	| integer   | not null, indexed, unique |
| ticker	| string    | not null, indexed, unique |
| company_name	| string    | not null, indexed, unique | 
| stock_price	| decimal   |          | 
| watchlist_id	| integer   | indexed  |
| portfolio_id	| integer   | indexed, unique | 
| created_at	| datetime  | not null | 
| updated_at	| datetime  | not null |


## watchlists 

| column name	| data type	| details  |
| -----------   | ---------     | -------  |
| id	        | integer	| not null, primary key     | 
| name	        | string	| not null | 
| user_id	| integer	| not null, indexed, unique | 
| created_at	| datetime	| not null | 
| updated_at	| datetime	| not null | 


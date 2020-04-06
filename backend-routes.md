# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/user - returns a user information of displayed stocks 
* POST /api/user - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### stocks
* GET /api/stocks - returns relevant stocks (filtered by data/params)
* GET /api/stocks/:id - returns stock
* POST /api/stocks - Add a stock to portfolio
* DELETE /api/stocks/:id - sell a stock from portfolio

### watchlists
* POST /api/watchlists/:watchlist_id - add a stock to watchlist
* DELETE /api/watchlists/:watchlist_id - remove a stock from watchlist

###transactions
* GET /api/transactions -return relevant transactions (filtered by data/params)
* GET /api/transactions/:id - returns transaction
* PATCH /api/transactions/:id - edit a stock transaction information

Note: likes does not include a GET route because we will have these routes render the api/stocks/show.json.jbuilder view. See [Sample State](https://github.com/bqh5026/Roberthood/wiki/sample-state)
# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed stocks 
* POST /api/users - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### stocks
* GET /api/stocks - returns relevant stocks (filtered by data/params)
* GET /api/stocks/:ticker - returns stock
* POST /api/stocks - Add a stock to portfolio
* PATCH /api/stocks/:ticker - edit a stock transaction information
* DELETE /api/stocks/:ticker - sell a stock from portfolio

### likes
* POST /api/stocks/:ticker/likes - add a stock to watchlist
* DELETE /api/stocks/:ticker/likes - remove a stock from watchlist

Note: likes does not include a GET route because we will have these routes render the api/stocks/show.json.jbuilder view. See [Sample State](https://github.com/bqh5026/Roberthood/wiki/sample-state)
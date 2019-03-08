## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
`users`
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`stocks`
* `GET /api/stocks/` - Returns all stocks for use in search.
* `GET /api/stocks/:symbol` - returns the stock's information.

`transactions`
* `POST /api/transactions/` - creates a new transaction, either purchase or sale of a given stock`

`stock_watches`
* `POST /api/watched_stocks/` - user starts watching a stock
* `DELETE /api/watched_stocks/:stock_watch_id` -user stops watching a stock
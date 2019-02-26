## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
`users`
* `GET /api/users/:id` - fetches user info, along with watched stocks and transactions for the user's profile.
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`stocks`
* `GET /api/stocks/:id` - returns the stock's symbol for use in external API call to get stock info.

`transactions`
* `POST /api/transactions/` - creates a new transaction, either purchase or sale of a given stock`

`watched_stocks`
* `POST /api/watched_stocks/` - user starts watching a stock
* `DELETE /api/watched_stocks/:stock_id` -user stops watching a stock
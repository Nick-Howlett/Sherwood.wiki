## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
`users`
* `GET /api/users` - fetches user id, along with watched and owned stocks for profile.
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`stocks`
* `GET /api/stocks/:stock_id` - returns the stock's symbol for use in external API call to get stock info.

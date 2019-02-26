## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
`users`
* `GET /api/users/:id` - fetches user info, along with watched and owned stocks for profile.
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`stocks`
* `GET /api/stocks/:id` - returns the stock's symbol for use in external API call to get stock info.

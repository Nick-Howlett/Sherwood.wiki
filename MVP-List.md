# MVP List

This fullstack project is a clone of robinhood, a financial website where users can trade and track stocks, view news about companies, and chart their portfolio's growths/losses over time.

1. **Deployment to Heroku (.5 Days)**
2. **User Authentication (2 Days)**
    * User can sign up, sign in, and sign out
    * Includes a demo login button to avoid creating a new account to try the site
    * Portfolio, dashboard, asset info and search are all inaccessible without login
3. **Dashboard & Portfolio (2 Days)**
    * Logged in users can view their portfolio chart for the following time periods: one day, one week, one month, three 
    months, one year, and all time.
    * Portfolio chart can be moused over to inspect individual time point. Total assets and % lost and gain are 
    dynamically displayed for each time point.
    * Adequate Styling
    * Smooth, bug-free navigation
    * Adequate and appropriate seeds to demonstrate the feature
4. **Stock Detail (2 Days)**
    * Logged in users can view pages detailing invidual stocks
    * Stock detail page displays a responsive chart with the same time periods as the profile view, as well as information 
    on the company and company-related news. 
    * Users can buy and sell shares of stock on stock detail page.
        * Buying and selling is a CRUD operation.
             * Create a new `stock_ownership` when users first buy stock in a company
             * Read `stock_ownerships` when displaying the user's owned stocks
             * Update the `num_shares` value of `stock_ownerships` when users buy and sell stock
             * Destroy the `stock_ownerships` row when a user sells all stock in a company
    * Adequate Styling
    * Smooth, bug-free navigation
    * Adequate and appropriate seeds to demonstrate the feature
5. **Watchlist (1 Day)**
    * Logged in users are shown their watchlist, individual stock pages display button to add or remove stock from
    watchlist.
    * Watchlist defaults to preset companies on user creation
    * Users are shown a list of owned stocks at the top of their watchlist.
    * Adequate Styling
    * Smooth, bug-free navigation
    * Adequate and appropriate seeds to demonstrate the feature
6. **Stock Search (1 Day)**
    * Users can type a stock or company name into the top search bar to dynamically display a list of matches
    * List items link to stock detail page
    * Adequate Styling
    * Smooth, bug-free navigation
    * Adequate and appropriate seeds to demonstrate the feature
7. **Production README (.5 Days)**
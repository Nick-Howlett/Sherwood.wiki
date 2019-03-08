Component hierarchy:
 * `Root`
    * `App`
      * `NavBar`
        * `SearchBar`
      * Route-rendered components as shown below
      * `Footer`

  The following components are rendered by our router, and will sit between `NavBar` and `Footer` in the hierarchy.
* `/`
    * `Splash` if user not logged in
        * `SplashNav`
        * `SplashBody`
    * `Profile`
      * `Chart`
    * `WatchList`
         * `WatchListItem`
    * `News`
      * `Article`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/demologin`
    * `SessionForm`
* `/stocks`
  * `/stocks/:stockId`
      * `Chart`
      * `StockAbout`
      * `News`
      * `StockTransactionForm`


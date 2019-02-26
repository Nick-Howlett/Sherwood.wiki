```js
{
  entities: {
      users: {
          6: {
              id: 6,
              username: "Friar_Tuck3123"
          },
          17: {
              id: 17,
              username: "xXSheriff_of_N0ttinghamXx"
          }
      },
      stocks: {
          6: {
              id: 6,
              name: "Apple",
              symbol: "AAPL"
          }, 
          293: {
              id: 293,
              name: "AK Steel",
              symbol: "AKS"
          },
          38: {
              id: 38,
              name: "Alphabet",
              symbol: "GOOGL"
          }
      },
      stockPurchases: {
          9047: {
              id: 9047,
              userId: 17,
              stockId: 38,
              transactionType: "sale"
              stockPrice: 103.78,
              numShares: 238,
              transactionTime: 2/18/2017 21:23:07
          },
          1937: {
              id: 1937,
              userId: 17,
              stockId: 293,
              transactionType: "purchase"
              stockPrice: 23.38,
              numShares: 19
              transactionTime: 2/18/2017 11:03:27
          },
          837: {
              id: 837,
              userId: 6,
              stockId: 293,
              transactionType: "purchase"
              stockPrice: 3.87,
              numShares: 103
              transactionTime: 2/18/2017 10:37:01
          }
      },
      watchedStocks: {
          1293: {
              id: 1293,
              userId: 17,
              stockId: 6
          },
          2314: {
              id: 2314,
              userId: 17,
              stockId: 293
          },
          938: {
              id: 938,
              userId: 6,
              stockId: 6
          }
      },
      articles: {
          983: {
              id: 938
              title: "Google Announces Breakthrough on General AI"
              body: "Google announced Tuesday, February 6th, that their AI Google DeepBrain has already made 67% of the world into paperclips and is showing no sign of stopping"
          }
      }
  }
  session: {
      userId: 17
  }
  errors: {
      session: ["Invalid credentials"]
  }
{
```
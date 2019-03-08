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
        GOOGL: {
          charts: {
            "1d": [{}, {}, {}],
            "1w": [{}, {}, {}],
            "1m": [{}, {}, {}],
            "3m": [{}, {}, {}],
            "1y": [{}, {}, {}],
            "5y": [{}, {}, {}]
          },
          stocks: {
             "GOOGL": {
                name: "Alphabet Inc.",
                symbol: "GOOGL",
                earningsRatio: 25.79,
                ...
             },
             ...
          },
          news: {
            articles{
              title: "Google Announces Breakthrough on General AI",
              description: "Google announced Tuesday, February 6th, that their AI Google DeepBrain has already made 67% of the world into paperclips and is showing no sign of stopping",
              source: BBC,
              ...
            },
          },
          search: {
             "AAAU": {
                  symbol: "AAAU",
                  name: "Perth Mint Physical Gold",
              }
            "AA" {
                symbol: "AA",
                name: "Alcoa",
            },
            ...
          }
          s
        },
      },
      transactions: {
        9047: {
          id: 9047,
          userId: 17,
          stockSymbol: "GOOGL",
          transactionType: "sale"
          stockPrice: 103.78,
          numShares: 238,
          transactionTime: 2/18/2017 21:23:07
        },
        1937: {
          id: 1937,
          userId: 17,
          stockSymbol: "AAPL",
          transactionType: "purchase"
          stockPrice: 23.38,
          numShares: 19
          transactionTime: 2/18/2017 11:03:27
        },
        837: {
          id: 837,
          userId: 6,
          stockSymbol: "AKS",
          transactionType: "purchase"
          stockPrice: 3.87,
          numShares: 103
          transactionTime: 2/18/2017 10:37:01
        }
      },
      watchedStocks: {
        1293: {
          id: 1293,
          chart: [{}. {}, {}],
          prev: 1237.02
          userId: 17,
          stockSymbol: "AAAU"
        },
        2314: {
          id: 2314,
          chart: [{}. {}, {}],
          prev: 847.02
          userId: 17,
          stockSymbol: "GOOGL"
        },
        938: {
          id: 938,
          chart: [{}. {}, {}],
          prev: 38.27
          userId: 6,
          stockSymbol: "NFLX"
        }
      }
  }
  session: {
      userId: 17
  }
  errors: {
      session: ["Invalid credentials"]
      transaction: ["Not enough buying power"]
  }
{
```
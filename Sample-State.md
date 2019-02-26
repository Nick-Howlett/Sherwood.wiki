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

        stockOwnerships: {
            9047: {
                id: 9047,
                user_id: 17,
                stock_id: 38,
                numShares: 238
            },

            1937: {
                id: 1937,
                userId: 17,
                stockId: 293,
                numShares: 19
            },

            837: {
                id: 837,
                userId: 6,
                stockId: 293,
                numShares: 103
            }
        },

        watchlists: {
            18: {
                id: 18,
                userId: 6
            },

            129: {
                id: 129
                userId: 17
            }
        },

        watchlistItems: {
            1293: {
                id: 1293,
                watchlistId: 18,
                stockId: 6
            },

            2314: {
                id: 2314,
                watchlistId: 18,
                stockId: 293
            },

            938: {
                id: 938,
                watchlistId: 129,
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
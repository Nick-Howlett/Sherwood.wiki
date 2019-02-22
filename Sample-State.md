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
                code: "AAPL"
            }, 

            293: {
                id: 293,
                name: "AK Steel",
                code: "AKS"

            },

            38: {
                id: 38,
                name: "Alphabet",
                code: "GOOGL"
            }

        },

        stock_ownerships: {
            9047: {
                id: 9047,
                user_id: 17,
                stock_id: 38,
                shares: 238
            },

            1937: {
                id: 1937,
                user_id: 17,
                stock_id: 293,
                shares: 19
            },

            837: {
                id: 837,
                user_id: 6,
                stock_id: 293,
                shares: 103
            }
        },

        watchlists: {
            18: {
                id: 18,
                user_id: 6
            },

            129: {
                id: 129
                user_id: 17
            }
        },

        watchlist_items: {
            1293: {
                id: 1293,
                watchlist_id: 18,
                stock_id: 6
            },

            2314: {
                id: 2314,
                watchlist_id: 18,
                stock_id: 293
            },

            938: {
                id: 938,
                watchlist_id: 129,
                stock_id: 6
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
{
```
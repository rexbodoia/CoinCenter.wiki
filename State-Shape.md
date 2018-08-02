```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "rexbodoia",
      },
      2: {
        id: 2,
        username: "johnsmith13",
      }
    },
    coins: {
      1: {
        id: 1,
        name: "Bitcoin",
        ticker_symbol: "BTC"
      },
      2: {
        id: 2,
        name: "Bitcoin Cash",
        ticker_symbol: "BCH"
      },
      3: {
        id: 3,
        name: "Ethereum",
        ticker_symbol: "ETH"
      },
      4: {
        id: 4,
        name: "Litecoin",
        ticker_symbol: "LTC"
      }
    },
    ownerships: {
      1: {
        id: 1,
        user_id: 2,
        coin_id: 3,
        amount: 903.67
      },
      2: {
        id: 2,
        user_id: 1,
        coin_id: 1,
        amount: 656.63
      },
      3: {
        id: 3,
        user_id: 2,
        coin_id: 4,
        amount: 1312.47
      }
    },
    dates: {
      1: {
        id: 1,
        date: "...."
      },
      2: {
        id: 2,
        date: "...."
      },
      3: {
        id: 3,
        date: "...."
      },
      4: {
        id: 4,
        date: "...."
      },
      5: {
        id: 5,
        date: "...."
      }
    },
    coinPrices: {
      1: {
        id: 1,
        date_id: 4,
        coin_id: 2,
        price: 8031.43
      }
      2: {
        id: 2,
        date_id: 1,
        coin_id: 1,
        price: 113.18
      }
      3: {
        id: 3,
        date_id: 5,
        coin_id: 1,
        price: 7421.67
      }
      4: {
        id: 4,
        date_id: 4,
        coin_id: 3,
        price: 42.67
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    addCard: ["Invalid card credentials"],
  },
  session: { currentUserId: 3 }
}
```
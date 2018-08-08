```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "rexbod@gmail.com",
      },
      2: {
        id: 2,
        email: "jsmith13@gmail.com",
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
    balances: {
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
    prices: {
      1: {
        id: 1,
        date: ...,
        coin_id: 2,
        price: 8031.43
      },
      2: {
        id: 2,
        date: ...,
        coin_id: 1,
        price: 113.18
      },
      3: {
        id: 3,
        date: ...,
        coin_id: 1,
        price: 7421.67
      },
      4: {
        id: 4,
        date: ...,
        coin_id: 3,
        price: 42.67
      }
    },
    transactions: {
      1: {
        id: 1,
        date: ...,
        user_id: 2,
        coin_id: 3,
        amount: 100.00
      },
      2: {
        id: 2,
        date: ...,
        user_id: 1,
        coin_id: 1,
        amount: 250.00
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    addCard: ["Invalid card credentials"],
  },
  session: { currentUserId: 3 }
}
```
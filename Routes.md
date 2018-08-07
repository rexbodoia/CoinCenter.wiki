## HTML
+ `GET /` `StaticPagesController#root`
## API Endpoints:
### Users
+ `GET /api/users/id` - retrieve user information
+ `POST /api/users` - sign user up
### Session
+ `GET /api/session` - log in
+ `DELETE /api/session` - log out
### Coins
+ `GET /api/coins` - retrieve all four coins for the dashboard
+ `GET /api/coins/id` - retrieve the info for a coin
+ `GET /api/users/:user_id/coins` - retrieve the coins owned by a user
+ `GET /api/coins/:coin_id/prices` - retrieve price data for a particular coin
+ `PATCH /api/coins/:coin_id/prices` - update a coin’s price
### Cards
+ `GET /api/users/:user_id/cards` - retrieve all of a user’s cards
+ `POST /api/users/:user_id/cards` - add a new card for a user
### Balances
+ `GET /api/users/:user_id/balances` - retrieve all balances for a given user
+ `POST /api/users/:user_id/balances` - add a new balance for a user
+ `PATCH /api/users/:user_id/balances/:balance_id` - change the amount of a balance
+ `DELETE /api/users/:user_id/balances/:balance_id` - remove a balance
### Transactions
+ `GET /api/transactions/` - retrieve all of the transactions
+ `GET /api/users/:user_id/transactions` - retrieve all of a user's transactions
+ `POST /api/users/:user_id/transactions` - add a new transaction for a given user
+ `DELETE /api/users/:user_id/transactions` - remove a user's transaction (if something went wrong)

## Frontend Routes:
+ `/signin`
+ `/signup`
+ `/dashboard` - home page
+ `/assets/:coinSymbol` - prices and information for each coin
+ `/buy/:coinSymbol` - the buy page for buying a particular coin
+ `/sell/:coinSymbol` - the sell page for a particular coin
+ `/` - navbar/header will render on all logged in pages
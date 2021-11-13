**API Documentation**

Through our JSON API you can perform provably fair rolls, transfer ROLLS to other users and interface with the house dice pragmatically. All requests should start with https://dicing.io/API.aspx?key=yourkey

You can activate your API key over at https://dicing.io/APIkey.aspx

All API Rolls including bets cost 1 ROLLS to perform and are deducted from your Dicing.IO balance.

# Types of request

### Roll
Syntax: https://dicing.io/API.aspx?key=yourkey&roll=1&clientseed=fhqwhgads

Usage: Generates a provably fair dice roll. ClientSeed is an optional parameter and one will be generated if not specified. Nonce increments each time the key is used.

Values returned:

Username
RollID
Result

### Bet
Syntax: https://dicing.io/API.aspx?key=yourkey&clientseed=fhqwhgads&betvalue=420&bettype=over&uonumber=69

Usage: A way of interacting pragmatically with the house dice. The above would place a bet of 420 ROLLS on the result being over 69

Values returned:

Username
GameID
RollID
UnderOver
BetPlacement
NumberResult
GameResult
BetValue
Winnings

### Balance
Syntax: https://dicing.io/API.aspx?key=yourkey&balance = 1

Usage: Returns your ROLLS balance

Values returned:

Username
Balance

### Trade
Syntax: https://dicing.io/API.aspx?key=yourkey&tradeuser=bob&tradevalue=420

Usage: For transferring ROLLS to different Dicing accounts. The above would transfer Bob 420 ROLLS from your available balance

Values Returned:

Username
Amount
TradingUsername

### NextServerSeed
Syntax: https://dicing.io/API.aspx?key=yourkey&serverseed=1

Usage: Returns the hash of the next server seed that will be used when you call the API

Values Returned:

Username
Seed
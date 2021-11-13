**API Documentation**

Through our JSON API you can perform provably fair rolls, transfer ROLLS to other users and interface with the house dice pragmatically. All requests should start with https://dicing.io/API.aspx?key=yourkey

You can activate your API key over at https://dicing.io/APIkey.aspx

All API Rolls including bets cost 1 ROLLS to perform and are deducted from your Dicing.IO balance.

# Types of request

### APIRoll
Syntax: https://dicing.io/API.aspx?key=yourkey&roll=1&clientseed=fhqwhgads
ClientSeed is an optional parameter and one will be generated if not specified.

### Values returned:

Username
RollID
Result
### APIBet
Syntax: https://dicing.io/API.aspx?key=yourkey&clientseed=fhqwhgads&betvalue=420&bettype=over&uonumber=69
The above would place a bet of 420 rolls on the result being over 69

### Values returned:

Username
GameID
RollID
UnderOver
BetPlacement
NumberResult
GameResult
BetValue
Winnings

### APIBalance
Syntax: https://dicing.io/API.aspx?key=yourkey&balance = 1

### Values returned:

Username
Balance

### APITrade
Syntax: https://dicing.io/API.aspx?key=yourkey&tradeuser=bob&tradevalue=420
The above would transfer Bob 420 ROLLS from your available balance

### Values Returned:

Username
Amount
TradingUsername

### APINextServerSeed
Syntax https://dicing.io/API.aspx?key=yourkey&serverseed=1

### Values Returned:

Username
Seed
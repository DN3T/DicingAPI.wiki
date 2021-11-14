**Dicing.IO API Documentation**

Through our JSON API you can perform provably fair dice rolls.

Aquire your API key over at: https://dicing.io/APIkey.aspx

API requests are funded by the ROLLS utility token. All API requests cost 1 ROLL to perform.

RNG.Farm is a "Roll explorer" which publishes all API rolls publicly and links directly to provably fair verification. 

# Types of request

### Roll
Syntax: https://dicing.io/API.aspx?key=yourkey&roll=1&clientseed=fhqwhgads

Usage: Generates a provably fair dice roll. ClientSeed is an optional parameter and one will be generated if not specified. Nonce increments each time the key is used.

Values returned:

ServerSeed

ServerSeedHashed

ClientSeed


Nonce

RollHash

Result

RollID

GameID

PlayerID

OneToSixResult*

*If you only want to return a dice roll result of 1-6 you can specify "&response_format=1" as an additional parameter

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
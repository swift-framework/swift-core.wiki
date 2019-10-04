Global Objects
- `swift.auth` - Register/Save/Loading account information
- `swift.chalk` - Chalk NPM Package
- `swift.db` - Database connection and account validation.
- `swift.finance` - Bank functionality
- `swift.prefix` - Common prefixes used in chat
- `swift.time` - Time functionality
- `swift.utility` - Useful functions

Functions
- `swift.db.handle.query(queryString, callback);` - Sends a query to the server.
- `swift.time.getTime();` - Returns the current time (hour:minute:second).
- `swift.time.getFullDateTime();` - Returns a full date and time string (day/month/year hour:minute:second)
- `swift.utility.findPlayer(name/id);` - Returns the player if they're currently online.

Player Extensions
- `player.getMoney();` - Gets the players money
- `player.setMoney(amount)` - Sets the amount of money on the player

Events
- `swift:onPlayerLogin` - When the player successfully logs in

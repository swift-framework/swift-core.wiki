Global Objects
- `swift.auth` - Register/Save/Loading account information
- `swift.chalk` - Chalk NPM Package
- `swift.colshapes` - Holds colshape information for the server
- `swift.db` - Database connection and account validation.
- `swift.finance` - Bank functionality
- `swift.markers` - Marker information for the server
- `swift.prefix` - Common prefixes used in chat
- `swift.time` - Time functionality
- `swift.utility` - Useful functions

Functions
- `swift.db.handle.quer(queryString, callback);` - Sends a query to the server.
- `swift.time.getTime();` - Returns the current time (hour:minute:second).
- `swift.time.getFullDateTime();` - Returns a full date and time string (day/month/year hour:minute:second)
- `swift.utility.findPlayer(name/id);` - Returns the player if they're currently online.
- `swift.utility.createMarker(type, x, y, z, scale);` - Create a marker with a colshape.
- `swift.utility.deleteMarker(player, markerID);` - Delete a marker

# Configuration
Inside swift-core is a config.example.json file which contains all customisable variables possible in the server. This page will go through and explain each variable and what it does.

## Setting up
Duplicate or rename `config.example.json` to `config.json` to get started, then edit the file and change any values necessary.

## Variables
* `db_host` : Hostname/IP address of your MySQL server.
* `db_name` : Name of the database.
* `db_username` : The username to your MySQL database (Not the username to log into swift-core).
* `db_password` : The password to your MySQL database login.
* `db_connectionLimit` : The number of connections the DB can handle at one time. This is different depending on all systems so you'll need to figure out what your limit is or how much your server can handle. Enable db_debug if you believe your connections are hitting their limits.
* `db_debug` : Enables a debug feature and will output current connection info while your server runs.
* `startingMoney` : The amount of money a player will be given when they register.
* `startingHealth` : The amount of health given when they register.
* `startingArmour` : The amount of armour given when they register.
* `timeSpeed` : How fast you want time to be going. If you put `1`, every one real life second is 1 second in-game. Put `2` if you want every real life second to be two seconds in-game. This can be any number you want and there's no limit.
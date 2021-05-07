# Initial creation
Once a player joins, a profile will be created for them.
This profile is an instance of a Java class.
# Identity
An instance of this class identifies with the player in 2 ways:
1. Player's UUID (the unique ID for the MC user - this never changes)
2. Discord ID (if applicable)
# Subject to change
## Constants
These values will always stay the same and cannot be changed.
1. Player UUID (16 characters long)
2. Join date
## Variables
1. Discord user ID.
`To verify discord membership and associate the discord user with the player's profile. More purposes might be added. Must be alterable by the player.`
## Lists
1. Warnings. `Each warning will have a message, issuer, timestamp, and an optional duration.`
# Discord system
## Related functions
### Verify or change discord membership.
User instructions:
1. Join discord server.
2. Enter MC username in discord.
3. Accept confirmation message in-game.

Bot actions upon confirmation:
1. Add the member role to the discord user.
2. Kick any existing discord user.
`Include lock function to avoid unwanted spam.
If an account is already linked, alert them that it will be kicked from the discord server to accommodate the change.`
## Discord commands
### .reply (mod-only)
### .onlineplayers (mod-only)
# In game system
## Discord verification
### Message
We have been requested to link the discord account `@<tag>`  with yours.<br>
Please be aware that any existing account will be kicked upon confirmation.<br>
[ CONFIRM ] [ DENY ] [ BLOCK ]
### Functionality
The user clicks on [ CONFIRM ] to confirm and link, etcetera.<br>
[ BLOCK ] blocks the discord account on the other end from making further link requests.

# Planning to-dos
* Moderation commands. `/warn <player> <msg>`, `/userinfo <player>`
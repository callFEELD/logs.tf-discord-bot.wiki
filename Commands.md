Here is a list of commands every user is able to use:

- `!logs help`
shows you all the commands listed below
- `!logs`
shows your last played match with details about your performance
- `!logs profile`
shows your logs.tf profile

- `!logs @<name>`
shows the last log of the player you looked for
- `!logs @<name> profile`
shows the logs.tf profile of the player you looked for

- `!logs match <teamname>`
shows the latest match (scrim, lobby, official) of a team with details about your performance
- `!logs teams`
shows the available teams
- `!logs teams <teamname> players`
shows the players in the team

- `!logs addme <SteamID64>`
adds your self to the bot with your steamid

If you are a moderator you can create/delete teams, add/remove players to the system, add/remove players to teams
These commands list can also be triggered with the commmand `!logs modhelp`

- `!logs modhelp` shows the moderator commands listed below
- `!logs user add @<name> <SteamID64>`
to add a player to the system with his/her SteamID64. This command can also be used to update a player's SteamID64.
- `!logs user remove @<name>`
removes the player from the system.

- `!logs teams create <teamname> <format>`
Creates a new team. Format is the type of the team (6 = 6v6, 9 = Highlander, 4 = 4v4 and so on).
- `!logs teams delete <teamname>`
Removes a team from the system.

!logs teams add <teamname> @<name> <name>
Stores a player with a specific name into a team.
!logs teams remove <teamname> @<name>
Removes a player from a team.
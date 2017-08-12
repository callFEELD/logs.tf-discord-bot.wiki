`!logs match <teamname>` can show your the latest match (scrim, lobby, official and other logs) of a team.

## How it works:
Each team is specified by there format (6 = 6v6, 9 = 9v9 and so on)

The system checks the logs for every player in the team with a specific log limit (standard = 25). All logs are sorted by there time. The log with the latest date and time, and with minimal amount of players in the log and the maximum (the format number) will be outputted.

### minimal amount of players:
6 (6v6): 5

9 (9v9): 7

4 (4v4): 3

2 (2v2): 2 
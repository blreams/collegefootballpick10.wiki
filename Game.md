The Game model is used for tracking individual game results. A Game is associated with a Week. A Game also has a number to fix its position within a Week (ie. there are 10 games per Week numbered 1 to 10). Each Game has two Teams that are playing. One of those Teams will be favored by a point spread. As the game progresses, each team can have actual points scored. At the conclusion of the game, the points scored in conjunction with the point spread will determine which team was the correct one to select as a game winner.

* week -- ForeignKey('Week'), link to a Week object.
* gamenum -- Integer, fixes the game's position within the week (ie. 1 to 10).
* team1 -- ForeignKey('Team'), link to a Team object (the visiting team).
* team2 -- ForeignKey('Team'), link to a Team object (the home team).
* team1_actual_points -- Integer, points scored by team1.
* team2_actual_points -- Integer, points scored by team2.
* favored -- Integer, indicates the favored team (1 or 2, but set to 0 initially).
* spread -- Decimal, the point spread (always a fraction, ie. 10.5 as opposed to 10).
* kickoff -- DateTime, the scheduled kickoff time.
* game_state -- Integer, 0=invalid, 1=not started, 2=in progress, 3=final.
* quarter -- String, "1st", "2nd", "3rd", "4th", "OT".
* time_left -- String, minutes:seconds remaining in the quarter (ie. "15:00").

See [Issue #17](../issues/17)

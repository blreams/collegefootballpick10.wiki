The Team model is used to store information about each team.

* team_name -- String, the name of the team (ie. "Georgia Tech")
* mascot -- String, the team mascot (ie. "Yellowjackets")
* conference -- ForeignKey('Conference'), link to Conference object.
* current -- Boolean, True if team should be included in game selection lists.

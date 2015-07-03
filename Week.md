The Week model is used as a unique reference to a particular week of any pool season, and it will keep track of the state of the week in terms of whether picks are locked and/or scores are locked. It will also store the weekly pool winner.

* year -- ForeignKey('Year'), link to a Year object.
* weeknum -- Integer, value from 1 to the number of weeks in a season (13).
* winner -- ForeignKey('Player'), link to Player object.
* lock_picks -- DateTime, sets the pick deadline, once past no pick changes are allowed.
* lock_scores -- Boolean, starts False, commissioner will set this to True when games are complete at which point no one but a commissioner can change game results.

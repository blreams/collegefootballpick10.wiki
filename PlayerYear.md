The PlayerYear model is a way to store multiple years participation for each Player.

* player -- ForeignKey('Player'), link to a Player object.
* year -- ForeignKey('Year'), link to a Year object.

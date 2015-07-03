The Pick model is used to store information about each pick that Players make.

* player -- ForeignKey('Player'), link to Player object.
* game -- ForeignKey('Game'), link to Game object.
* winner -- Integer, indicates which team was picked to win (1 or 2, but 0 means pick has not been made).
* team1_predicted_points -- Integer, only for game 10 specify team1 points, used for tie-breaker.
* team2_predicted_points -- Integer, only for game 10 specify team2 points, used for tie-breaker.

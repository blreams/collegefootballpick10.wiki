# Django Queries
Django provides a rich set of ways to query the database. In addition to simple SELECT queries, with django you can easily do complex JOIN queries and syntax is natural and straightforward.

## Simple Query
Suppose I want to get a list of all the teams in the Team model.
```
# This will get a query object for all teams
teams = Team.objects.all()
```

Suppose I want a list of all the teams in the Team model that use 'Tigers' for the mascot.
```
bulldog_teams = Team.objects.filter(mascot='Bulldogs')
```


## Join Query
When a model field references another model, you will probably want to perform a join query that filters by the referenced model. For example, suppose I want to get a list of just the teams from the ACC.
```
acc_teams = Team.objects.filter(conference__conf_name='Atlantic Coast')
```

A useful query might be to get a list of games for 2014, Wk09.
```
# Notice here I'm filtering on data from a foreignkey (week)
games = Game.objects.filter(week__week_year=2014, week__week_num=9)
```

Another useful example, suppose I want to get a list of all the picks for 2014, Wk09, Game 10.
```
# Here I am filtering through a foreignkey, and through a second foreignkey.
picks = Pick.objects.filter(pick_game__week__week_year=2014, pick_game__week__week_num=9, pick_game__game_num=10)
```

As you can see it is pretty simple to create queries that join data from models that are linked by some relationship.
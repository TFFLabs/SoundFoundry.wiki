List of possible events on the system as well as the reaction on the application components.

|Possible events|Code|BackEnd reaction|FrontEnd reaction|
|-------------|-------------|-------------|-------------|
|Add song|SONGADD|Notify added song|Request playlist|
|Votes change|VOTESCHANGE|Notify votes change|Request playlist|
|Song Change|PLAYINGCHANGE|Notify Song change|Skip to next Song|
|Someone joined room|PERSONJOIN|Notify room has changed|request room metadata|
|Someone left room|PERSONLEFT|Notify room has changed|request room metadata|

\* Please note that song removal is not an event since the removal of a song is just a consequence of it ending up without votes.

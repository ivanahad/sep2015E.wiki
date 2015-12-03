With Django, you don't directly use a database: Django models provide an object-oriented abstraction to the actual SQLite database. This page describes those models for each application.

A reminder on data: each data used in a model should represent some real-life piece of information. This is, sadly, not always the case in our code: the current version contains some data link tables (for example, one separate table is used to link a team to a tournament in which they take part). This is because the models have been built using a database-oriented, ORM modeling instead of an object-oriented modeling. Further updates might include a refactoring of the code that would correct this.

For information on database deployment, see [[this page|Django Deployment#Database]].

# Players

* `User`  A player, with his general personal informations.
* `UserRegistration`  The registration of a user for one season, with volatile informations (level, payment, activities...).
* `Pair`  The registration of a team of two players for matches in a season.

# Tournament

* `Tournament`  An individual tournament, with his name, level, season, participants... And several methods to alter or retrieve its state. This object also includes the registered pairs and solo participants.
* `Pool`  A pool of players for the initial part of the tournament, and the winner that will be able to progress.
* `Match`  A match between two teams, with the court used and the score if it has already been played.
* `TournamentNode`  A tree node for the tournament knockoff, since that object can not be stored in a traditional database.

# Courts

* `Court`  A court and the related informations on both the court (address, ground...) and the contact informations of the owner.

# Staff

* `Staff`  A staff member. Stores additional informations besides what's included in Django's default authentification models.
* `Messages`  Messages posted and shared with other staff members.
* `Files`  Files uploaded and shared with other staff members.
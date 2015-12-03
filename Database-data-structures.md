With Django, you don't directly use a database: Django models provide an object-oriented abstraction to the actual SQLite database. This page describes those models for each application.

A reminder on data: each data used in a model should represent some real-life piece of information. This is, sadly, not always the case in our code: the current version contains some data link tables (for example, one separate table is used to link a team to a tournament in which they take part). This is because the models have been built using a database-oriented, ORM modeling instead of an object-oriented modeling. Further updates might include a refactoring of the code that would correct this.

For information on database deployment, see [[this page|Django Deployment#Database]].

# Players

# Tournament

# Courts

# Staff
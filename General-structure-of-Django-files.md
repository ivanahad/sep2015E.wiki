This page will describe the general structures of Django, so that you can know where to find a specific functionality implementation depending on it's purpose.

# Models

## Data models
Each [[application|Website applications division]] contains a file named `models.py`. That file contains the description of the data models used in the database and related to that application.
For example, the file `players/models.py` will describe the `User`, `UserRegistration` and `Pair` models, while the file `tournament/models.py` will describe `Tournament`, `Pool` and `Match`.

Note: a "model" is one class in a `models` file. It can be seen as one table in a database.

## Data objects operations
Some models also contain operations. These methods should depend exclusively on the data. They are simply ways to get some property or make some change that is inherent to the data object (for example, close a tournament), but that require too much computation to directly update the object though its properties.

# Views

The core of most computations, queries and rendering duties in the application is the `views.py` file of an [[application|Website applications division]].
# IDs

This Project has 3 types of IDs:
#### User-ID (int)

* Primary Key for the User database
* is linked to the matchmaking parameters and elo

#### Player-ID (UUID)

* Is used to handel and identify clients internally
* Only used during runtime
* There can be different players with the same User-ID

#### Game-ID (UUID)

* Is used to identify the game during runtime
* Is used as a primary key in the game database
* files name of the game files with all actions 
# Class structure

# Documentation

# Coding conventions
This project follows the [Google-Styleguide](https://google.github.io/styleguide/)
# Server

To host your competition, implement a new game by inheriting from the `IGame` class provided by the `comprl.server.interfaces` module. Once your game is fully implemented, use a configuration file or command-line arguments to start the server with the desired configuration.

```sh
#display all possible command line arguments
python -m comprl.server --h

#run server by providing a config file
python -m comprl.server --config="path/to/config.toml"
```

## `IGame` Interface
## Gymnasium Interface
## Config File

# Client

For implementing a new client, utilize the `comprl.client` package. Here, you can directly instantiate an `Agent` object or inherit from it. The only required implementation is the `get_step()` function, which is called with the corresponding action. Additionally, override other functions to receive and handle data about games being played or handle any errors that may occur. The flexibility provided by COMPRL allows you to tailor the client to your specific needs.

# Examples

## Simple
- `\examples\simple\game.py`
- agents send integers, these are added up, when the sum reaches 10 the game ends
- demonstrates basics of a game and easy for testing
```sh
#run game by providing a config file
python -m comprl.server --config="examples/simple/config.toml"

#run agend
python -m examples.simple.agent
```

## Rock-Paper-Scissors

## Hockey
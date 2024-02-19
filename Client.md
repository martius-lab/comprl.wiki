# Getting Started

For implementing a new client, utilize the `comprl.client` package. Here, you can directly instantiate an Agent object or inherit from it. The only required implementation is the `get_step()` function, which is called with the corresponding action. Additionally, override other functions to receive and handle data about games being played or handle any errors that may occur. The flexibility provided by COMPRL allows you to tailor the client to your specific needs.

# Tutorial
## Setting up connection

To connect to rabbit you will need an instance of an `IModelFactory`. This is the class responsible for managing the connection with the rabbit server. 

It is recommended you use the [implementation](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/ModelFactory.cs) in the core WhiteRabbit library.

## Publishing a message
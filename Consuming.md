## Setting up connection

To connect to rabbit you will need an instance of an `IModelFactory`. This is the class responsible for managing the connection with the rabbit server. 

It is recommended you use the [implementation](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/ModelFactory.cs) in the core WhiteRabbit library.

If using the [WhiteRabbit.Autofac](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Autofac-integration) package this will be registered by default.

## Setting up a consumer

### White Rabbit Consumer

To use the basic [WhiteRabbitConsumer](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/WhiteRabbitConsumer.cs) you need to provide:

* An `IModelFactory` (see above)
* An `IMessageHandler` which will be called for each message received
* The name of the queue to consumer messages from
* An action to take when an error occurs (e.g, log exception, etc)

Once this consumer has been instantiated you just need to call `Start()` to start consuming messages.

The consumer will continue to consume messages until you explicitly call `Dispose()`. Even if the server shutdowns it will continually try to re-connect until it can successfully establish another connection.

An implementation `IMessageHandler` designed to work with a dispatcher is provided as part of the library. You can find more information about its use [here](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Internally-dispatching-messages)

### Consumer Base

There is also a [consumer base class](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/ConsumerBase.cs) which can be used as the foundation for any eventing based consumer. 

It will:

* Manage connection to rabbit server via an `IModelFactory`
* Handle re-connections if disconnected from server
* Allow you to bypass using the `IMessageHandler` if desired


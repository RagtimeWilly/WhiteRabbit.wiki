## Setting up connection

To connect to rabbit you will need an instance of an `IModelFactory`. This is the class responsible for managing the connection with the rabbit server. 

It is recommended you use the [implementation](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/ModelFactory.cs) in the core WhiteRabbit library.

If using the [WhiteRabbit.Autofac](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Autofac-integration) package this will be registered by default.

## Publishing a message

### White Rabbit Publisher

To setup the basic [WhiteRabbitPublisher](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/WhiteRabbitConsumer.cs) you need to provide:

* An `IModelFactory` (see above)
* An `ISerializerFactory` (see [Serialization](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Serialization) for more information)
* The name of the exchange to publish to

To publish a message you need to provide:

* The message
* A routing key (can be omitted if not required)
* A correlation id
* The content type of the message (see [Serialization](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Serialization) for more information)

This will publish your message with the following properties:

```
BasicProperties
{
    ContentType
    CorrelationId
    MessageId     // Randomly generated Guid
    Type          // AssemblyQualifiedName of the message's type
    Expiration    // Defaults to 1 hour
};
```

### Publisher Base

There is also a [publisher base class](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Publishing/PublisherBase.cs) which can be used as the foundation for any publisher. 

It will:

* Handle serialization
* Added basic properties to message (configurable via constructor)
* Publishing message to the rabbit server
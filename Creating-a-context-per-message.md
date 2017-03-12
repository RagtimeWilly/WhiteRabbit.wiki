It can be very useful to have access to a message's properties without having to pass them through every class involved in handling that message. A common use case is accessing the correlation id for a particular message when publishing a related message.

White Rabbit provides the functionality to allow this through the [WhiteRabbit.Autofac](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Autofac-integration) package.

Making use of the Autofac lifetime also has the added benefit that you can register services as `InstancePerLifetimeScope` and Autofac will automatically dispose of the scope when the message processing has completed. 

## Configuring a scoped message handler

To utilize the scoped message handler your consumer class must use an `IMessageHandler` to process messages (e.g, the [WhiteRabbitConsumer](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/WhiteRabbitConsumer.cs) available in the library).

To enable scoping ensure that the `RegisterMessageContextPerLifetimeScope` property on the `WhiteRabbitIoCModule` isn't set to false (will be true by default) when registering the module.

And then you can use the extension methods provided to register a scoped message handling chain:

```
builder
    .RegisterScopedHandlerChain()
    .StartWith<TMessageHandler>();
```

If you are using the default [DispatchingMessageHandler](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/DispatchingMessageHandler.cs) available in the library (see [internally dispatching messages](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Internally-dispatching-messages)) you can simply set the `RegisterDefaultScopedDispatchingHandler` property on the `WhiteRabbitIoCModule` to true when registering the module:

```
builder.RegisterModule(new WhiteRabbitIoCModule
{
    RegisterDefaultScopedDispatchingHandler = true
});
```

The message handler chain will then be automatically registered for you.

You can now inject the `IMessageContext` in any class which will be processing the message and get access to the following properties without having to pass them along with message:

```
string MessageId
string CorrelationId
string Type
string ReplyTo
string ContentType
string ContentEncoding
IDictionary<string, object> Headers
```

For a full working implementation please see the provided [sample application](https://github.com/RagtimeWilly/WhiteRabbit/tree/master/src/WhiteRabbit.SampleApp)
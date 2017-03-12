It is very useful to be able to separate non-functional requirements from the actual logic of handling a particular message. For example, you may want to log how long it takes to process messages without having to alter the actual message handler code.

The easiest way to achieve this is to use the [decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern) to add the additional behaviour without affecting the concrete message handler implementation.

White Rabbit provides the functionality to easily decorate message handlers by creating a message handler chain via the [WhiteRabbit.Autofac](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Autofac-integration) package.

## Creating a message handler chain

To utilize the scoped message handler your consumer class must use an `IMessageHandler` to process messages (e.g, the [WhiteRabbitConsumer](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/WhiteRabbitConsumer.cs) available in the library).

To create a message handler chain each handler in the chain must implement the `IMessageHandler` interface. Also, every handler (aside from the final one) must take an `IMessageHandler` as an argument (so it can pass the message along to the next handler). 

For example, a performance logging handler might look something like this:

```
internal class PerformanceLoggingHandler : IMessageHandler
{
    private readonly IMessageHandler _innerHandler;

    public PerformanceLoggingHandler(IMessageHandler innerHandler)
    {
        _innerHandler = innerHandler;
    }

    public void Handle(BasicDeliverEventArgs args)
    {
        var timer = Stopwatch.StartNew();

        _innerHandler.Handle(args);

        timer.Stop();

        Console.WriteLine($"Finished handling {args.BasicProperties.Type} in {timer.Elapsed}");
    }
}
```

Once you have created all the necessary handlers in the chain you simply need to register them in the order they should be executed:

```
builder
    .RegisterHandlerChain()
    .StartWith<THandlerA>()
    .Then<THandlerB>()
    .Then<THandlerC>
    .Then<TFinalHandler>();
```

If you wish to use of the built in [message context & scoping functionality](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Creating-a-context-per-message) you just need to register as a scoped chain:

```
builder
    .RegisterScopedHandlerChain()
    .StartWith<THandlerA>()
    .Then<THandlerB>()
    .Then<THandlerC>
    .Then<TFinalHandler>();
```

For a full working implementation please see the provided [sample application](https://github.com/RagtimeWilly/WhiteRabbit/tree/master/src/WhiteRabbit.SampleApp)
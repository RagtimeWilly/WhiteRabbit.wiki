A dispatcher can be used to route different message types to different handlers. 

This is very useful when a single queue is processing multiple message types.

## Configuring the dispatcher

There is a [dispatcher base class](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/DispatcherBase.cs) provided in the core White Rabbit library. This will take care of registering all available handlers against their associated type.

It is required that this is extended for the specific type of handler required. Below is an example implementation for an `ICommandHandler`:

```
public class CommandDispatcher : DispatcherBase<ICommandHandler>
{
    public CommandDispatcher(IEnumerable<ICommandHandler> handlers) 
        : base(typeof(ICommandHandler<>), handlers)
    {
    }

    public override void Dispatch<TCommand>(TCommand cmd)
    {
        if (Handlers.ContainsKey(cmd.GetType()))
        {
            dynamic handler = Handlers[cmd.GetType()];

            handler.Handle((dynamic)cmd);
        }
        else
        {
            throw new Exception("No command handler found for command:" + cmd.GetType());
        }
    }
}
```

By leaving this implementation out of the White Rabbit library it ensures that the application layer will never have any dependency on White Rabbit. The dispatcher can be implemented in the infrastructure layer and application level handling logic will remain completely independent.

## Setting up handlers

It is recommended that your handler interface be defined like so:

```
public interface IHandler
{
}

public interface IHandler<in TMsg> : IHandler
{
    void Handle(TMsg cmd);
}
```

The non-generic interface allows multiple handlers to be registered in an IoC container and resolved as an `IEnumerable<THandler>`.

## Dispatching message handler

The library contains an `IMessageHandler` for use specifically with an `IDispatcher`: [`DispatchingMessageHandler`](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Consuming/DispatchingMessageHandler.cs)

This will simply deserialize the provided message and call the provided dispatcher

## Autofac integration

If using the WhiteRabbit.Autofac package you simply need to register your command handlers:

```
builder
    .RegisterHandlersFrom<TCommandHandler>(new [] { "AssemblyName" });
```

Your dispatcher implementation:

```
builder.
    .RegisterType<CommandDispatcher>()
    .As<IDispatcher>();
```

And finally if using the [White Rabbit Consumer](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Configuration) register the dispatching message handler:

```
builder.
    .RegisterType<DispatchingMessageHandler>()
    .As<IMessageHandler>();
```

Then when your consumer starts messages will automatically be routed to the appropriate handler.

For a full working implementation please see the provided [sample application](https://github.com/RagtimeWilly/WhiteRabbit/tree/master/src/WhiteRabbit.SampleApp)
The Autofac package greatly simplifies dependency injection and provides support for [setting up a scoped context per message](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Creating-a-context-per-message) and [chaining message handlers](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Chaining-message-handlers)

## Download the package

`PM> Install-Package WhiteRabbit.Autofac`

## Add Application Settings

The following settings must be added to the app.config for the module to function:

```
WhiteRabbit:HostName
WhiteRabbit:VirtualHost
WhiteRabbit:Port
WhiteRabbit:User         // Can be omitted if not required (e.g. when connecting to localhost)
WhiteRabbit:Password     // Can be omitted if not required (e.g. when connecting to localhost)
```

## Register the module

`builder.RegisterModule<WhiteRabbitIoCModule>();`

The following configuration properties are available on the module:

* `RegisterDefaultSerializerFactory` (defaults to `true`): See [Serialization](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Serialization) for more information.
* `RegisterMessageContextPerLifetimeScope` (defaults to `true`): See [Creating a context per message](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Creating-a-context-per-message) for more information.
* `RegisterMessageContextPerLifetimeScope` (defaults to `false`): See [Chaining message handlers](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Chaining-message-handlers) for more information.

## Additional methods

### Register all command handlers in an assembly:

```
builder
    .RegisterHandlersFrom<TCommandHandler>(new [] { "AssemblyName" });
```

### Register all serializers in an assembly:

```
builder
    .RegisterSerializersFrom(new [] { "WhiteRabbit.Json" });
```

### Setup a message handler chain (See [Chaining message handlers](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Chaining-message-handlers) for more information).

```
_builder
    .RegisterHandlerChain()
    .StartWith<MessageHandlerA>()
    .Then<MessageHandlerB>()
    .Then<MessageHandlerC>();
```

### Setup a scoped message handler chain (See [Chaining message handlers](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Chaining-message-handlers) for more information).

```
_builder
    .RegisterScopedHandlerChain()
    .StartWith<MessageHandlerA>()
    .Then<MessageHandlerB>()
    .Then<MessageHandlerC>();
```
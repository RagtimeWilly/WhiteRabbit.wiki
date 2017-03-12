## Exchanges

You can configure exchanges by creating instances of the [ExchangeConfig](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Config/ExchangeConfig.cs) class with the appropriate arguments.

You can specify the default exchange by using the static factory method: 

`ExchangeConfig.Default`

## Queues

You can configure queues by creating instances of the [QueueConfig](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Config/QueueConfig.cs) class with the appropriate arguments.

The most simple configuration being a direct queue on the default exchange:

`new QueueConfig("queueName");`

But overloads are available for any possible configuration required.

## Topology Bootstrapper

It is recommended that you use an IoC container to register all required exchange and queue configurations. Then at start up resolve an instance of the [TopologyBootstrapper](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Config/TopologyBootstrapper.cs) and call `Init()`. 

This will ensure all necessary rabbit elements are in place when the application starts.

**Example (with Autofac):**

```
private static void RegisterTopologyConfiguration(ContainerBuilder builder)
{
    var exchange = new ExchangeConfig("someExchange", "fanout");

    builder
        .Register(c => exchange)
        .As<ExchangeConfig>();

     builder
        .Register(c => new QueueConfig("queueA"))
        .As<QueueConfig>();

     builder
        .Register(c => new QueueConfig("queueB"))
        .As<QueueConfig>();

     builder
        .RegisterType<TopologyBootstrapper>()
        .AsSelf();
}
```

And in the start-up method resolve bootstrapper and call:

`_topologyBootstrapper.Init();`

_**Note:**_ If using the [WhiteRabbit.Autofac](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Autofac-integration) package the `TopologyBootstrapper` will be registered by default.
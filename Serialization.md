## Configuring serializers

Serializers are configured via an [`ISerializerFactory`](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Interfaces/ISerializerFactory.cs) which determines which serializer to use based on the content type provided.

There is a default [implementation](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/SerializerFactory.cs) provided in the core library. 

If using the [WhiteRabbit.Autofac](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Autofac-integration) package the above implementation will be registered by default unless configured off by setting the `RegisterDefaultSerializerFactory` property to false when registering the [`WhiteRabbitIoCModule`](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit.Autofac/WhiteRabbitIoCModule.cs).

## Available serializer packages

There are currently two serializers available for use with the White Rabbit library

### JSON

`PM> Install-Package WhiteRabbit.Json`

`Content Type = "application/json"`

### Protobuf

`PM> Install-Package WhiteRabbit.Protobuf`

`Content Type = "application/protobuf"`

## Autofac

As stated above the default [`SerializerFactory`](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/SerializerFactory.cs) will be registered by default unless configured off by setting the `RegisterDefaultSerializerFactory` property to false when registering the [`WhiteRabbitIoCModule`](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit.Autofac/WhiteRabbitIoCModule.cs).

There is also  helper method provided to register all available [`ISerializer`](https://github.com/RagtimeWilly/WhiteRabbit/blob/master/src/WhiteRabbit/Interfaces/ISerializer.cs) implementations in a given assembly: 

```
builder
    .RegisterSerializersFrom(new[] { "WhiteRabbit.Json", "WhiteRabbit.Protobuf" });
```
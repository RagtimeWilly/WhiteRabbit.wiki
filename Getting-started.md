## Installing from NuGet

### Core

The core package is WhiteRabbit.

`PM> Install-Package WhiteRabbit`

This provides classes for configuring the application's Rabbit topology as well as consuming and publishing to RabbitMQ.

### Serialization

There are a number of serialization packages available:

`PM> Install-Package WhiteRabbit.Json`

`PM> Install-Package WhiteRabbit.Protobuf`

See [serialization documentation](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Serialization) for more information.

### IoC

There is an Autofac package available which greatly simplifies dependency injection and provides support for [setting up a scoped context per message](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Creating-a-context-per-message) and [chaining message handlers](https://github.com/RagtimeWilly/WhiteRabbit/wiki/Chaining-message-handlers):

`PM> Install-Package WhiteRabbit.Autofac`
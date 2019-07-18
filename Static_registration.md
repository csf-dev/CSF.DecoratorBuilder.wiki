Static registration is the simplest way to register decorated services. It is applicable for services using the decorator pattern which always use the same decorator classes, in the same order.

Registrations related to the building of the decorator 'stack' may be placed alongside other Autofac registrations, using one of the two new extension methods: `RegisterDecoratedService` or `RegisterDecoratedServiceType`. For example:

```csharp
using CSF.DecoratorBuilder;
// var builder = new ContainerBuilder();

builder.RegisterDecoratedService<IServiceType>(
    x =>
   x.UsingInitialImpl<ConcreteService>()
    .ThenWrapWith<ServiceDecorator1>()
    .ThenWrapWith<ServiceDecorator2>()
);
```
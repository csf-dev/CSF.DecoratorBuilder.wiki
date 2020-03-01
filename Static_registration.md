Static registration is the simplest way to register decorated services. It is applicable for services using the decorator pattern which always use the same decorator classes, in the same order.

Registrations related to the building of the decorator 'stack' may be placed alongside other Autofac registrations, using one of the two new extension methods: `RegisterDecoratedService` or `RegisterDecoratedServiceType`.

## Example
```csharp
using CSF.DecoratorBuilder;
// builder is an instance of Autofac's ContainerBuilder.

builder.RegisterDecoratedService<IServiceType>(x =>
    x.UsingInitialImpl<ConcreteService>()
     .ThenWrapWith<ServiceDecorator1>()
     .ThenWrapWith<ServiceDecorator2>()
);
```

This would indicate that when resolving a service of type `IServiceType`, first an instance of `ConcreteService` should be resolved, and passed as a constructor parameter to an instance of `ServiceDecorator1` (which will wrap it) and that shall then itself be passed as a constructor parameter to an instance of `ServiceDecorator2`.

The final result is that when `IServiceType` is resolved it will be:
* An instance of `ServiceDecorator2`
* ... wrapping an instance of `ServiceDecorator1`
* ... wrapping an instance of `ConcreteService`

## Each concrete type must be registered as itself
As stated on [the home page], each concrete implementation must already be registered in Autofac as its own type.

[the home page]: Home#step-3-ensure-your-registrations-are-compatible
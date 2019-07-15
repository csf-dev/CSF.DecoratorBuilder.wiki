## Introduction
This small library presents an enhancement to the way in which [Autofac] can register and resolve services/components which make use of the [decorator pattern].

This library assists by presenting *a fluent interface* to express the 'stack' of decorators and by cutting down on boilerplate code.

It also provides a mechanism to build and get services which use the decorator pattern *without requiring references to Autofac*.

[Autofac]: https://autofac.org/
[decorator pattern]: https://en.wikipedia.org/wiki/Decorator_pattern

## Setup
The decorator builder provides [an Autofac module] to register all of its components. Include the following within your regular dependency injection registrations and you are good to go.

[an Autofac module]: https://autofaccn.readthedocs.io/en/latest/configuration/modules.html

```csharp
// ContainerBuilder builder;
builder.RegisterModule<AutoFac.DecoratorBuilder.DecoratorBuilderModule>();
```

## Usage in your project
The decorator builder presents three main mechanisms of usage:

* Registering services statically
* Registering services dynamically, using Autofac references
* Registering services dynamically, without references to Autofac

Firstly though, *you must register the individual classes which shall be part of the decorator-based service.* The following kind of registration would be suitable:

```csharp
builder.RegisterType<ConcreteService>();
builder.RegisterType<ServiceDecorator1>();
builder.RegisterType<ServiceDecorator2>();
```

If you wish to register any of these classes as interface implementations then be sure to include `.AsSelf()` in the registration.

If you are already bulk-registering types via assembly-scanning then - as long as classes are registered as themselves - then you already have this requirement covered.

### Registering services statically
Static registration is the simplest way to register decorated services. It is applicable for services using the decorator pattern which always use the same decorator classes, in the same order.

Registrations related to the building of the decorator 'stack' may be placed alongside other Autofac registrations, using one of the two new extension methods: `RegisterDecoratedService` or `RegisterDecoratedServiceType`. For example:

```csharp
using CSF.DecoratorBuilder;

builder.RegisterDecoratedService<IServiceType>(
    x =>
   x.UsingInitialImpl<ConcreteService>()
    .ThenWrapWith<ServiceDecorator1>()
    .ThenWrapWith<ServiceDecorator2>()
);
```

### Registering services dynamically with Autofac
The second easiest way to build services using decorators is to write a factory class. This example deals with factories which are created *in a project/assembly which has references to Autofac itself*. The following section deals with factories which have no references to Autofac.

You might want a factory like this if you have some logic which will decide upon the 'shape' of the service which uses decorators. Perhaps you will use some other dependencies to decide upon which decorators are used, or in which order. This is all accomplished by taking a dependency upon the interface `IGetsAutofacDecoratedService`. This is registered for you via `DecoratorBuilderModule` (see **Setup**, above). Here is an example of usage.

```csharp
public class CoffeeMakerFactory
{
  readonly IGetsAutofacDecoratedService serviceProvider;
  readonly ICustomer customer;

  public IMakesCoffee GetCoffeeMaker()
  {
    return serviceProvider.GetDecoratedService<IMakesCoffee>(b => {
      builder = b.UsingInitialImpl<CoffeePot>();
      if(customer.IsVegan) {
        return builder.ThenWrapWith<SoyMilkDecorator>();
      }
      else {
        return builder.ThenWrapWith<CowsMilkDecorator>();
      }
    });
  }

  public CoffeeMakerFactory(IGetsAutofacDecoratedService serviceProvider, ICustomer customer)
  {
    this.serviceProvider = serviceProvider;
    this.customer = customer;
  }
}
```

### Registering services dynamically without Autofac
The last mechanism offered by this library to build decorated services does not require any references to the Autofac libraries. Instead it requires only a reference to the very small **CSF.DecoratorBuilder.Interfaces** NuGet package.

Its usage is almost identical to the example presented above, except that the interface for the service provider is named `IGetsDecoratedService`.

The difference between this and the Autofac version is that the Autofac version permits the passing of [Autofac parameters] to its methods. Doing so, however mandates a reference to Autofac's own assemblies & NuGet package.

The `IGetsDecoratedService` does not permit Autofac parameters on the other hand. The only way to pass parameters is via overloads permitting up to seven typed objects. These are interpreted internally as if they were **typed parameters**, and so you may not pass more than one of the same type (the same limitation as in Autofac itself).

Having a service provider, available without Autofac references, allows a project to push 'strategy selection' logic out of the assemblies where dependency injection registrations are performed. It allows this kind of logic to live alongside unit-testable business logic classes, which do not depend upon complex technologies such as DI.

[Autofac parameters]: https://autofaccn.readthedocs.io/en/latest/resolve/parameters.html
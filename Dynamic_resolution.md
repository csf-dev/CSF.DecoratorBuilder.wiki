Dynamic registration is suitable when the composition of a service (which decorators are used and/or the order in which they are applied) needs to be decided at run-time. Typically developers will write **a factory class** to create instances of the service.

There are two interfaces available; you may create the factory in a project/assembly *which has references to Autofac* or you may create it in a project/assembly *which does not reference Autofac*. The two interfaces have much in common but differ in the breadth of functionality available. Specifically, without references to Autofac, the use of [Autofac parameters] in building the service *is limited to 'typed parameters'*, which may be created via the `TypedParam` class.

The two relevant service interfaces are listed below.  The implementations for both of these are registered via the `DecoratorBuilderModule`, as described in [the setup instructions].  Consuming logic should simply declare the desired interface as a constructor dependency.

* `IGetsAutofacDecoratedService`

    This is found in the NuGet package **CSF.DecoratorBuilder** and requires a reference to the Autofac NuGet package.

* `IGetsDecoratedService`

    This is found in the NuGet package **CSF.DecoratorBuilder.Interfaces** and *does not require* any direct references to Autofac for the purpose of consumption & usage.

[the setup instructions]: Home#step-2-register-the-decorator-builder-module

## Dynamic resolution example
In the code sample below we create a service that makes coffee.  It always uses a base implementation of a 'coffee pot' service but the decorator that is used to add milk is chosen based upon whether a customer is vegan or not.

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

*You may notice that this example uses `IGetsAutofacDecoratedService`*.  It would look virtually identical if it had used `IGetsDecoratedService` instead, though.

## How the two decorated-service factory interfaces differ
The key difference between the two decorated service provider interfaces: `IGetsAutofacDecoratedService` & `IGetsDecoratedService` is that the Autofac version accepts [Autofac parameters] in all of its methods. This brings the full power of the parameter system including typed, named & resolved parameters.

On the other hand the non-Autofac interface *only accepts typed parameters*, via a class named `TypedParam`.  The `TypedParam` class may be used as if it were an Autofac `TypedParameter`; the `TypedParam` instances passed to the factory's methods are internally converted to Autofac `TypedParameter` instances.

### Why use the non-Autofac interface?
Generally-speaking, it is a bad idea for your entire solution to depend upon Autofac (or any specific DI framework, for that matter). You will want the bulk of your domain/business logic to be free from references to third-party technologies. It is normal to *keep DI registrations in a specialised separate project/assembly* to the rest of your application logic.

The non-Autofac interface allows you to treat logic such as the building of a service (by choosing the implementation types involved) as domain/business logic.  Where there is non-trivial logic involved in deciding which decorators and/or the order in which they should be nested, this could be helpful.

[Autofac parameters]: https://autofaccn.readthedocs.io/en/latest/resolve/parameters.html
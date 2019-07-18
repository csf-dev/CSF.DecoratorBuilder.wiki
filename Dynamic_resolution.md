Dynamic registration is suitable when the 'shape' of a service (which decorators are used and/or the order in which they are applied) needs to be decided at run-time. Typically developers will write a **factory class** to create instances of the service.

There are two options available; you may create the factory in a project/assembly *which has references to Autofac* or you may create it in a project/assembly *which does not reference Autofac*. The two options have much in common but differ in the breadth of functionality available. Specifically, without references to Autofac, passing [Autofac parameters] to these services is limited to 'typed parameters'.

The two relevant service interfaces are:

* `IGetsAutofacDecoratedService`
    * Found in the NuGet package **CSF.DecoratorBuilder**
* `IGetsDecoratedService`
    * Found in the NuGet package **CSF.DecoratorBuilder.Interfaces**

Both of these are registered with Autofac via the `DecoratorBuilderModule`, as described in **[Setup](Home#Setup)**

## Example: Creating a dynamic service
See the code sample below; this creates a service which makes coffee, using a base implementation of a 'coffee pot' service but then choosing an appropriate decorator implementation based upon whether a customer is vegan or not.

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

This example uses `IGetsAutofacDecoratedService` but it would still work just fine if that service were replaced with `IGetsDecoratedService`.

## How `IGetsDecoratedService` differs from the Autofac version
The key difference between the two decorated service provider interfaces is that the Autofac version accepts [Autofac parameters] in all of its methods. This brings the full power of the parameter system including typed, named and positional parameters.

On the other hand the non-Autofac version only accepts up to seven 'parameter objects' which are always interpreted as if they were typed parameters. In this case, generic type inference is used to determine their type.

### Why use the non-Autofac provider?
Generally-speaking, it is a bad idea for your entire solution to depend upon Autofac (or any specific DI framework). You will want the bulk of your domain/business logic to be free from references to third-party technologies. It is normal to keep DI registration logic in a specialised project/assembly containing only registrations and no regular app logic.

The non-Autofac service provider allows you to treat logic such as the building of a service (by choosing the implementation types involved) as domain/business logic, and to push this outside of your DI registration assembly.

[Autofac parameters]: https://autofaccn.readthedocs.io/en/latest/resolve/parameters.html
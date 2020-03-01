## Introduction
The packages in this repository present an enhancement to the way in which developers using [Autofac] can register and resolve services/components which make use of the [decorator pattern]. Using these libraries, the registration and resolution of these services can be *clearer* and *more easily customizable* then using Autofac alone.

*Because the [chain of responsibility pattern] is structurally the same as decorator*, these packages may also be used for services which are based upon chain of responsibility.  The usage and syntax is identical.

## What's in the packages?
Consumers of these packages can expect to find **a decorated-service factory** which presents *a fluent interface* for the building of services.  The builder allows the developer to specify the full 'stack' of concrete implementations which will be used to compose the final service.  Additionally, for times when the makeup of the stack is known at development time, **an extension method** is available for the Autofac `ContainerBuilder` to register/build services directly from your registrations.  These mechanisms involve *very little boilerplate code* and allow developers to focus on how the decorator-based service is composed and how implementations are nested.

[Autofac]: https://autofac.org/
[decorator pattern]: https://en.wikipedia.org/wiki/Decorator_pattern
[chain of responsibility pattern]: https://en.wikipedia.org/wiki/Chain-of-responsibility_pattern

## Getting started
### Step 1: Install the NuGet package(s)
Install the NuGet package **CSF.DecoratorBuilder** to the project(s) which contain your Autofac dependency injection registrations/Modules.  *Do not install this package to any projects which do not themselves reference Autofac.*

If you want to [use the decorator-builder from projects *which do not reference Autofac themselves*], then install the package **CSF.DecoratorBuilder.Interfaces** to these projects.  The interfaces package is *very small* & has *no dependency-upon or reference-to Autofac.*  Manually-installing the interfaces package is purely **optional**; only install it if you want it.

[use the decorator-builder from projects *which do not reference Autofac themselves*]: Dynamic_registration

### Step 2: Register the decorator builder module
Decorator builder provides [an Autofac module] to register its own components & services. Include the following within your application's dependency injection registrations and you are good to go.

[an Autofac module]: https://autofaccn.readthedocs.io/en/latest/configuration/modules.html

```csharp
// builder is an instance of Autofac's ContainerBuilder.
builder.RegisterModule<AutoFac.DecoratorBuilder.DecoratorBuilderModule>();
```

### Step 3: Ensure your registrations are compatible
The architecture of the decorator builder makes some assumptions about the organisation and style of your Autofac registrations.  The most important is that every concrete implementation class used in a decorated service must be registered **as itself**; they may also be registered as any number of additional types (this is unimportant to the decorator builder).

Here are some examples:

```csharp
// These registrations are compatible, they can be used in decorated services just fine
// builder is an instance of Autofac's ContainerBuilder.
builder.RegisterAssemblyTypes(someAssembly)
    .AsSelf()
    .AsImplementedInterfaces();
builder.RegisterType<MyService>()
    .AsSelf()
    .As<IMyServiceInterface>();
// This is OK, because no .AsXyz() has been added
builder.RegisterType<MyService>();

// These registrations would be problematic.  They don't register the implementation
// as its own concrete type, making it impossible to resolve it that way.
// You would need to alter them to include .AsSelf()
builder.RegisterAssemblyTypes(someAssembly)
    .AsImplementedInterfaces();
builder.RegisterType<MyService>()
    .As<IMyServiceInterface>();
```

### Step 4: Resolve some services!
This package presents two main modes of use

* **[Registering decorated services statically]**

    This is *the simplest way* to set-up services which use the decorator pattern.  An extension method for `ContainerBuilder` allows specifying how services are to be composed directly from within an Autofac registration. such as in [your own custom Module classes].
* **[Resolving decorated services dynamically]**

    When the composition of the implementations which create a service needs to decided at run-time, developers may write logic which consumes *a decorator-based-service factory*.  This exposes the same fluent API as above, but allows the logic to be removed from the registration code.  There are two parallel versions of this factory.
    * One is declared in the **CSF.DecoratorBuilder** NuGet package which requires a reference to Autofac.
    * The other is declared within the **CSF.DecoratorBuilder.Interfaces** package which may be consumed without a reference to Autofac itself.
    
To dynamically resolve services, use the first factory for a more powerful API, including full usage of [Autofac Parameters], at the cost of needing to keep the service-creation logic inside of an assembly which references Autofac.  Use the second factory if you prefer to keep the service-composition logic in an assembly which does not directly reference Autofac, at the cost of a less powerful API.

[Registering decorated services statically]: Static_registration
[your own custom Module classes]: https://autofaccn.readthedocs.io/en/latest/configuration/modules.html
[Resolving decorated services dynamically]: Dynamic_resolution
[Autofac Parameters]: https://autofaccn.readthedocs.io/en/latest/register/parameters.html

## A note on compatibility
The two NuGet packages from this repository are multi-targeted to the following environments/runtimes:

* `net45`
* `net461`
* `netstandard1.1`
* `netstandard2.0`
* `netstandard2.1`

The packages work with (and are routinely tested with) both **Autofac 4.x** and **Autofac 5.x**.  Please note that *Autofac version 5.0.0 and higher does not support* either of `net45` or `netstandard1.1`.  Although the packages from this repository support all of the environments above, to use either `net45` or `netstandard1.1` you will need to stick with Autofac version 4.x.
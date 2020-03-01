## Introduction
The packages in this repository present an enhancement to the way in which developers using [Autofac] can register and resolve services/components which make use of the [decorator pattern]. Using these libraries, the registration and resolution of these services can be *clearer*, and more *easily customizable* then when using Autofac alone.

The main content of these packages are interfaces which present *a fluent interface* for a builder, allowing the developer to clearly express the complete 'stack' of implementations which make up a single service interface. This is accomplished with very little boilerplate code.

Also - in the **CSF.DecoratorBuilder.Interfaces** package - is a mechanism to build and get services which use the decorator pattern *without requiring a reference to Autofac itself*.

[Autofac]: https://autofac.org/
[decorator pattern]: https://en.wikipedia.org/wiki/Decorator_pattern

## Setup
### Install the NuGet package(s)
Install the NuGet package **CSF.DecoratorBuilder** to the project(s) which contain your Autofac dependency injection registrations/Modules.

Optionally, if your wish to use [dynamic decorator creation] from projects which do not reference Autofac themselves, then install the package **CSF.DecoratorBuilder.Interfaces** to these. *The interfaces package is very small, it contains only three interfaces and no concrete logic. It also has no dependency-upon or reference-to Autofac.*

[dynamic decorator creation]: Dynamic_registration

### Register the decorator builder module
Decorator builder provides [an Autofac module] to register all of its components. Include the following within your regular dependency injection registrations and you are good to go.

[an Autofac module]: https://autofaccn.readthedocs.io/en/latest/configuration/modules.html

```csharp
// ContainerBuilder builder;
builder.RegisterModule<AutoFac.DecoratorBuilder.DecoratorBuilderModule>();
```

## Usage in your project
Firstly, ensure that all of the implementations of your services, including decorator classes are *registered as their own class types*.  This means that, in your registrations, if you are using either `.As<T>()` or `.AsImplementedInterfaces()` then be sure to add `.AsSelf()` to these registrations.

### [Registering decorated services statically]
The simplest way to get services which use the decorator pattern. The way in which the service is built from decorators is configured within the Autofac registration itself.

[Registering decorated services statically]: Static_registration

### [Resolving decorated services dynamically]
Used when the makeup of a service, including the 'shape' of its decorators needs to be decided at run-time.

[Resolving decorated services dynamically]: Dynamic_resolution

### How the decorator builder works
Every service which uses the decorator pattern is based upon a **service type**, almost always an interface.

The service always begins with an **initial implementation**. This is a normal concrete class which implements the service type.

Then, the service may have one or more **decorator classes**. Each of these takes an instance of the service type in its constructor as a dependency but derives from the service type itself.

This creates a 'Russian doll'-like structure. Each decorator wraps an instance of the service, adding functionality, but is itself a candidate for being wrapped.
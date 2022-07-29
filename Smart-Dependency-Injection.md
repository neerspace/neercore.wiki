Required packages:

- [NeerCore.DependencyInjection](https://www.nuget.org/packages/NeerCore.DependencyInjection)

-------------------------

### [`AddServicesFromAssembly()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.DependencyInjection/Extensions/ServiceCollectionExtensions.cs)

Automatically adds to the `services` dependency container all services marked with `InjectableAttribute`
from the single assembly you specify.

```c#
var services = new ServiceCollection();
services.AddServicesFromAssembly(typeof(Program).Assembly);
```

-------------------------

### [`AddServicesFromAssemblies()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.DependencyInjection/Extensions/ServiceCollectionExtensions.cs)

Automatically adds to the `services` dependency container all services marked with `InjectableAttribute`
from the assemblies you specify.

```c#
var services = new ServiceCollection();
services.AddServicesFromAssemblies(new [] { typeof(Program).Assembly });
```

-------------------------

### [`AddAllServices()`](https://github.com/jurilents/NeerCore/blob/d17b71aa667f090ec02cce3fb795df796ecbf904/src/NeerCore.DependencyInjection/Extensions/ServiceCollectionExtensions.cs#L23)

Automatically adds to the `services` dependency container all services marked with `InjectableAttribute`
from the __assembly__ from which this method will be called.

-------------------------

Your service
```c#
/* MyService.cs */
using NeerCore.DependencyInjection;

[Injectable]
public class MyService { }
```

Using DI in console app
```c#
/* Program.cs */
using NeerCore.DependencyInjection.Extensions;

var services = new ServiceCollection();
services.AddAllServices(options =>
{
    // Configure global params here (optionally)
    options.DefaultLifetime = ServiceLifetime.Singleton;
});
var serviceProvider = services.BuildServiceProvider();
var commandManager = serviceProvider.GetRequiredService<MyService>();
```

Using DI in ASP.NET 6 app
```c#
/* Program.cs */
using NeerCore.DependencyInjection.Extensions;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddAllServices();
```
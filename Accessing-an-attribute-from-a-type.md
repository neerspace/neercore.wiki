Required packages:

- [NeerCore.DependencyInjection](https://www.nuget.org/packages/NeerCore.DependencyInjection)

-------------------------

### [`type.GetAttribute<TAttribute>()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.DependencyInjection/Extensions/TypeExtensions.cs)

Looks for an attribute on a type, or returns __null__ if the attribute is not found.


```c#
/* MyClass.cs */
[Sample]
class MyClass { }
```

```c#
/* Program.cs */
using NeerCore.DependencyInjection.Extensions;

SampleAttribute attr = typeof(MyClass).GetAttribute<SampleAttribute>();
```

-------------------------

### [`services.GetRequiredAttribute<TAttribute>()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.DependencyInjection/Extensions/TypeExtensions.cs)

Looks for an attribute on a type, or throws `System.TypeLoadException` if the attribute is not found.

```c#
/* Program.cs */
using System;
using NeerCore.DependencyInjection.Extensions;

try
{
    SampleAttribute attr = typeof(MyClass).GetRequiredAttribute<SampleAttribute>();
}
catch (TypeLoadException)
{
    Console.WriteLine("Attribute not found.");
}
```

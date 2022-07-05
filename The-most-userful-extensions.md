# Enumerable Sequence Extensions

Required packages:

- [NeerCore](https://www.nuget.org/packages/NeerCore)

Namespace:
- `NeerCore.Extensions`

-------------------------

### [`FirstOr404<TSource>()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Extensions/EnumerableExtensions.cs)

Returns the first element of a sequence, or throws a
[`NotFoundException`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Exceptions/NotFoundException.cs) if the sequence contains no elements.

Simple usage
```c#
using NeerCore.Extensions;

int[] collection = { 1, 23, 133, 42 };
Console.WriteLine(collection.FirstOr404());
//> 1

collection = new int[0];
Console.WriteLine(collection.FirstOr404());
//> NotFoundException!!!
```

With lambda
```c#
using NeerCore.Extensions;

int[] collection = { 1, 23, 133, 42 };
Console.WriteLine(collection.FirstOr404(x => x > 100));
//> 133

Console.WriteLine(collection.FirstOr404(x => x > 1000));
//> NotFoundException!!!
```

-------------------------

# String Extensions

Required packages:

- [NeerCore](https://www.nuget.org/packages/NeerCore)

Namespace:
- `NeerCore.Extensions`

-------------------------

### [`CamelCaseToWords()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Extensions/StringExtensions.cs)

Converts 'MyExampleString' to 'My example string'.

Usage
```c#
using NeerCore.Extensions;

var src = "CamelCaseToWords";
Console.WriteLine(src.CamelCaseToWords());
//> Camel case to words
```

-------------------------

### [`ToSnakeCase()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Extensions/StringExtensions.cs)

Converts 'MyExampleString' to 'my_example_string'.

Usage
```c#
using NeerCore.Extensions;

var src = "ToSnakeCase";
Console.WriteLine(src.ToSnakeCase());
//> to_snake_case
```

-------------------------

### [`IsNullOrEmpty()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Extensions/StringExtensions.cs)

Wrapper for built-in method `System.String.IsNullOrEmpty` with sugar syntax.</b>

Indicates whether the specified string is null or an empty string ("").

Returns __true__ if the value parameter is null or an empty string (""); otherwise, __false__.

Usage
```c#
Console.WriteLine("hello".IsNullOrEmpty());
//> false

Console.WriteLine("".IsNullOrEmpty());
//> true
```

-------------------------

### [`IsNullOrWhiteSpace()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Extensions/StringExtensions.cs)

<b>Wrapper for built-in method `System.String.IsNullOrWhiteSpace`.</b>

Indicates whether the specified string is null, white space (" ") or an empty string ("").

Returns __true__ if the value parameter is null or Empty, or if value consists exclusively of white-space characters.

Usage
```c#
Console.WriteLine("hello".IsNullOrWhiteSpace());
//> false

Console.WriteLine("   ".IsNullOrWhiteSpace());
//> true
```

-------------------------

# Enum Extensions

Required packages:

- [NeerCore](https://www.nuget.org/packages/NeerCore)

Namespace:
- `NeerCore.Extensions`
-------------------------

### [`GetDisplayName<TEnum>()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Extensions/EnumExtensions.cs)

Converts enum to string by `EnumMemberAttribute` attribute value or returns default `ToString()` if attribute is not provided.

```c#
/* MyEnum.cs */
using System.Runtime.Serialization;

public enum MyEnum
{
    [EnumMember(Value = "It is an apple")] Apple,
    Banana
}
```

Usage
```c#
MyEnum me = MyEnum.Apple;
Console.WriteLine(me.GetDisplayName());
//> It is an apple

me = MyEnum.Banana;
Console.WriteLine(me.GetDisplayName());
//> Banana
```

### [`GetRequiredDisplayName<TEnum>()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Extensions/EnumExtensions.cs)

Converts enum to string by `EnumMemberAttribute` attribute value.

Use this method with care, because if the attribute is not specified, an error will be thrown.
If you are sure that everything is OK, then you can use it, and if not, then it is better to
look at the safe `GetDisplayName<TEnum>()` method.

Usage
```c#
MyEnum me = MyEnum.Apple;
Console.WriteLine(me.GetRequiredDisplayName());
//> It is an apple

me = MyEnum.Banana;
Console.WriteLine(me.GetRequiredDisplayName());
//> NullReferenceException!!!
```

-------------------------

# Type Extensions

Required packages:

- [NeerCore.DependencyInjection](https://www.nuget.org/packages/NeerCore.DependencyInjection)

Namespace:
- `NeerCore.DependencyInjection.Extensions`

-------------------------

### [`GetAttribute<TAttribute>()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.DependencyInjection/Extensions/TypeExtensions.cs)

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

### [`GetRequiredAttribute<TAttribute>()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.DependencyInjection/Extensions/TypeExtensions.cs)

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

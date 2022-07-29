
Required packages:

- [NeerCore.Api](https://www.nuget.org/packages/NeerCore.Api)

Namespace:
- `NeerCore.Api`

------------------

### [`KebabCaseNamingConvention`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.Api/KebabCaseNamingConvention.cs)

Configures ASP.NET Core controllers to use kebab case naming by default.

#### `Use(MvcOptions)`

Used to convert ControllerClassNames to kebab-case-style routes if you don't need another MVC options to configure.


Example
```c#
builder.Services.AddControllers(KebabCaseNamingConvention.Use)
```


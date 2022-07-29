
Required packages:

- [NeerCore.Api](https://www.nuget.org/packages/NeerCore.Api)

Namespace:
- `NeerCore.Api.Extensions`

------------------

### [`AddFactoryMiddlewares(ServiceLifetime?)`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.Api/Extensions/ApiExtensions.cs)

Adds all factory style middlewares that implements `Microsoft.AspNetCore.Http.IMiddleware` interface.

Example

```c#
builder.Services.AddFactoryMiddlewares();
```
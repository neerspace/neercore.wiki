
Required packages:

- [NeerCore.Api](https://www.nuget.org/packages/NeerCore.Api)

Namespace:

- `NeerCore.Api.Extensions`

------------------

### [`AddCustomApiVersioning(IApiVersionReader?)`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.Api/Extensions/ApiExtensions.cs)

Adds service API versioning to the specified services collection.

Read more about ASP.NET API Versioning in [official docs](https://github.com/dotnet/aspnet-api-versioning).

Default configuration:

- Version group name format: `'1.0'`.
- Assumes a default version when a client does does not provide a service API version.
- Requires the API version parameter in route templates.
- Using version `1.0` by default (in route it looks like `/api/v1/users`).


Example
```c#
builder.Services.AddCustomApiVersioning();
```

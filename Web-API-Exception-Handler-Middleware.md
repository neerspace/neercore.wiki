
Required packages:

- [NeerCore.Api](https://www.nuget.org/packages/NeerCore.Api)

Namespace:
- `NeerCore.Api.Extensions`
- `NeerCore.Api.Defaults.Middleware`

------------------

### [`UseCustomExceptionHandler()`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.Api/Extensions/MiddlewareExtensions.cs)

Option to add the [`ExceptionHandlerMiddleware`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.Api/Defaults/Middleware/ExceptionHandlerMiddleware.cs) to the application's request pipeline.

------------------

### [`ExceptionHandlerMiddleware`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore.Api/Defaults/Middleware/ExceptionHandlerMiddleware.cs)

Default `NeerCore` exception handling middleware to handle a `HttpException` with
custom formatted error messages and default `500` exception with fine view otherwise.


Example

```c#
builder.Services.AddFactoryMiddlewares();
```
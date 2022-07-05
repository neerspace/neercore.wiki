
Required packages:

- [NeerCore](https://www.nuget.org/packages/NeerCore)

Namespace:
- `NeerCore.Exceptions`

------------------

### [`HttpException`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Exceptions/HttpException.cs)

The base exception that represents an HTTP error.

------------------

### [`ForbidException`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Exceptions/ForbidException.cs)

The exception represents an HTTP error with status <b>403</b>. \
__Forbidden__ <i>(or user has no required permissions to access the resource).</i>

```c#
throw new ForbidException("You have no permissions to access the resource.");
```

------------------

### [`InternalServerException`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Exceptions/InternalServerException.cs)

The exception represents an HTTP error with status <b>500</b>. <br/> \
<i>Internal server error (or somethings goes wrong with your server).</i>

```c#
throw new InternalServerException("Oh I'm a server and I'm not okay...");
```

------------------

### [`NotFoundException`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Exceptions/NotFoundException.cs)

The exception represents an HTTP error with status <b>500</b>. <br/> \
<i>Internal server error (or somethings goes wrong with your server).</i>

```c#
throw new NotFoundException("No data found for 'fat cats'.");
```

------------------

### [`UnauthorizedException`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Exceptions/UnauthorizedException.cs)

The exception represents an HTTP error with status <b>401</b>. \
__Unauthorized__ <i>(or your resource requires an authorized user).</i>

```c#
throw new UnauthorizedException("User is not authorized.");
```

------------------

### [`ValidationFailedException`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Exceptions/ValidationFailedException.cs)

The exception represents an HTTP error with status <b>400</b>. \
<i>Bad request (or data not valid).</i>

```c#
throw new ValidationFailedException(
	field: nameof(user.Email),
	message: "Email is invalid.");
```

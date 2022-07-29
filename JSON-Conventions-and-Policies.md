Required packages:

- [NeerCore](https://www.nuget.org/packages/NeerCore)

Namespace:
- `NeerCore.Json`

------------------

### [`JsonConventions`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Json/JsonConventions.cs)

Provides `System.Text.Json` custom options presets.

#### `CamelCase`

`System.Text.Json` camelCase naming policy.

#### `SnakeCase`

`System.Text.Json` snake_case naming policy.

#### `ExtendedScheme`

`System.Text.Json` allows JSON5 syntax features (trailing commas and comments).

------------------

### [`SnakeCaseNamingPolicy`](https://github.com/jurilents/NeerCore/blob/master/src/NeerCore/Json/Policies/SnakeCaseNamingPolicy.cs)

A snake_case naming policy for `System.Text.Json`. Used to serialise objects to JSON with field names in snake_case style.


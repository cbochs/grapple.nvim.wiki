# Tag Scope

## Usage

### `grapple.scope#resolver`

**API**: `require("grapple.scope").resolver(scope_function, opts)`

**`scope_function`**: [`Grapple.ScopeFunction`]()

**`opts`**: [`Grapple.ScopeOptions`]()

* **`key`**: `string`
* **`cache`**: `boolean` | `string` | `string[]` (optional, default: `true`)

**Example**

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { key = "my key", cache = "DirChanged" })
```

### `grapple.scope#root`

### `grapple.scope#fallback`

### `grapple.scope#invalidate`

## More Examples

```lua
require("grapple.scope").fallback(
    require("grapple.scope").resolvers.lsp,
    require("grapple.scope").root(".git"),
    require("grapple.scope").resolvers.static
)
```

### Caching - never invalidate scope path

Pass `cache = true` (default) to never reset the scope path once it has been resolved once.

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = true })
```

### Caching - never cache scope path

Pass `cache = false` to never cache the scope path.

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = false })
```

### Caching - invalidate using autocommand

Pass `cache = {event}` or `cache = { {event}, ... }` to invalidate the cached scope path when one or more autocommand events are triggered.

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = "DirChanged" })
```

### Caching - invalidate using resolver key

Pass in `key = {key}` to allow for manually invalidating the cache for a scope path.

```lua
local resolver = require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { key = "my_resolver" })

-- Invalidate using the resolver's key name
require("grapple.scope").invalidate("my_resolver")

-- Invalidate using the resolver's key
require("grapple.scope").invalidate(resolver.key)
```


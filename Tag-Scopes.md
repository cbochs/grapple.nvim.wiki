# Tag Scope

## More Examples

### Cache scope path indefinitely
Pass `cache = true` (default) to never reset the scope path once it has been resolved once.

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = true })
```

### Never cache scope path

Pass `cache = false` to never cache the scope path.

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = false })
```

### invalidate cache using autocommand

Pass `cache = {event}` or `cache = { {event}, ... }` to invalidate the cached scope path when one or more autocommand events are triggered.

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = "DirChanged" })
```

### invalidate cache using a resolver's key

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


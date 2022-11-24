# Tag Scope

## Examples

### Never invalidate cache for scope path

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = true })
```

### Never cache for scope path

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = false })
```

### Invalidate cache for scope path on `DirChanged`

```lua
require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { cache = "DirChanged" })
```

### Explicitly invalidate cache for scope path

```lua
local resolver = require("grapple.scope").resolver(function()
    return vim.fn.getcwd()
end, { key = "my_resolver" })

-- Invalidate using the resolver's key name
require("grapple.scope").invalidate("my_resolver")

-- Invalidate using the resolver's key
require("grapple.scope").invalidate(resolver.key)
```

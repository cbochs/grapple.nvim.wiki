# Examples

## Tag all files in a directory

```lua
---@param string
local function tag_dir(dir_path)
    dir_path = vim.fs.normalize(dir_path)

    for file_name, _ in vim.fs.dir(dir_path) do
        local file_path = vim.fs.normalize(dir_path .. "/" .. file_name)
        if vim.fn.isdirectory(file_path) == 0 then
            require("grapple").tag({ file_path = file_path })
        end
    end
end
```

**Usage**

```lua
tag_dir("$HOME")
```

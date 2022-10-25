# Lualine Grapple Status

A simple lualine component to show the "mark" status of the current buffer.

_Inactive_

<img width="278" alt="Screen Shot 2022-10-25 at 08 21 27" src="https://user-images.githubusercontent.com/2467016/197799543-c099976e-4bb6-4624-8ccd-c8e0badf3b7d.png">

_Active_

<img width="279" alt="Screen Shot 2022-10-25 at 08 21 10" src="https://user-images.githubusercontent.com/2467016/197799570-36fd03d7-bc36-4b11-b19b-338c5e760d96.png">

_Component_
```lua
local grapple_status = function()
    local inactive_hl_group = "{your_inactive_colour}"
    local active_hl_group = "{your_active_colour}"

    local marks = require("grapple.marks")
    local config = require("grapple.config")

    local hl_group = inactive_hl_group
    local text  = "[U]"

    local mark_key = marks.find_key(config.project_root, { buffer = 0 })
    if mark_key ~= nil then
        hl_group = active_hl_group
        text  = "[" .. string.sub(tostring(mark_key), 1, 1) .. "]"
    end

    return "%#" .. hl_group .. "#" .. text .. "%*"
end
```

_Usage_
```lua
require("lualine").setup({
    sections = {
        lualine_b = { grapple_status }
    }
})
```
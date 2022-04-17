Some example mappings in Lua.

## Using `vim.keymap.set()`

Mapping with `vim.keymap.set()` (Neovim **0.7+**) is a recommended way, especially if you don't need to call `setup()` for a different reason.

```lua
local function jump_next()
    return require('snippy').can_jump(1) and '<Plug>(snippy-next)' or '<Tab>'
end

local function jump_prev()
    return require('snippy').can_jump(-1) and '<Plug>(snippy-previous)' or '<S-Tab>'
end

local function expand_or_advance()
    return require('snippy').can_expand() and '<Plug>(snippy-expand)' or jump_next()
end

vim.keymap.set('i', '<Tab>', expand_or_advance, { expr = true, remap = true })
vim.keymap.set('s', '<Tab>', jump_next, { expr = true, remap = true })
vim.keymap.set({ 'i', 's' }, '<S-Tab>', jump_prev, { expr = true, remap = true })
vim.keymap.set('x', '<Tab>', '<Plug>(snippy-cut-text)', { remap = true })
vim.keymap.set('n', 'g<Tab>', '<Plug>(snippy-cut-text)', { remap = true })
```

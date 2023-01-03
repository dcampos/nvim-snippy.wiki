It is possible to load nvim-snippy lazily with lazy.nvim. The config below
loads Snippy based on keybindings, filetypes and commands. If you use different mappings,
change the keys parameter accordingly.

```lua
{
    'dcampos/nvim-snippy',
    dev = false,
    enabled = true,
    keys = {
        { '<Tab>', mode = { 'i', 'x' } },
        { 'g<Tab>' },
    },
    ft = { 'snippet', 'snippets' },
    cmd = { 'SnippyEdit', 'SnippyReload' },
    config = {
        -- Your config params go here...
    }
}
```

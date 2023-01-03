It is possible to load nvim-snippy lazily with [lazy.nvim](https://github.com/folke/lazy.nvim). The config below
loads Snippy based on keybindings, filetypes and commands. If you use different mappings,
change the keys parameter accordingly.

```lua
{
    'dcampos/nvim-snippy',
    keys = {
        { '<Tab>', mode = { 'i', 'x' } },
        { 'g<Tab>' },
    },
    ft = { 'snippet', 'snippets' },
    cmd = { 'SnippyEdit', 'SnippyReload' },
    config = {
        -- Your config params go here...
        -- Snippy doesn't require any configuration by default,
        -- so you can remove the `config = {}` part entirely.
    }
}
```

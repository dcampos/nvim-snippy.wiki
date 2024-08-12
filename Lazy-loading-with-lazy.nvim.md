It is possible to load nvim-snippy lazily with [lazy.nvim](https://github.com/folke/lazy.nvim). The config below
loads Snippy based on keybindings, filetypes and commands. If you use different mappings,
change the keys parameter accordingly.

```lua
{
    'dcampos/nvim-snippy',
    keys = {
        { '<Tab>', mode = { 'i', 'x' } },
        'g<Tab>',
    },
    ft = 'snippets',
    cmd = { 'SnippyEdit', 'SnippyReload' },
    opts = {
        -- Put your `setup()` parameters here if needed.
        -- Snippy doesn't require any configuration or setup by default,
        -- so you can remove this `opts = {}` part entirely.
    }
}
```

Note that lazy loading Snippy shouldn't normally be necessary, as it already tries to lazily load itself as much as possible.


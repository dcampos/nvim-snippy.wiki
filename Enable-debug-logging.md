Snippy can use `plenary.log` as an optional dependency for logging. To enable it, change the `logging` config parameter:

```lua
require('snippy').setup({
    -- ...
    logging = {
        enabled = true,
        level = 'trace', -- default is debug
    }
})
```

Remember to install [plenary.nvim](https://github.com/nvim-lua/plenary.nvim) before you enable logging. With lazy.nvim, it may be lazy loaded:

```lua
    {
        'nvim-lua/plenary.nvim',
        lazy = true,
    },
```

The log is saved to `$XDG_CACHE_HOME/nvim/snippy.log` (on Linux, normally `~/.cache/nvim/snippy.log`).
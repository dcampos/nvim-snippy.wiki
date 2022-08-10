Although Snippy doesn't support loading VSCode-like snippets, it's possible to
use
[snippet-converter.nvim](https://github.com/smjonas/snippet-converter.nvim/) to
convert them automatically to the SnipMate format. Below is an example
configuration for SnippetConverter that does just that:

```lua
local template = {
    sources = {
        vscode = {
            './friendly-snippets/snippets/'
        }
    },
    output = {
        snipmate = {
            vim.fn.stdpath('data') .. '/site/snippets',
        }
    }
}

require('snippet_converter').setup({
    templates = { template, }
})
```

Please refer to their docs for more info on the configuration options.
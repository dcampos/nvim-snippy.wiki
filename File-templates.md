```lua

local function list_templates()
    local ft = vim.bo.ft
    if not ft or ft == '' then
        return {}
    end
    local templates = {}
    for _, expr in ipairs({
        'templates/' .. ft .. '.snippet',
        'templates/' .. ft .. '/*.snippet'
    }) do
        vim.list_extend(templates, vim.fn.globpath(vim.o.rtp, expr, false, true))
    end
    return templates
end

local function expand_template(tpl_file)
    local file = io.open(tpl_file)
    local text = file:read('*a')
    text = text:gsub('\n$', '')
    local body = vim.split(text, '\n')
    local snip = {
        kind = 'snipmate',
        prefix = '',
        description = '',
        body = body
    }
    local ok, snippy = pcall(require, 'snippy')
    if not ok then return end
    return snippy.expand_snippet(snip, '')
end

local function highlighter(value)
    local _, to = value:find('*]')
    return {
        { 1, to + 1, 'Question' },
        { to + 1, #value + 1, 'String' }
    }
end

local function expand()
    local templates = list_templates()
    if #templates == 0 then
        return
    elseif #templates == 1 then
        expand_template(templates[1])
    else
        -- show menu
         vim.ui.select(templates, {
             prompt = 'Select template to expand:',
         }, function(selected)
            expand_template(selected)
         end)
    end
end

return {
    expand = expand
}
```
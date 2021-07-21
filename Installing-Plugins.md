## Core plugins
LunarVim comes bundled with a small set of default plugins.  To enable a plugin, add an entry for it in your personal configuration file.
```lua
-- Master branch  ~/.config/nvim/lv-config.lua
-- Rolling branch ~/.config/lvim/lv-config.lua
O.plugin.galaxyline.active = true
```

The following is a list of available plugins.  Some plugins may require you to set your own keybindings.  Check the GitHub project page for each plugin to learn exactly what configuration options are available.  The built-in plugins are defined in `~/.config/nvim/lua/default-config.lua`
 
```lua
plugin = {
    diffview = { active = false },
    ts_context_commentstring = { active = false },
    ts_hintobjects = { active = false },
    ts_textobjects = { active = false },
    ts_textsubjects = { active = false },
    telescope_project = { active = false },
    indent_line = { active = false },
    lush = { active = false },
}

```

## User-defined plugins

If you'd like to install plugins that aren't bundled with LunarVim, define them in your personal configuration file. Any plugins you want to use should be defined in `lv-config.lua` using the user_plugins table.

```lua
-- lv-config.lua
-- Other, user-defined plugins will be another entry in this table
O.user_plugins = {
    {"folke/tokyonight.nvim"}, {
        "ray-x/lsp_signature.nvim",
        config = function() require"lsp_signature".on_attach() end,
        event = "InsertEnter"
    }
}
```

## Example plugins

We've provided some example configuration of plugins [here](https://github.com/ChristianChiarulli/LunarVim/wiki/Example-plugin-configurations)

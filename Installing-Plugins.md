## Core plugins
LunarVim comes bundled with a small set of default plugins.  To enable a plugin, add an entry for it in your personal configuration file.
```lua
-- Master branch  ~/.config/nvim/lv-config.lua
O.plugin.galaxyline.active = true

-- Master branch  ~/.config/nvim/lv-config.lua
lvim.builtin.galaxyline.active = true
```

To learn how to extend the configuration of these core plugins go [here](https://github.com/ChristianChiarulli/LunarVim/wiki/Extending-Configurations-for-Core-Plugins)
 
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

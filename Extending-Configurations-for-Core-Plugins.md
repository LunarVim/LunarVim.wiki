## Extending Configurations for Core Plugins

The core plugins come pre-configured.  Sometimes you may want to extend the configuration of these plugins to enable additional functionality.  For example, if you want have autopairs automatically close your function definitions, you need to specify endwise rules.  

LunarVim provides a way to extend the default configurations by adding the following to your configuration file. This specifies code to run after the configuration for autopairs has completed. 

```lua

O.plugin.autopairs.on_config_done = function(module)
   --  YOUR_VALID_CONFIG_HERE
end
```

To complete our example.  This is what our endwise rule might look like.  When the trigger is typed `def`, autopairs will add a corresponding `end`.  

```lua
O.plugin.autopairs.on_config_done = function(module)
  local endwise = require('nvim-autopairs.ts-rule').endwise
  module.add_rules(
    {
    endwise('def', 'end',nil, nil)
    })
end
```

The `module` variable contains the result of `require("nvim-autopairs")`

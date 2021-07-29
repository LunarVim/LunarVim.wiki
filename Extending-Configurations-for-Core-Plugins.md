## Extending Configurations for Core Plugins

The core plugins come pre-configured.  Sometimes you may want to extend the configuration of these plugins to enable additional functionality.  For example, if you want have autopairs automatically close your function definitions, you need to specify endwise rules.  

LunarVim provides a way to extend the default configurations by adding the following to your configuration file. This specifies code to run after the configuration for autopairs has completed. 

```lua

lvim.builtin.autopairs.on_config_done = function(module)
   --  YOUR_VALID_CONFIG_HERE
end
```

To complete our example.  This is what our endwise rule might look like.  When the trigger is typed `def`, autopairs will add a corresponding `end`.  
``` lua
lvim.builtin.autopairs.on_config_done = function()
  local autopairs = require('nvim-autopairs')
  local endwise = require('nvim-autopairs.ts-rule').endwise
  autopairs.add_rules(
    {
    endwise('def', 'end',nil, nil)
    })
end
```

## Configuring debug adapters
Here is a sample configuration for setting up a debugger for cpp

``` lua
lvim.builtin.dap.on_config_done = function()
    local dap = require('dap')
    dap.adapters.lldb = {
      type = 'executable',
      command = '/usr/bin/lldb-vscode',
      name = "lldb"
    }

    dap.configurations.cpp = {
        {
            name = "Launch",
            type = "lldb",
            request = "launch",
            program = "${workspaceFolder}/build/binary_name",
            cwd = "${workspaceFolder}/build",
            stopOnEntry = false,
            args = {},
            runInTerminal = false,
        },
    }
    dap.configurations.c = dap.configurations.cpp
end
```

## Modifying Galaxyline

If you don't want to see all the elements of the galaxyline, you can remove portions like so:

``` lua
lvim.builtin.galaxyline.on_config_done = function()
	local gls = require("galaxyline").section

	-- print the entire table
	-- print(vim.inspect(gls.right))
  -- type :messages to read the printed output

	-- print an element at a given index.  Lua table indexes start at 1
	-- print(vim.inspect(gls.right[1]))

	-- remove the sections you don't want.  The remove function takes an index.  Leaving off the index will remove the last item from the table.
	table.remove(gls.right, 1)
	table.remove(gls.right, 2)
	table.remove(gls.right, 3)
	table.remove(gls.right, 4)
	table.remove(gls.right, 5)
	table.remove(gls.right, 6)
	table.remove(gls.right, 7)

	-- This will remove the entire right side.  You can add in the sections you want
	-- gls.right = {}
end

```

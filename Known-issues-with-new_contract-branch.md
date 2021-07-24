## The colorscheme is being sourced twice.

Preventing double sourcing of the colorscheme saves 6-7ms.  This assumes an original start time of 140ms (machine dependent)

```lua
-- Turn syntax on before doing anything colorscheme related
-- https://github.com/neovim/neovim/issues/9311
vim.cmd "syntax on"

-- disabling this line.  Is this required?  Removing it doesn't seem to break anything.
-- vim.g.colors_name = lvim.colorscheme -- Colorscheme must get called after plugins are loaded or it will break new installs.
```

## I'm having trouble getting the core plugin callbacks to work

Callbacks take the general form of 

```
lvim.plugin.telescope.on_config_done = function(module)
	module.load_extension("fzy_native")
end
```

But `module` has stopped working. Instead I have to use require directly in the callback function.

```
lvim.plugin.telescope.on_config_done = function(module)
	require("telescope").load_extension("fzy_native")
end

```

`module` seems to contain the right thing.  This is the output of `print(vim.inspect(module))`.  I'm not sure why it doesn't work.

```
{                                                                                         
  __format_setup_keys = <function 1>,                                                     
  extensions = {                                                                          
    fzy_native = {                                                                        
      native_fzy_sorter = <function 2>                                                    
    },                                                                                    
    <metatable> = {                                                                       
      __index = <function 3>                                                              
    }                                                                                     
  },                                                                                      
  load_extension = <function 4>,                                                          
  register_extension = <function 5>,                                                      
  setup = <function 6>                                                                    
}                                  
```

##  Changing values in lv-config.lua now requires that neovim be restarted.  Is this expected behavior?

## `lua/lsp/null-ls.lua` is throwing errors when a formatter is not defined and needs a nil check

```
-- line 52
if lvim.lang[filetype].formatter ~= nil and lvim.lang[filetype].formatter.exe ~= nil then
  executables = lvim.lang[filetype].formatter.exe
end
```

## I have no idea what changed but Autopairs can now be lazy loaded.  

Lazy-loading autopairs saves 5-6ms 

```
  -- Autopairs
  {
    "windwp/nvim-autopairs",
    event = "InsertEnter",
    config = function()
      require "core.autopairs"
      if lvim.plugin.autopairs.on_config_done then
        lvim.plugin.autopairs.on_config_done(require "nvim-autopairs")
      end
    end,
  },

```

Compe still needs to auto-start but it only takes 0.3ms to start up so there's not much time to saving there anyway.

## These plugins will need to be installed by the installer script

Nlsp-settings

```
git clone https://github.com/tamago324/nlsp-settings.nvim.git ~/.local/share/lunarvim/site/pack/packer/start/nlsp-settings.nvim
```

Null-ls

```
git clone https://github.com/jose-elias-alvarez/null-ls.nvim.git ~/.local/share/lunarvim/site/pack/packer/start/null-ls.nvim
```

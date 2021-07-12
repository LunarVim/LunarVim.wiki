# Table of contents

- [Usage](#usage)
- [TrueZen](#truezen)
- [Hop](#hop)
- [Nvim-lastplace](#nvim-lastplace)
- [Lightspeed](#lightspeed)
- [Goto-preview](#goto-preview)
- [Persistence](#persistence)

## Usage

These example configurations are meant to be placed inside lv-config.lua using the user_plugins table.

```bash
# lv-config.lua
# Other, user-defined plugins will be entries in the user_plugins table
O.user_plugins = {{<Git Repository>}, {<Another Git Repository>}, {<...etc>}}
O.user_plugins = {{"folke/tokyonight.nvim"}}
```

## [TrueZen](https://github.com/Pocco81/TrueZen.nvim)

### TrueZen Packer declaration

```lua
-- ~/.config/nvim/lv-config.lua
{ 
    "Pocco81/TrueZen.nvim",
    cmd = {"TZAtaraxis","TZMinimalist", "TZFocus"},
    config = function()
        require("lv-zen").config()  -- ~/.config/nvim/lua/lv-zen/init.lua
    end
}
```

### TrueZen configuration

```lua
-- ~/.config/nvim/lua/lv-zen/init.lua

local M = {}
M.config = function()
    require('true-zen').setup({
            ui = {
            bottom = {
            laststatus = 0,
            ruler = false,
            showmode = false,
            showcmd = false,
            cmdheight = 1,
            },
            top = {
            showtabline = 0,
            },
            left = {
            number = false,
            relativenumber = false,
            signcolumn = "no",
            },
            },
            modes = {
            ataraxis = {
            left_padding = 5,
            right_padding = 5,
            top_padding = 1,
            bottom_padding = 1,
            ideal_writing_area_width = 0,
            just_do_it_for_me = false,
            keep_default_fold_fillchars = true,
            custome_bg = "",
            bg_configuration = true,
            affected_higroups = {
                NonText = {},
                FoldColumn = {},
                ColorColumn = {},
                VertSplit = {},
                StatusLine = {},
                StatusLineNC = {},
                SignColumn = {}
            }
            },
            focus = {
                margin_of_error = 5,
                focus_method = "experimental"
            },
            },
            integrations = {
                vim_gitgutter = false,
                galaxyline = true,
                tmux = false,
                gitsigns = false,
                nvim_bufferline = false,
                limelight = false,
                vim_airline = false,
                vim_powerline = false,
                vim_signify = false,
                express_line = false,
            },
            misc = {
                on_off_commands = false,
                ui_elements_commands = false,
                cursor_by_mode = false,
            }
    })
end
return M
```

## [Hop](https://github.com/phaazon/hop.nvim)

Allows you to jump anywhere in a document with as few keystrokes as possible.

### Hop Packer declaration

```lua
-- ~/.config/nvim/lv-config.lua

{
    "phaazon/hop.nvim",
    event = "BufRead",
    config = function()
        require("lv-hop").config()
        end
}

```

### Hop configuration

```lua
-- ~/.config/nvim/lua/lv-hop/init.lua

local M = {}

M.config = function()
    require("hop").setup()
    vim.api.nvim_set_keymap("n", "s", ":HopChar2<cr>", { silent = true })
    vim.api.nvim_set_keymap("n", "S", ":HopWord<cr>", { silent = true })
    end

    return M

```

## [Nvim-lastplace](https://github.com/ethanholz/nvim-lastplace)

Intelligently reopen files at your last edit position.

### Nvim-lastplace declaration and configs

```lua
{
    "ethanholz/nvim-lastplace",
    event = "BufRead"
        config = function()
        require'nvim-lastplace'.setup {
            lastplace_ignore_buftype = {"quickfix", "nofile", "help"},
            lastplace_ignore_filetype = {
                "gitcommit", "gitrebase", "svn", "hgcommit"
            },
            lastplace_open_folds = true
        }
    end,

}
```

## [Lightspeed](https://github.com/ggandor/lightspeed.nvim)
Quick and efficient file navigation

### Lightspeed declaration and configs

```lua
{
    "ggandor/lightspeed.nvim",
        config = function()
            local ops = { mode = "o" },
            wk.register({ ["z"] = "Light speed", ["Z"] = "Light speed bwd" }, ops)
        end
}
```

## [Goto-preview](https://github.com/rmagatti/goto-preview)
A small Neovim plugin for previewing native LSP's goto definition calls in floating windows.

### Goto-preview declaration and configs

```lua
-- ~/.config/nvim/lua/lv-goto-preview/init.lua

local M = {}

M.config = function ()
  require('goto-preview').setup {
    width = 120; -- Width of the floating window
    height = 25; -- Height of the floating window
    default_mappings = false; -- Bind default mappings
    debug = false; -- Print debug information
    opacity = nil; -- 0-100 opacity level of the floating window where 100 is fully transparent.
    post_open_hook = nil -- A function taking two arguments, a buffer and a window to be ran as a hook.
  }
end

-- could have just used "default_mappings = true" setup option
-- but this way we can explicitly see mappings
vim.cmd("nnoremap gpd <cmd>lua require('goto-preview').goto_preview_definition()<CR>")
vim.cmd("nnoremap gpi <cmd>lua require('goto-preview').goto_preview_implementation()<CR>")
vim.cmd("nnoremap gP <cmd>lua require('goto-preview').close_all_win()<CR>")

return M
```

```lua
-- ~/.config/nvim/lv-config.lua
{
  "rmagatti/goto-preview",
  config = function()
    require('lv-goto-preview').config()
  end
}
```

## [Persistence](https://github.com/folke/persistence.nvim)
Persistence is a simple lua plugin for automated session management.

### Persistence.nvim declaration and configs

```lua
-- ~/.config/nvim/lv-config.lua
O.user_plugins = {
  {
    "folke/persistence.nvim",
    event = "VimEnter",
    module = "persistence",
    config = function()
      require("persistence").setup {
        dir = vim.fn.expand(vim.fn.stdpath "config" .. "/session/"),
        options = { "buffers", "curdir", "tabpages", "winsize" },
      }
    end,
  },
}

O.user_which_key = {
  Q = {
    name = "+Quit",
    s = { "<cmd>lua require('persistence').load()<cr>", "Restore for current dir" },
    l = { "<cmd>lua require('persistence').load(last=true)<cr>", "Restore last session" },
    d = { "<cmd>lua require('persistence').stop()<cr>", "Quit without saving session" },
  },
}
```
```
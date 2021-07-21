## Octo
```lua
{
  "pwntester/octo.nvim",
    event = "BufRead",
}
```
## Gitlinker
```lua
{
  "ruifm/gitlinker.nvim",
    event = "BufRead",
    config = function()
      require("gitlinker").setup {
        opts = {
          -- remote = 'github', -- force the use of a specific remote
            -- adds current line nr in the url for normal mode
            add_current_line_on_normal_mode = true,
          -- callback for what to do with the url
            action_callback = require("gitlinker.actions").open_in_browser,
          -- print the url after performing the action
            print_url = false,
          -- mapping to call url generation
            mappings = "<leader>gy",
        },
      }
  end,
    requires = "nvim-lua/plenary.nvim",
}
```

## Hop
```lua
{
  "phaazon/hop.nvim",
    event = "BufRead",
    config = function()
      require("hop").setup()
      vim.api.nvim_set_keymap("n", "s", ":HopChar2<cr>", { silent = true })
      vim.api.nvim_set_keymap("n", "S", ":HopWord<cr>", { silent = true })
      end,
}
```

## Better Todo Comments
```lua
{
  "folke/todo-comments.nvim",
    event = "BufRead",
}
```

## Easily Create Gists
```lua
{
  "mattn/vim-gist",
    event = "BufRead",

    requires = "mattn/webapi-vim",
}
```
## Git Blame
```lua
{
  "f-person/git-blame.nvim",
    event = "BufRead",
}
vim.cmd "highlight default link gitblame SpecialComment"
vim.g.gitblame_enabled = 0
```
## LSP Colors
```lua
{
  "folke/lsp-colors.nvim",
    event = "BufRead",
}
```

## Ranger
```lua
{
  "kevinhwang91/rnvimr",
    cmd = "Rnvimr",
    config = function()
      require("lv-rnvimr").config()
      end,
}
-- Make Ranger replace netrw and be the file explorer
-- vim.g.rnvimr_ex_enable = 1
vim.g.rnvimr_draw_border = 1
vim.g.rnvimr_pick_enable = 1
vim.g.rnvimr_bw_enable = 1
vim.api.nvim_set_keymap("n", "-", ":RnvimrToggle<CR>", { noremap = true, silent = true })
```
## Dial :Enhanced increment/decrement
```lua
{
  "monaqa/dial.nvim",
    event = "BufRead",
    config = function()
      require("lv-dial").config()
      end,
}
local M = {}

M.config = function()
  vim.cmd [[
  nmap <C-a> <Plug>(dial-increment)
  nmap <C-x> <Plug>(dial-decrement)
  vmap <C-a> <Plug>(dial-increment)
  vmap <C-x> <Plug>(dial-decrement)
  vmap g<C-a> <Plug>(dial-increment-additional)
vmap g<C-x> <Plug>(dial-decrement-additional)
  ]]

  local dial = require "dial"

  dial.augends["custom#boolean"] = dial.common.enum_cyclic {
    name = "boolean",
         strlist = { "true", "false" },
  }
table.insert(dial.config.searchlist.normal, "custom#boolean")

-- For Languages which prefer True/False, e.g. python.
dial.augends["custom#Boolean"] = dial.common.enum_cyclic {
  name = "Boolean",
       strlist = { "True", "False" },
}
table.insert(dial.config.searchlist.normal, "custom#Boolean")

end

return M
```

## matchup
```lua
{
  "andymass/vim-matchup",
    event = "CursorMoved",
    config = function()
      require("lv-matchup").config()
      end,
}

local M = {}

M.config = function()
  vim.g.matchup_matchparen_offscreen = { method = "popup" }
  end

  return M
  ```

## numb
```lua
{
  "nacro90/numb.nvim",
    event = "BufRead",
    config = function()
      require("numb").setup {
        show_numbers = true, -- Enable 'number' for the window while peeking
          show_cursorline = true, -- Enable 'cursorline' for the window while peeking
      }
  end,
}
```
## Better quickfix
```lua
{
  "kevinhwang91/nvim-bqf",
    event = "QuickFixCmdPre",
}
```

## Search & Replace
```lua
{
  "windwp/nvim-spectre",
    event = "BufRead",
    config = function()
      require("spectre").setup()
      end,
}
```

## lsp root with this nvim-tree will follow you
```lua
{
  "ahmedkhalf/lsp-rooter.nvim",
    event = "BufRead",
    config = function()
      require("lsp-rooter").setup()
      end,
}
```

## Markdown preview
```lua
{
  "iamcco/markdown-preview.nvim",
    run = "cd app && npm install",
    ft = "markdown",
}
```

## HTML preview
```lua
{
  "turbio/bracey.vim",
    cmd = {"Bracey", "BracyStop", "BraceyReload", "BraceyEval"},
    run = "npm install --prefix server",
}
```
## Code: Interactive scratchpad
```lua
{
  "metakirby5/codi.vim",
    cmd = "Codi",
}
```
## Snap
```lua
{
  "camspiers/snap",
    rocks = "fzy",
    config = function()
      require("lv-snap").config()
      end,
}

local M = {}

M.config = function()
  local snap = require "snap"
  local layout = snap.get("layout").bottom
  local file = snap.config.file:with { consumer = "fzy", layout = layout }
  local vimgrep = snap.config.vimgrep:with { layout = layout }
  snap.register.command("find_files", file { producer = "ripgrep.file" })
  snap.register.command("buffers", file { producer = "vim.buffer" })
  snap.register.command("oldfiles", file { producer = "vim.oldfile" })
  snap.register.command("live_grep", vimgrep {})
  end

  return M
```

## Tabnine
```lua
{
  "tzachar/compe-tabnine",
  run = "./install.sh",
  requires = "hrsh7th/nvim-compe",
  event = "InsertEnter",
}
```

## Colorizer
```lua
{
  "norcalli/nvim-colorizer.lua",
    config = function()
      require("colorizer").setup({ "*" }, {
          RGB = true, -- #RGB hex codes
          RRGGBB = true, -- #RRGGBB hex codes
          RRGGBBAA = true, -- #RRGGBBAA hex codes
          rgb_fn = true, -- CSS rgb() and rgba() functions
          hsl_fn = true, -- CSS hsl() and hsla() functions
          css = true, -- Enable all CSS features: rgb_fn, hsl_fn, names, RGB, RRGGBB
          css_fn = true, -- Enable all CSS *functions*: rgb_fn, hsl_fn
          })
  end,
},
  ```


## Symbol Outline
```lua
{
  "simrat39/symbols-outline.nvim",
  cmd = "SymbolsOutline",
}
```

## Trouble
```lua
{
  "folke/trouble.nvim",
  cmd = "TroubleToggle",
}

if O.plugin.trouble.active then
mappings["D"] = {
  name = "Diagnostics",
  t = { "<cmd>TroubleToggle<cr>", "trouble" },
  w = { "<cmd>TroubleToggle lsp_workspace_diagnostics<cr>", "workspace" },
  d = { "<cmd>TroubleToggle lsp_document_diagnostics<cr>", "document" },
  q = { "<cmd>TroubleToggle quickfix<cr>", "quickfix" },
  l = { "<cmd>TroubleToggle loclist<cr>", "loclist" },
  r = { "<cmd>TroubleToggle lsp_references<cr>", "references" },
}
end
```
## Sane gx for netrw_gx bug
```lua
{
  "felipec/vim-sanegx",
  event = "BufRead",
}
```
## Colorschemes
```lua
{ "christianchiarulli/nvcode-color-schemes.vim", opt = true }
```

## Treesitter playground
```lua
{
  "nvim-treesitter/playground",
  event = "BufRead",
}
```

## Rainbow parentheses
```lua
{
  "p00f/nvim-ts-rainbow",
}
```

## Autotags <div>|</div>
```lua
{
  "windwp/nvim-ts-autotag",
    event = "InsertEnter",
},
```

## Use fzy for telescope
```lua
{
  "nvim-telescope/telescope-fzy-native.nvim",
  run = "make",
  event = "BufRead",
}
```

## comments in context
```lua
{
  "JoosepAlviste/nvim-ts-context-commentstring",
  event = "BufRead",
},
  ```

## Diffview
```lua
{
  "sindrets/diffview.nvim",
  event = "BufRead",
},
```

## Use project for telescope
```lua
{
  "nvim-telescope/telescope-project.nvim",
  event = "BufWinEnter",
  setup = function()
    vim.cmd [[packadd telescope.nvim]]
    end,
},
```

## Lush Create Color Schemes
```lua
{
  "rktjmp/lush.nvim",
}
```

## Cursorword

```lua
{
  "itchyny/vim-cursorword",
  event = {"BufEnter", "BufNewFile"},
  config = function()
    vim.api.nvim_command("augroup user_plugin_cursorword")
    vim.api.nvim_command("autocmd!")
    vim.api.nvim_command("autocmd FileType NvimTree,lspsagafinder,dashboard,vista let b:cursorword = 0")
    vim.api.nvim_command("autocmd WinEnter * if &diff || &pvw | let b:cursorword = 0 | endif")
    vim.api.nvim_command("autocmd InsertEnter * let b:cursorword = 0")
    vim.api.nvim_command("autocmd InsertLeave * let b:cursorword = 1")
    vim.api.nvim_command("augroup END")
    end
},
```

## Vim-surround

```lua
{
  "tpope/vim-surround",
  keys = {"c", "d", "y"}
},
```

## Vim-repeat

```lua
{
  "tpope/vim-repeat",
  keys = {"."}
},
```

## Lsp signature
```lua
{
  "ray-x/lsp_signature.nvim",
  event = {"InsertEnter"},
  config = function()
    require "lsp_signature".setup()
    end
},
```

## Vim fugitive
```lua
{
  "tpope/vim-fugitive",
  cmd = {
    "G",
    "Git",
    "Gdiffsplit",
    "Gread",
    "Gwrite",
    "Ggrep",
    "GMove",
    "GDelete",
    "GBrowse",
    "GRemove",
    "GRename",
    "Glgrep",
    "Gedit"
  },
  ft = {"fugitive"}
},
```

## Vim rails
```lua
{
  "tpope/vim-rails",
  cmd = {
    "Eview",
    "Econtroller",
    "Emodel",
    "Smodel",
    "Sview",
    "Scontroller",
    "Vmodel",
    "Vview",
    "Vcontroller",
    "Tmodel",
    "Tview",
    "Tcontroller",
    "Rails",
    "Generate",
    "Runner",
    "Extract"
  }
},
```

## Vim Bundler
```lua
{
  "tpope/vim-bundler",
  cmd = {"Bundler", "Bopen", "Bsplit", "Btabedit"}
},
```

## Glow
```lua
  -- yay -S glow
{
  "npxbr/glow.nvim",
  ft = {"markdown"}
  -- run = "yay -S glow"
},
```

## Markdown preview
```lua
{
  "iamcco/markdown-preview.nvim",
  ft = "markdown",
  run = ":call mkdp#util#install()",
  config = function()
    vim.g.mkdp_auto_start = 1
    end
},
```

## vim-matchup

```lua
{
  "andymass/vim-matchup",
  event = "CursorMoved"
}
```

## Autosave
```lua
{
  "Pocco81/AutoSave.nvim",
  config = function()
    require("plugins.zenmode").autoSave()
  end,
}
```

## Smooth scrolling

```lua
{
  "karb94/neoscroll.nvim",
    event = "WinScrolled",
    config = function()
      require('neoscroll').setup({
          -- All these keys will be mapped to their corresponding default scrolling animation
          mappings = {'<C-u>', '<C-d>', '<C-b>', '<C-f>',
          '<C-y>', '<C-e>', 'zt', 'zz', 'zb'},
          hide_cursor = true,          -- Hide cursor while scrolling
          stop_eof = true,             -- Stop at <EOF> when scrolling downwards
          use_local_scrolloff = false, -- Use the local scope of scrolloff instead of the global scope
          respect_scrolloff = false,   -- Stop scrolling when the cursor reaches the scrolloff margin of the file
          cursor_scrolls_alone = true, -- The cursor will keep on scrolling even if the window cannot scroll further
          easing_function = nil,        -- Default easing function
          pre_hook = nil,              -- Function to run before the scrolling animation starts
          post_hook = nil,              -- Function to run after the scrolling animation ends
          })
  end
}

```

## Indent blankline

```lua
{
  "lukas-reineke/indent-blankline.nvim",
    event = "BufRead",
    setup = function()
      vim.g.indentLine_enabled = 1
      vim.g.indent_blankline_char = "▏"

      vim.g.indent_blankline_filetype_exclude = {"help", "terminal", "dashboard"}
  vim.g.indent_blankline_buftype_exclude = {"terminal"}
  vim.g.indent_blankline_show_trailing_blankline_indent = false
    vim.g.indent_blankline_show_first_indent_level = false
    end
}
```

## Minimap

```lua
{
  'wfxr/minimap.vim',
  run = "cargo install --locked code-minimap",
  -- cmd = {"Minimap", "MinimapClose", "MinimapToggle", "MinimapRefresh", "MinimapUpdateHighlight"},
  config = function ()
    vim.cmd ("let g:minimap_width = 10")
    vim.cmd ("let g:minimap_auto_start = 1")
    vim.cmd ("let g:minimap_auto_start_win_enter = 1")
    end
}
```


## LazyGit

```lua
{
  'kdheepak/lazygit.nvim',
  cmd = {"LazyGit"},
  requires = { 'nvim-lua/plenary.nvim' },
}
```

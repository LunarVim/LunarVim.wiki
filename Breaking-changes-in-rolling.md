## Options in `lv-config.lua` have been renamed
| Old Option | New Option |
| -------- | :----------: |
| O | lvim |
| O.plugin | lvim.builtin |
| O.treesitter | lvim.builtin.treesitter |
| O.keys.leader_key | lvim.leader |
| O.user_plugins | lvim.plugins |
| O.user_which_key | lvim.builtin.which_key |
| O.user_autocommands | lvim.autocommands |
| O.lang | lvim.lang |
| (no option) | lvim.lsp.override |
| O.default_options.on_attach_callback | lvim.lsp.on_attach_callback |
| O.disabled_built_ins | (removed) |
| O.formatters.filetype | lvim.lang.c.formatter.exe |
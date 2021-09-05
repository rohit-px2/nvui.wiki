
# Configuration Options
## Command Line
`nvui [--ext_multigrid[=[true | false]]] [--ext_popupmenu[=[true | false]]]
[--ext_cmdline[=[true | false]]] [--ext_hlstate[=[true | false]]]
[--nvim=/path/to/nvim] [-- [args_to_nvim...]]`

`--ext_multigrid`  
Enables the `ext_multigrid` feature, allowing for grid movement and scrolling animations.  
If specified with `=false`, the feature is disabled.  
Default: Disabled  

`--ext_popupmenu`  
Enables the `ext_popupmenu` feature, using an external popup menu widget.  
If specified with `=false`, the feature is disabled.  
Default: Disabled

`--ext_cmdline`  
Enables the `ext_cmdline` feature, which uses a custom command line widget.  
If specified with `=false`, the feature is disabled.  
Default: Disabled

`--ext_hlstate`  
Enables the `ext_hlstate` feature, which gives more information about highlights to `nvui`.  
If specified with `=false`, this feature is disabled.  
Note: Enabling this feature has been known to cause crashes and has no effect on the application, so it should be kept disabled.  
Default: Disabled  

`--nvim=/path/to/nvim`  
Specifies where the location of the `nvim` executable is for `nvui` to use.  
If this flag is not set, or the file at the specified path is not executable,  
nvui defaults to the nvim executable in your PATH, and will show an error message if it could not be found.  

`-- [args_to_nvim...]`  
When you specify the `--` flag, any arguments after this flag will be forwarded to Neovim.

## Configuration in Vim

nvui defines the variable `g:nvui=1` so you can hide your configuration behind an existence check of this variable.  
An example would be  
```vim
" Other configuration
if exists('g:nvui')
  " Configure nvui
  NvuiCmdFontFamily Jetbrains Mono
  NvuiCmdFontSize 25.0
  NvuiScrollAnimationDuration 0.2
endif
```

Or in Lua:

```lua
if vim.g.nvui then
  -- Configure through vim commands
  vim.cmd [[NvuiCmdFontFamily Jetbrains Mono]]
end
```
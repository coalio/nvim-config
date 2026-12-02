**This repo is supposed to be used as config by NvChad users!**

- The main nvchad repo (NvChad/NvChad) is used as a plugin by this repo.
- So you just import its modules , like `require "nvchad.options" , require "nvchad.mappings"`
- So you can delete the .git from this repo ( when you clone it locally ) or fork it :)

## Neovide on Windows

Neovide reads its [window settings](neovide/config.toml) directly from this checkout
when `NEOVIDE_CONFIG` points to the tracked file. Run this once in Windows PowerShell
from the repository root, and again if you move the checkout.

```powershell
$config = (Get-Item -LiteralPath .\neovide\config.toml -ErrorAction Stop).FullName
[Environment]::SetEnvironmentVariable('NEOVIDE_CONFIG', $config, 'User')
```

The next time you open Neovide from the Start menu, F11 in normal mode hides the
title bar and taskbar. Pressing F11 again restores them.

# Credits

1) Lazyvim starter https://github.com/LazyVim/starter as nvchad's starter was inspired by Lazyvim's . It made a lot of things easier!

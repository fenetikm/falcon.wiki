## Troubleshooting

* **The colours look a bit off, especially inside of Neovim when also inside of tmux**

  Have you got `truecolor` support working? Have you `set termguicolors` ? See the [Neovim FAQ](https://github.com/neovim/neovim/wiki/FAQ) for starters.

* **In NeoVim, the background colour of the active window is lighter that the inactive window**

  The active window will take its colour from the terminal which is meant to be *darker* than the inactive window - check that your terminal colour is the Falcon background colour e.g. load the iTerm2 colours that are included.

* **Can you please support `insert name of other editing program`**

  This project is predominantly based around Vim / Neovim support followed secondarily by terminal support and then lastly by terminal tools. Although I am not opposed to other editors (well, only vehemently!) MRs are welcome :)

* **Can you please support `insert name of terminal program`**

  Possibly - most of the additional support I have been adding in is for tools that I have discovered and I continue to use. Please let me know!

* **The background colours are messing up with the `ap/vim-css-color` plugin when I have a split or two**

  I also got that problem so I switched to [colorizer](https://github.com/lilydjwg/colorizer) which seems to work fine and dandy.

* **Comments have a background colour and look off**

  This is most likely due to italics not working correctly in NeoVim/Vim. See [this issue](https://github.com/fenetikm/falcon/issues/28) for some clues and things to try.

## FAQ

* **I note that the blue (4) colour in the terminal has been replaced with purple and the bright blue (12) is that gray blue colour... is that on purpose?**

  Yes.

* **I note that wherever possible you write `colour` with a `u` even though just about all programs that your colour scheme interact with spell it `color` - why is that?**

  I am willing to die on this trivial hill.
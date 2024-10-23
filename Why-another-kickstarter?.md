## Problem

I don't know you guys, but I always find out that

1. I need different plugins across different devices. For example, I need [VimTeX](https://github.com/lervag/vimtex) for [TeX](https://en.wikipedia.org/wiki/TeX)/[LaTeX](https://en.wikipedia.org/wiki/LaTeX) on my laptop, but not on my [Termux](https://termux.dev) or Pi 5.
2. And I don't want to reimplement or copy-paste configurations everywhere in addition to the base config. Instead, I want to have a more customized start point for Neovim on each device.
3. Although there are many specialized plugins for each device, there are still many common plugins can be shared across them.

## Solution

I split the necessary plugins from the optional, and wrote a script (currently in Python) to help put the things together. When you need some more specialized plugins for your needs, you can tell the script to bring those in, in the beginning.
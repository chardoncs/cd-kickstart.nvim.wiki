## Q: Why another kickstarter?

### Problem

I don't know you guys, but I always find out that

1. I need different plugins across different devices. For example, I need [VimTeX](https://github.com/lervag/vimtex) for [TeX](https://en.wikipedia.org/wiki/TeX)/[LaTeX](https://en.wikipedia.org/wiki/LaTeX) on my laptop, but not on my [Termux](https://termux.dev) or Pi 5.
2. I don't want to reimplement things or copypasta everywhere. Instead, I want a more customized starting point for Neovim on each device.
3. There are many specialized plugins for each device, but there are still many common plugins can be shared across them.

### Solution

I split the necessary plugins from the optional, and wrote a script (currently in Python) to help put the things together. When you need some more specialized plugins for your needs, you can tell the script to bring them in at the beginning.

## Q: Why a Python installation script?

1. Python 3 is widely available across POSIX systems, like Linux and MacOS.
2. Feature-rich standard library. If you have checked the installation script, you will see it relying on multiple modules from the standard library.
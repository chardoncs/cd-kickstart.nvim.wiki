## Problem

I don't know you guys, but I always find out that

1. I need different plugins across different devices. For example, I need VimTeX on my laptop, but not on my Termux or Pi 5.
2. And I don't want to reimplement or copy-paste configurations everywhere in addition to the base config. Instead, I want to have a more customized start point for Neovim on each device.

## Solution

I split the necessary plugins from the optional, and wrote a script (currently in Python) to help put the things together. When you need some more specialized plugins for your needs, you can tell the script to bring those in, in the beginning.
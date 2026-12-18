# Fullscreen Workspaces for Cinnamon

Each fullscreen app automatically gets its own exclusive workspace.

What It Does

  - Fullscreen any app:         Creates a new workspace named after that program and moves the window there.
  - Exit fullscreen:            Moves the window to the last workspace in your list with its original size, and deletes the generated workspace.
  - Multiple fullscreen apps:   Each gets its own dedicated workspace (they never share)
  - Other windows stay put:     Regular windows are never pulled into fullscreen-only workspaces.
  - Blacklist:                  Match window classes or titles from a list in extension settings, and prevent them from getting an exclusive workspace.   
                                (I use this for normcap, an OCR tool which displays over the full screen) 
  - Whitelist:                  Matched window classes or titles from this list will be capable of "invading" exclusive workspaces containing fullscreen windows.   
                                (useful for interactive screenshot applications)

Requirements

  - Cinnamon Desktop Environment (Linux Mint, Debian, Fedora, etc.)
  - No special setup (just install into ``~/.local/share/cinnamon/extensions/exclusive-fullscreen@pointblank`` and toggle on)

Installation
```
git clone https://github.com/Ao1Pointblank/exclusive-fullscreen.git \
    ~/.local/share/cinnamon/extensions/exclusive-fullscreen@pointblank
```

Credits to [mttbernardini/fullscreen-to-workspace](https://github.com/mttbernardini/fullscreen-to-workspace) for inspiration, and Proton's Lumo AI for writing all the js.


>[My old version of this extension](https://github.com/Ao1Pointblank/fullscreen-to-workspace)

>Made with Proton's Lumo AI

>I am forcing it to be under 200 lines, as a personal challenge. (feature creep is killing this challenge)

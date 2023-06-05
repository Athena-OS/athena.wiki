# Console Fonts

The list of console (TTY) fonts can be retrieved in `/usr/share/kbd/consolefonts`. You can add more fonts by installing packages, for example `terminus-font`.

By `ls /usr/share/kbd/consolefonts`, you will get the name of all fonts installed, and you can set them by `setfont` command. For example, if you want to set terminus font:
```
setfont ter-v18n
```
Q: Why your scripts need elevated privileges? Are you f**king scamming me?  
A: The scripts do nothing evil. There're two places actually need elevated privileges.

1. GTK+ needs Adwaita icon theme (since 3.15 IIRC), and Adwaita icon theme needs the font Droid Sans. So, I'm going to install that font on your system, which needs writing access to %SYSTEMROOT%\Fonts. If you don't like the files I provide, you can [download](http://www.fontsquirrel.com/fonts/droid-sans) by yourself.
1. `gtk-update-icon-cache.exe` itself has to be run as administrator (go try it). When building GTK+, the makefile will run it for some reason (I didn't dig deep into that).

***
Q: What compiler are you using?  
A: MinGW-w64 GCC 4.9.2, posix, sjlj. Link [here](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/4.9.2/threads-posix/sjlj/).

***
Q: Can I use another compiler?  
A: This project was used to compile GTK+ by MinGW-w64 GCC, win32, dwarf. It worked. You can also try win32/sjlj and posix/dwarf. They might work, too. But I suppose the original MinGW GCC cannot build glib>2.40.0 without a serious hack.  
   MSVC? I don't know.

***
Q: How do I know whether the building is successful?  
A: You can check the log files in `/lib/logs` after building the libraries, and see if any error occurred.

***
Q: Where's the building result?  
A: `C:\msys\opt`.
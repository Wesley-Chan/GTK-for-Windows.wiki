Q: Why your scripts need elevated privileges? Are you f**king scamming me?  
A: The scripts do nothing evil. There're two places actually need elevated privileges.

1. GTK+ needs Adwaita icon theme (since 3.15 IIRC), and Adwaita icon theme needs the font Droid Sans. So, I'm going to install that font on your system, which needs writing access to %SYSTEMROOT%\Fonts. If you don't like the files I provide, you can [download](http://www.fontsquirrel.com/fonts/droid-sans) by yourself.
1. `gtk-update-icon-cache.exe` itself has to be run as administrator (go try it). When building GTK+, the makefile will run it for some reason (I didn't dig deep into that).

***
Q: How do I know whether the building is successful?  
A: You can check the log files in `/lib/logs` after building the libraries, and see if any error occurred.

***
Q: Where's the building result?  
A: `C:\msys\opt`.
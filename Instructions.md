This document shows you how to build GTK+ and its dependencies from scratch on Windows, and use it.

Well first of all, you have to set up your tools. So, the first step:

1\. Setup a building environment.

After that, just

2\. Build GTK+ and its dependencies.

and

3\. Use it.

***

## Instructions for setting up a building environment
1. Make sure there is no folder named `msys` or `MinGW` or `mingw32` in your C:\\.
1. Clone this repository.
1. Start a Windows command prompt as an administrator.
1. Change the directory to `z_Install`. I mean, in that command prompt.
1. If you're feeling lucky, just type `INSTALL_ALL.bat` and hit Enter. Please **don't** do it by right clicking and select `Run as administrator`.
1. As the command prompt being wordy and sometimes ask you to hit any key (or Enter), just do it. But it will also ask you the location of MinGW once (hit y, Enter then n, Enter). Anyway, be aware of the screen and follow the instructions and catch the errors (if any) on it. Simple, huh?
1. You should now have a working copy of msys and MinGW.

***

## Instructions for building the libraries
1. Start a msys shell as an administrator. You can do this by right clicking on `C:\msys\msys.bat`.
1. Change the directory to `libs`. Again, I mean in that msys shell.
1. Type `./DOWNLOAD_ALL.sh` and hit Enter. Let it download source code tarballs for you.
1. Prepare a movie (no, p0rn is not gonna work) and a cup of tea, then type `./BUILD_ALL.sh` and hit Enter.
1. Watch the movie. Allow your PC a few hours to build them.
1. Check the log files in `libs/logs`. See if anything wrong.
1. The files you want are already in C:\msys\opt.

***

## How to use these files?
1. Write your own GTK+ or gtkmm (or both) source code.
1. Open a Windows command prompt. Administrative privileges not needed this time.
1. Type `set PATH=C:\msys\opt\bin;C:\MinGW\bin;%PATH%` and press Enter. This will allow you to use MinGW GCC and GTK+/gtkmm in this command prompt. If you've moved these files after building GTK+, change the line correspondingly.
1. Always use a makefile. In Linux bash shell, you can just call
    gcc example.c `pkg-config gtk+-3.0 --cflags --libs`
to build your program. But Windows command prompt doesn't have the ability to use the output of an application as an argument in commandline. That's why you should hire a makefile.
1. Build the application from your source code.
1. Run the application.

####Here's an minimal working example of GTK+.
*Source code below.*
    #include <gtk/gtk.h>
    
    int main(int argc, char * argv[])
    {
        gtk_init(&argc, &argv);
        GtkWindow * Window_main = GTK_WINDOW(gtk_window_new(GTK_WINDOW_TOPLEVEL));
        g_signal_connect(Window_main, "destroy", G_CALLBACK(gtk_main_quit), NULL);
        gtk_widget_show(GTK_WIDGET(Window_main));
        gtk_main();
        return 0;
    }
Save it as `gtk_example.c`.
*Makefile below.*
    CC=gcc
    CFLAGS=$(shell pkg-config --cflags gtk+-3.0)
    LDLIBS=$(shell pkg-config --libs gtk+-3.0)
    SOURCE=gtk_example.c
    BIN=gtk_example.exe
    
    .PHONY: release
    release: $(BIN)
    
    $(BIN): $(SOURCE)
	    $(CC) $(CFLAGS) $(SOURCE) -o $(BIN) $(LDLIBS)
Save it as `Makefile_gtk`.
Put these two files in the same folder. Change the directory of the command prompt which we formally discussed about to that folder. Type `mingw32-make -f Makefile_gtk` in the command prompt and press Enter, and compilation starts. After that, type `gtk_example.exe` and press Enter, you'll see a blank GTK+ window, if everything goes well.

####Here's another minimal working example for gtkmm.
*Source code below.*
    #include <gtkmm.h>
    
    int main(int argc, char * argv[])
    {
        Glib::RefPtr<Gtk::Application> app = Gtk::Application::create(argc, argv);
        Gtk::Window Window_main;
        return app->run(Window_main);
    }
Save it as `gtkmm_example.cpp`.
*Makefile below.*
    CXX=g++
    CXXFLAGS=$(shell pkg-config --cflags gtkmm-3.0)
    LDLIBS=$(shell pkg-config --libs gtkmm-3.0)
    SOURCE=gtkmm_example.cpp
    BIN=gtkmm_example.exe
    
    .PHONY: release
    release: $(BIN)
    
    $(BIN): $(SOURCE)
    	$(CXX) $(CXXFLAGS) $(SOURCE) -o $(BIN) $(LDLIBS)
Save it as `Makefile_gtkmm`.
Build and run it as the example of GTK+ above.

If you have encountered any problem, please go [trouble shooting](https://github.com/Wesley-Chan/GTK-for-Windows/wiki/Trouble-shooting)
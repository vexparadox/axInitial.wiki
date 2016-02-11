Getting started is as easy as opening the xCode project in the cloned folder.

You will be shown with three files, main.cpp, Core.cpp and Core.hpp.

You can now compile the program and you will be shown a blank window.

Main.cpp is where you setup your window size, title and desired maximum framerate.

    Runner(int width, int height, int frameRate, const char* title, new Core);`

Use the that constructor template. Eg.

    Runner(720, 480, 30, "My Awesome Program", new Core);


NB: framerate currently doesn't work, the program will run as fast as it can
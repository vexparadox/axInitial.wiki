Welcome to the GLFWSuperSecretProject wiki!

This is an attempt of creating a light weight framework for making games. It currently uses open source libraries called GLFW3 and SOIL. It's built to utilise OpenGL.

The program consists of many Core files that are used by the framework to load, display and update the screen. There's no back end to worry about so just fire away and do your own programming in the Core.cpp and Core.hpp files.

Here you will find several methods including, but not limited to, draw(), update() and setup(). These are the main flow of your application.

Key events are polled after update at the end of the frame loop.
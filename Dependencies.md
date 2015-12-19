## Dependencies of GLFWSSP
The two main libraries that the framework uses are SOIL and GLFW3. It's expected that you have OpenGL installed (it's almost impossible not to) and it's in the correct place.

### To get GLFW3:
Use brew with:
`brew install glfw3`

Or install manually:
http://www.glfw.org

### SOIL:
It's included with the repo

### Setting up xCode
For using xCode, open the project. Press "CMD + ,", go to "Locations", "Advanced" and chose the "Build Location" to "Custom" with the setting of "Relative to Workspace"
You can now build and use the data folder!


After installing GLFW3 opening the xCode project and compiling should work! If not check you have GLFW3 installed and linked in the correct place.
/usr/local/lib/

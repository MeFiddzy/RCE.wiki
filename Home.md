# About RCE (RaylibComponentEngine)
RCE is a gamemaking framework built on top of [raylib](https://www.raylib.com/). However, you don't need any raylib knowledge to be able to use RCE, since the API only uses some raylib classes/functions like `Color` and `Vector2`. This framework aims to replicate [Unity](https://unity.com/)'s API, but the parts I didn't like I remade the idea.
# Creating a project.
To create a project using RCE follow this steps:
1. Clone the repo with `git clone https://github.com/MeFiddzy/RCE.git` (to install git use `winget install Git.Get` on windows or linux `sudo apt install git`) 
2. CD into the RCE dir `cd RCE` and (optional) rename he folder to your project name and the cmake project from `CMakeLists.txt`
3. Create a `cmake-build-debug` directory (`mkdir cmake-build-debug`), go into it (`cd cmake-build-debug`) and run `cmake ..` (to install cmake use `winget install Kitware.CMake` on windows or `sudo apt install cmake` on linux)
4. Build the project using make (`make`) or cmake (`cmake --build .`)
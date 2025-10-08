# About RCE (RaylibComponentEngine)
RCE is a gamemaking framework built on top of [raylib](https://www.raylib.com/). However, you don't need any raylib knowledge to be able to use RCE, since the API only uses some raylib classes/functions like `Color` and `Vector2`. This framework aims to replicate [Unity](https://unity.com/)'s API, but the parts I didn't like I remade the idea.
# Creating a project (Using CMake and Ninja)
To create a project using RCE follow this steps:
1. Installing the programs:
  - Windows: `winget install Git.Get`, `winget install Kitware.CMake`, `winget install Ninja-build.Ninja`
  - Linux: `sudo apt update`, `sudo apt install git`, `sudo apt install cmake`, `apt install ninja-build`
2. Clone the repo with `git clone https://github.com/MeFiddzy/RCE.git`  
3. CD into the RCE dir `cd RCE` and (optional) rename he folder to your project name and the cmake project from `CMakeLists.txt`
4. Create a `build` directory (`mkdir build`), go into it (`cd build`) and run `cmake -G "Ninja" ..` 
5. Build the project `ninja`
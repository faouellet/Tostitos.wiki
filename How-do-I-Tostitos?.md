So you want to play with Tostitos? Well, follow this guide and you'll be able to do so in no time.

# Getting the right tools for the job
Before trying to compile Tostitos, you'll need to make sure you have the following tools:
* CMake
* Modern C++ compiler (GCC 5.0, Clang 3.6, Visual Studio 2013 compiler)
* Boost (Optional, only if you want to compile the unit tests)

For Linux users, this means running the following command
```bash
sudo [your package manager] install cmake libboost-test-dev [clang-3.6 or g++-5]
```

For Windows users, you can get the installers at the following addresses:
* CMake : http://www.cmake.org/download/
* Visual Studio: https://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx
* Boost: http://sourceforge.net/projects/boost/files/boost-binaries/

# Baby's first compilation
Now that you've installed the necessary tools, you're ready to compile Tostitos for the first time. As you can see by the CMakeLists.txt spread throughout the source tree, Tostitos uses CMake to generate Makefiles or Visual Studio solutions depending on your development platform. As such the procedure to setup the build will depend on your environment.
## Linux
For Linux users, you first need to create a build directory.
```bash
mkdir tostitos_build
```
Please don't create the build directory inside the source directory. CMake generates a lot of files for its uses and it will make a mess inside your source directory.

Next, you need to go inside the newly created build directory.
```bash
cd tostitos_build
```

Now, you can generate your MakeFiles by invoking CMake like so:
```bash
cmake <path/to/source/directory>
```

And voila! You can now build Tostitos by invoking make inside the build directory.
## Windows
For Windows users, the process of creating a solution for Tostitos can be done by using CMake-GUI that should have been installing along with CMake.
![CMake-GUI](https://github.com/Alex-B09/Tostitos/blob/master/images/GUI.png)
As you can see, you'll need to specify the source and the build directories.

After this is done, press the Configure button. This should pop the following dialog:
![Selection](https://github.com/Alex-B09/Tostitos/blob/master/images/Selection.png)

Here, just choose the version of Visual Studio solution you want to create. Word of advice, make sure the generator you choose is compatible with your version of the Boost libraries if you want to generate the test project.

Afterwards, you just need to press the Generate button for CMake to create a Visual Studio solution.

# Documentation
Tostitos uses Doxygen for documentation. To get it, just go here http://www.stack.nl/~dimitri/doxygen/download.html and follow the instructions.

Once this is done, you'll be able to generate the Tostitos documentation. For Linux users, this will be as simple as running the following command in the build directory.
```bash
make doc
```

For Windows users, you can generate the documentation by running Doxywizard with the Doxyfile in the build directory. If you see something like the image below, you're doing it right.
![Doxygen](https://github.com/Alex-B09/Tostitos/blob/master/images/Doxygen.png)
Once the Doxyfile has been selected, go to the Run tab and press the Run Doxygen button. 

In both cases, the documentation should be in a folder named docs in the build directory.

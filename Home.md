# Introduction

Welcome to the Wiki of the Mirror Library, a reflection tool for C++ build by [Lucas García Mateu](https://github.com/Skyway666).

Mirror is a light weight tool, which parses the C++ headers in your code base to then generate C++ code which you can use in your program. It has been build as a Final Degree project for the Balcheor's degree in [Videogame Design and Development](https://www.citm.upc.edu/ing/estudis/graus-videojocs/).

# What is reflection?

Briefly summarized, reflection data is the the information regarding the structure of objects in a program. For more information, feel free to check out the Memory(INSERT LINK) developed for this project, where you can also find insights on the development and internal structure of the tool.

# What can I use reflection for?

Reflection in C++, allows us to treat objects as containers, taking advantage of the time that we invest in structuring our data when it is time to use all of it as a single package. Take a look at some of the following examples:

- **Serialization**: Serialization code becomes compact and universal.
- **UI painting**: With a procedural UI system, such as [ImGui](https://github.com/ocornut/imgui), we could easily display pannels that display all the data within an object.
- **Scripting system**: If we wanted to build a C++ scripting system, such as the one featured by Unreal, we should surely need some kind of reflection system, since we need to know which varibles the user will want to set in the editor.
- **Networking**: When we send information through the net, we only get raw memory if we are using C++, and we need to spend time making sense of it. With serialization, this process could also be sped up.

As you can see, serialization is meant to make the coder's lives easier, saving time and leaving a cleaner and less verbose code.

# Want to get started?

If you like what you just heard, and would like to see yourself in the Mirror, head to the following page, where I will teach you [how to install and use the tool](https://github.com/Skyway666/TFG-investigation/wiki/Tool-usage).




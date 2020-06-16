# Installation

## Download

Start by downloading the latest [build avaliable](https://github.com/Skyway666/TFG-investigation/releases). 

![](https://github.com/Skyway666/TFG-investigation/blob/master/Wiki%20Images/Downloads%200.PNG)
_The image only indicates which of the links you need to click, you don't necesarily have to download the 0.2 version if there is a newer one by the time you read this_

If the link is not being downloaded, it might be because google chrome is detecting it as malicious software. Just click on the left arrow of the download tab and click "Keep", or go to your google chrome "Downloads" page (CNTRL + J) and click "Keep".

![](https://github.com/Skyway666/TFG-investigation/blob/master/Wiki%20Images/Download%201.PNG)
![](https://github.com/Skyway666/TFG-investigation/blob/master/Wiki%20Images/Download%202.PNG)

## Contents

If everything goes well, you should have a compressed file in your downloads folder named "Mirror vX.Y" (X and Y depend on the version of the build). Extract the contents of the .zip file:

This files are the ones needed for the library to work:

- Mirror.exe
- config.json

This files are useful tu understand how the tool needs to be configured, they are an example.

- /ParsedFiles/MyClass.h
- /ParsedFiles/MyOtherClass.h
- /GeneratedFiles

![](https://github.com/Skyway666/TFG-investigation/blob/master/Wiki%20Images/File%20placement.PNG)

If you want to, you can double click the Mirror.exe now, and make use of the tool for the first time. Notice how the "GeneratedFiles" folder, now contains two new files, with the reflection data needed for the objects in both "MyClass.h" and "MyOtherClass.h". 

## File placement

You could configure and use Mirror from the downloads folder, but that is surely not something that I recommend. Choose a folder that is near your project directory, from where it is easy to write a relative path to your .h folders, since you will need to do it later.

Both the "Mirror.exe" and "config.json" file MUST be placed in the same folder. 


Congratulations! You have successfully installed Mirror in your computer. Well done!

# Configuration

## Configuration file

The next step is configuring Mirror. In order to do so, you need to modify the "config.json" file. You can use any text editor, my personal recomendation however is [Visual Studio Code](https://code.visualstudio.com/). If you are not familiar with JSON, you can [learn it in 10 minutes](https://www.youtube.com/watch?v=iiADhChRriM). There are three parameters that you need to fill:

- **input-directory** (String): Relative path from the folder where Mirror is located to the folder where the .h files are located. Mirror will iterate the input folder and subfolders, through all the hierarchy, and attempt to parse the .h files to then generate the reflection library.

- **output-directory**(String): Relative path from the folder where Mirror is located to the folder where the "Reflection.h" and "Reflection.cpp", the files will be generated. This files contain all the code which can be used to enable reflection capabilities. It is really important that the folder specified as output-directory EXISTS, otherwise the tool won't be able to generate the files.

- **reflected-objects**(String array): This field needs to contain the name of the objects that the tool will generate reflection for.

When you download the build, the "config.json" is already defined to work with the example files provided. If you have issues understanding the configuration process, you can take a look at the example files along with the "config.json".

## Usage

Once the tool is configured, simply double click the Miror.exe executable, and your reflection files (Refletion.h and Reflection.cpp) will be generated. Add them into your project, and you can start using Mirror in your code base.

Have in mind that the generated files are only useful as long as the reflected objects are not modified. If you try to use an outdated version of the reflection files, the code will allways compile without problems, but you might run into undetermined behaviours in runtime (probably a crash).

When modifying the structure of reflected objects or creating new ones that need it, make sure to update your "config.json" (if needed) and then execute Mirror.exe again. This will overwrite your reflection files, you don't need to delete them yourself.

Ideally, you could generate a pipeline, where Mirror was automatically executed every time you recompile the project, so the reflection files are allways up to date, but that is up to you.


# What's next

Now that you have some code that you can use in your program, you might be wondering how to use it. For the next step in your reflective journy, be sure to check out the [documentation](https://github.com/Skyway666/TFG-investigation/wiki/Runtime-library), where you will discover all the functionalities of the library, helping you unleash the potential of Mirror!






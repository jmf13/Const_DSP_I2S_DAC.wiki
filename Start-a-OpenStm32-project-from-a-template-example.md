* create your new project folder in your workspace
* copy the template project folder, including src, inc and OpenStm32 data, inside that folder
* Edit in the .project file:
    + the <name>Name_of_your_project</name> field. 
    + Update also the path to the source files in that same .project file. I start to believe that using full path information instead of relative ones is easier and less risky to control the end result.
    + Update the names of the users files folder in <link> <name>User_Folder/User/main.c</name>
* Import your new project, using as an example the information in [Importing a STCubeMX generated project](http://www.openstm32.org/Importing+a+STCubeMX+generated+project?structure=Documentation)
* Update the links to the include headers in Project Properties: C/C++ General>Paths and Symbols>Includes tab>GNU C
* Update the links to the libraries in Project Properties: C/C++ General>Paths and Symbols> tab Library Paths
* Check the Resource>Linked resources>Linked resources tab
* in C/C++ Build, modify tab Refresh Policy to point to the right project
* Build your project
* Create a debug configuration according to [Importing a STCubeMX generated project](http://www.openstm32.org/Importing+a+STCubeMX+generated+project?structure=Documentation). I use the "Manual spec" option with ST-LinkV2 and SWD
* clean project and rebuild project

Note: in Cube examples, there is a Doc folder aside of the sources. There qre some links in the projects to this folder. It may be that not having the link OK can cause alarm messages when launching debugging
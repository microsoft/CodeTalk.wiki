## CodeTalk for Visual Studio
Download the C# code and build from visual studio. The code can be build and debugged from Visual Studio 2017 only. However the plugin can be installed in Visual Studio 2015 and 2017.

Note:
While running, if you get an error reading "Could not start a class library". Then you need to edit the project Debug properties to the following:

1. Go to Project Properties -> Debug pane.
2. In start action choose start external program and point it to devenv.exe (Visual studio application). This is found in \Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe
3. Add command line arguments as /rootSuffix Exp
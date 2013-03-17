# Compiling Assembly from Source

In order to compile Assembly from source, you will need the following:
* Visual Studio 2012 or above ([Visual Studio Express 2012 for Windows Desktop](http://www.microsoft.com/visualstudio/eng/downloads#d-express-windows-desktop) is available for free)
* [The Expression Blend SDK for .NET 4](http://www.microsoft.com/en-us/download/details.aspx?id=10801) (if Blend is not already installed)
* XDevkit.dll from the Xbox 360 SDK

### Registering XDevkit.dll with Visual Studio
Once you acquire XDevkit.dll from the Xbox 360 SDK, you will need to add it to the XBDMCommunicator project:

1. Find the "XBDMCommunicator" project in the Solution Explorer and expand it.

2. Right-click on the "References" folder and select "Add Reference..."

3. Click "Browse." Navigate to where your XDevkit.dll is located and select it.

4. Click OK to close the Reference Manager dialog.

5. If possible, try to avoid checking this change in.

(In a perfect world, we could just put XDevkit.dll in the same directory as the .csproj and use a relative path, but not everyone likes to do that for some reason...)
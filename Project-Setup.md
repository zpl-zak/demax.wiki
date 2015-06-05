# Project setup #
This guide describes how to setup development environment and create bootstrap scene.

## Prerequesities ##
* Visual Studio 2013 and higher
* GPU with OpenGL 3.3 support. (I strongly advise to update your drivers!)

## Steps ##
* 1. Clone/Fork your copy of the engine.
* 2. Open Demax.sln solution file.
* 3. Compile whole solution.
* 4. Create new console project.
* 5. Add references from OpenTK folder and from Demax/bin folder.
* 6. (Optional) Make your project depending on Demax project and set-up build order.
* 7. Create instance of Demax.CCore class.
* 8. Call RunWindowed method to set-up our window.
* 9. You could load startup level or create initial entity now.
* 10. Call start to run the beast.
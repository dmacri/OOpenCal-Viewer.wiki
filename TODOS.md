# todos (nice to have, optional)
1. Add widgets to rotate X,Y,Z as in the example: https://examples.vtk.org/site/Cxx/PolyData/CurvaturesAdjustEdges/
2. Improve speed of visualising data from OOpenCal without extra files, maybe use ZeroMQ? (**this can be scientific paper**). Add in-situ.
3. Refactoring of SceneWidget - separate functions to initialise everything, then to refresh 2D or 3D. Now we have multiple functions which are doing similar things
4. Calculate min/max for all steps
5. Add translations of the application
6. Add feature for substate to auto-calculation min&max for each step - it can be used for gradient of dynamic floor field
7. Resolve TODOs inside source code
8. Add application settings (saved between application lauches), e.g.: starting angle in 3D mode.
9. Add different time units to https://github.com/dmacri/OOpenCal-Viewer/pull/166 and also maybe use std::chrono?
10. Add contour line to 3D mode?
11. Extract `.ui` from `SubstatesDockWidget.h` and `SubstatesDockWidget.cpp`
12. Connect some logger e.g. https://github.com/gabime/spdlog
13. Profile code to find bottlenecks
14. Possibility of changing visualization of some cells. E.g. for crowd simulation add possibility of using people not squares. It can be done as plugin?
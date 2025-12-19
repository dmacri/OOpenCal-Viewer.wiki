# todos (nice to have, optional)
1. Add widgets to rotate X,Y,Z as in the example: https://examples.vtk.org/site/Cxx/PolyData/CurvaturesAdjustEdges/
2. Add dedicated widget to load directories (with checkboxes to enable compilation of module even if not necessarily, add possibility of connect to existing module, check include directories etc.)
3. Refactoring of SceneWidget - separate functions to initialise everything, then to refresh 2D or 3D. Now we have multiple functions which are doing similar things
4. Use more smart data container than `std::vector<std::vector<Cell>> SceneWidgetVisualizerTemplate::p;`, maybe something like [boost::multi_array](https://www.boost.org/doc/libs/latest/libs/multi_array/doc/user.html)
5. Add translations of the application
6. Add package manager which installs all dependencies, e.g. vcpkg which installs VTK
7. Resolve TODOs inside source code
8. Add application settings (saved between application lauches), e.g.: starting angle in 3D mode.
9. Correct rotations between VTK and QT - keep them always in sync
10. Add contour line to 3D mode?
11. Extract `.ui` from `SubstatesDockWidget.h` and `SubstatesDockWidget.cpp`
12. Connect some logger e.g. https://github.com/gabime/spdlog
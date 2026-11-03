# todos (nice to have, optional)
1. Extract `.ui` from `SubstatesDockWidget.h` and `SubstatesDockWidget.cpp`. Also similar situations.
2. Improve speed of visualising data from OOpenCal without extra files, maybe use ZeroMQ? (**this can be scientific paper**). Add in-situ.
3. Refactoring of SceneWidget - separate functions to initialise everything, then to refresh 2D or 3D. Now we have multiple functions which are doing similar things
4. Calculate min/max for all steps
5. Add translations of the application
6. Add feature for substate to auto-calculation min&max for each step - it can be used for gradient of dynamic floor field
7. Resolve TODOs inside source code
8. Add application settings (saved between application lauches), e.g.: starting angle in 3D mode.
9. Add contour line to 3D mode?
10. Connect some logger e.g. https://github.com/gabime/spdlog
11. Profile code to find bottlenecks
12. Possibility of changing visualization of some cells. E.g. for crowd simulation add possibility of using people not squares. It can be done as plugin?
# todos (nice to have, optinal)
1. Add widgets to rotate X,Y,Z as in the example: https://examples.vtk.org/site/Cxx/PolyData/CurvaturesAdjustEdges/
2. Add dedicated widget to load directories (with checkboxes to enable compilation of module even if not necessarily, add possibility of connect to existing module, check include directories etc.)
3. Refactoring of SceneWidget - separate functins to initialise everything, then to refresh 2D or 3D. Now we have multiple functions which are doing similar things
# HEVx Design and Roadmap

## Terminology
- IRISgl - Current version of IRIS based on OpenSceneGraph and OpenGL
- IRISvk - Proposed new version of IRIS based on Vulkan
- IRIS - API-agnostic version of IRIS
- IDEA - IRIS Development Environment for Applications

## High-Level Architecture Diagram
In the diagram below, the current HEV system is in blue, the new HEVx system is in red. Importantly, our ants are all built on top of IRIS using control commands and thus switching from IRISgl to IRISvk should be straightforward.
![Basic System Architecture](https://github.com/usnistgov/hevx/blob/master/docs/basic_system_architecture.png)

## Key Functionality in IRISgl
- iris::SceneGraph - the main renderer, uses osg::Viewer, manages scenegraph
- iris::Window - manages an actual window and graphics context
- iris::Pane - manages a camera and is attached to an iris::Window
- iris::Nav - manages the Nav scenegraph node
- DSO/setHeadWandMatrix - reads the tracking data and updates the scenegraph
- DSO/desktopWindow - manages the desktop and console 3D windows
- DSO/immersiveWindow - manages a CAVE window
- DSO/wandJoystickNav - updates the Nav scenegraph node based on user input

## Roadmap for IRISvk
1. Instrument IRISgl to record all control commands to a file. This file can
   then be consulted after running through all of the demos to see which
   control commands are being actively used.
   - Timeline: 1 month
   - Completed 2018-11-15
2. Implement Stage-1 IRISvk:
   - 3D Windows (both desktop and immersive)
     - 2018-12-06: 40% complete
   - Head Tracking
   - Limited set of control commands
   - Able to render basic scenes (i.e. likely no real scenegraph)
   - JSON for configuration (goal being to eliminate any hard-coded values)
     - 2018-12-06: 80% complete
   - Functionality tests
   - Timeline: 5 months
3. Implement Stage-2 IRISvk:
   - All functionality necessary for the concrete SRM demo to run
   - Rendering tests
   - Timeline: 9 months
4. Implement Stage-3 IRISvk:
   - Fully functional for all currently active demos.
   - All IDEA ants working.
   - Timeline: 12 months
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
[This is being tracked via projects](https://github.com/usnistgov/hevx/projects)

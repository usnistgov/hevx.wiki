HEVx VRPN Architecture
======================

## Current DTK-based architecture:
```
+-----+              +---------------------+                +------------------------+
| ART |---Ethernet-->| dtk-server (laptop) |---Ethernet--+->| dtk-client (cave host) |
+-----+              +---------------------+             |  +------------------------+
                                                         |
                                                         |  +------------------------+
                                                         +->| dtk-client (cave host) |
                                                         |  +------------------------+
```

## New VRPN-based architecture
```
+-----+              +----------------------+                +-------------------------+
| ART |---Ethernet-->| VRPN server (laptop) |---Ethernet--+->| VRPN client (cave host) |
+-----+              +----------------------+             |  +-------------------------+
                                |                         |
                                |                         |  +-------------------------+
                                |                         +->| VRPN client (cave host) |
                                V                         |  +-------------------------+
                     +---------------------+
                     | dtk server (laptop) |                +------------------------+
                     | legacy applications |---Ethernet--+->| dtk-client (cave host) |
                     +---------------------+             |  +------------------------+
```
- The main "server" will be the VRPN server running on the tracker laptop.
- VRPN clients (iris-viewer, Paraview) will communicate with the main server.
- A custom VRPN client that also updates DTK shared memory will run on the tracker laptop.
- Legacy applications will communicate with the dtk-server.

## Benefits

### VRPN over DTK
1. Changes to tracking / input devices are configuration changes **not** code changes.
2. Abstracts tracking and input devices behind generic API.
3. Cross-platform.

### No tracking laptop
1. Less latency (one fewer hop over Ethernet).
2. No laptop hardware problems.

## Issues
- [ ] Decide on how to implement DTK matrices (nav being the main one) into VRPN

## References
[VRPN](https://github.com/vrpn/vrpn/wiki)
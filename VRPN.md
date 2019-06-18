HEVx VRPN
=========

VRPN uses a server / client model. The server communicates over some endpoint
(typically a TCP port) with clients. The server is responsible for polling the
configured devices and communicating changes to the clients.

**Questions:**

1. Should the VRPN server be a separate process from iris-viewer?
2. If it is a separate process, should it be started independently and run
   continuously?

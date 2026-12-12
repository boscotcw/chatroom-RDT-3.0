# RDT 3.0 Chatroom

Multi-user chatroom implementing RDT 3.0, coded in C.

Programming assignment of HKUST course COMP4621 (Computer and Communication Networks). 

Supports one TCP server, multiple TCP clients, and UDP peer-to-peer group chat or private messaging. 

![Screenshot of GUI version chatroom running, both server-side and client-side](gui_screenshot.png)

## Overview

### Main features: 
- Server handles multiple clients with `poll()` and manages user information state and message broadcasting.
- Clients use threads to send commands and receive messages concurrently from the server and peers.
- Peer-to-peer direct messaging over UDP with a reliable data transfer protocol (RDT 3.0).

Other features include registration and login, user directory lookup, and offline message storage.



Please see [Project report.pdf](Project%20report.pdf) for more details.

# RDT 3.0 Chatroom

A multi-user chatroom written in C that combines a TCP client-server system with reliable peer-to-peer direct messaging over UDP.

The server uses poll() to handle multiple clients in a single process. Clients use POSIX threads to send input and receive server and peer messages concurrently. Direct messages between online users bypass the server and are sent peer-to-peer using an RDT 3.0-style protocol with message chunking, sequence numbers, acknowledgements, timeouts, retransmission, and reassembly.

This project was developed for HKUST COMP4621, Computer and Communication Networks.

![Screenshot of GUI version chatroom running, both server-side and client-side](gui_screenshot.png)

## Overview

### Main features: 
<!-- - Server handles multiple clients with `poll()` and manages user information state and message broadcasting.
- Clients use threads to send commands and receive messages concurrently from the server and peers.
- Peer-to-peer direct messaging over UDP with a reliable data transfer protocol (RDT 3.0). -->
- TCP server handling multiple simultaneous clients with `poll()`
- Username registration and login
- Server-broadcast group messages
- User directory showing registered users and their online/offline status
- Peer-to-peer direct messages over UDP
- RDT 3.0-style reliability for direct messages:
  - Messages are split into chunks of up to 1,024 bytes
  - Each chunk carries a sequence number
  - The receiver acknowledges chunks
  - The sender retransmits after a 500 ms timeout, up to 10 retries
  - The receiver reassembles chunks before displaying the message
- Offline message storage, delivered when the recipient logs in again
- Join and leave notifications

## Architecture
The system uses TCP and UDP for different jobs:

- TCP client-server channel: registration/login, user directory lookup, presence, group broadcast, and offline-message handling.
- UDP peer-to-peer channel: direct messages between online users. Because UDP does not guarantee delivery, the clients add reliability themselves using the RDT 3.0-style protocol described above.

Each client advertises the UDP port it is listening on when it registers with the server. When one user sends a direct message to another online user, the sender looks up the recipient's address and port from the directory, then sends the message directly to that peer.

If the recipient is offline, the server stores the message in a mailbox file named mailbox_<username>.txt in the server's working directory. Stored messages are delivered the next time that username logs in.

## Requirements
- Linux; developed and tested on Ubuntu
- GCC
- POSIX sockets, poll(), and pthreads
- ncurses development library

Native Windows is not supported because the implementation uses POSIX networking and threading APIs.

On Ubuntu, install the build dependencies with:

`sudo apt update`

`sudo apt install build-essential libncurses-dev`

## Build
Clone the repository and build the client and server from the repository root. 

`gcc -Wall -Wextra -o client client_skeleton.c -lncurses -lpthread`

`gcc -Wall -Wextra -o server server_skeleton.c -lncurses -lpthread`

This produces two executables: `./server` and `./client`.

## Run
Start the server first:

`./server`

Then start each client in a separate terminal. 

`./client`


Please see [Project report.pdf](Project%20report.pdf) for more details.

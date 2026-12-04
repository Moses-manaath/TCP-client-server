TCP Client and Server in C

Project Description

This project demonstrates basic TCP socket programming in C.

It contains two programs: a TCP client and a TCP server. The client connects to the server through port 8181, sends an HTTP request, and receives an HTTP response.

Project Structure

tcp-client-server/
├── tcp-client/
│   └── sockets.c
├── tcp-server/
│   └── sockets.c
├── .gitignore
└── README.md

Requirements

- C compiler (Clang or GCC)
- Linux or Termux environment

Compilation

Compile the TCP client:

cd tcp-client
clang -Wall -Wextra -Wpedantic sockets.c -o client

Compile the TCP server:

cd tcp-server
clang -Wall -Wextra -Wpedantic sockets.c -o server

Running the Programs

First, start the server:

./server

The server listens on port 8181.

Open another terminal and run the client:

./client

The client connects to the server, sends an HTTP GET request, and displays the response.

Expected Result

Server:

Listening on 0.0.0.0:8181
Client connected

Client:

Connected to server
HTTP/1.0 390 OK

The client also displays the HTTP response headers and response body.

Learning Objectives

- Understanding TCP sockets.
- Creating and configuring sockets.
- Binding a server to a network address and port.
- Listening for incoming connections.
- Accepting client connections.
- Sending and receiving data over TCP.

Author

Moses-manaath

Note

This is a learning project developed to practise TCP client-server communication using C.

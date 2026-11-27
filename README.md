# ChatServer

A small, console-based chat application written in Java. A TCP server accepts multiple clients, supports public and private messages, lists connected users, and appends chat events to a local history file.

## Project structure

```text
src/main/java/
├── Main.java                  # Starts the server or prompts for client connection details
├── client/ChatClient.java     # Connects to the server and reads/writes console messages
├── model/ChatMessage.java     # Chat message data, formatting, timestamp, and type
└── server/
    ├── ChatServer.java        # Accepts connections and coordinates chat operations
    ├── ClientHandler.java     # Handles one connected user's input and commands
    ├── MessageBroadcast.java  # Sends messages to all clients or one user
    └── ChatHistory.java       # Appends messages to the history file
```

The server writes history to `src/main/chat_history.txt`. The root-level `chat_history.txt` is also present in the repository, but is not the path configured by the server.

## How it works

1. `Main` starts a server on port `9090` when given the `server` argument. Without that argument, it prompts for a username, server host, and port (default host `localhost`, default port `9090`) and starts a client.
2. The server accepts each TCP connection and runs a `ClientHandler` for it on a thread from a cached thread pool. The handler requests a username; blank and already-connected names are rejected (matching is case-insensitive).
3. A client's regular text is broadcast to the other connected users. `/msg` sends a private message, `/list` shows connected usernames, and `/quit` disconnects.
4. Messages are represented by `ChatMessage`, which adds a timestamp and message type. Broadcast and system messages are appended to the history file; private messages are saved when delivered.

## Build and run

The Maven project is configured for Java 27. From the project root, build it with:

```bash
mvn package
```

Start the server in one terminal:

```bash
java -cp target/classes Main server
```

Start one or more clients in separate terminals:

```bash
java -cp target/classes Main
```

Enter the same host and port used by the server. In the chat, use:

```text
/list
/msg <username> <message>
/quit
```

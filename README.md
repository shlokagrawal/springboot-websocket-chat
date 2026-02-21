# Chat Application

A real-time, group chat application built with **Spring Boot** and **WebSockets**, styled like WhatsApp. Users can join a shared chat room, send messages, and see live join/leave notifications — all without any page reloads.

## Tech Stack

| Layer      | Technology                                |
|------------|-------------------------------------------|
| Backend    | Java 17, Spring Boot 3.2.1                |
| WebSocket  | Spring WebSocket, STOMP protocol, SockJS  |
| Frontend   | HTML5, CSS3, Vanilla JavaScript           |
| Build Tool | Apache Maven (Maven Wrapper included)     |
| Utilities  | Project Lombok                            |

## Features

- Real-time messaging via WebSockets (with SockJS fallback for older browsers)
- Join/leave event notifications broadcast to all connected users
- Color-coded user avatars based on username
- Responsive design — works on desktop, tablet, and mobile
- Stateless and in-memory — no database required

## Project Structure

```
chat-application/
├── src/
│   ├── main/
│   │   ├── java/com/shlok/chatapplication/
│   │   │   ├── ChatApplication.java          # Spring Boot entry point
│   │   │   ├── chat/
│   │   │   │   ├── ChatController.java       # STOMP message handlers
│   │   │   │   ├── ChatMessage.java          # Message model
│   │   │   │   └── MessageType.java          # Enum: CHAT, JOIN, LEAVE
│   │   │   └── config/
│   │   │       ├── WebSocketConfig.java      # WebSocket/STOMP configuration
│   │   │       └── WebSocketEventListener.java # Disconnect event handler
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   │           ├── index.html                # Single-page UI
│   │           ├── css/main.css
│   │           └── js/main.js
│   └── test/
│       └── java/com/shlok/chatapplication/
│           └── ChatApplicationTests.java
├── pom.xml
├── mvnw / mvnw.cmd
└── README.md
```

## How It Works

1. A user visits the application and enters a username.
2. The client opens a SockJS/STOMP connection to the `/ws` endpoint.
3. The client subscribes to `/topic/public` and sends a **JOIN** event.
4. All connected clients receive the JOIN notification in real-time.
5. Users send messages, which are broadcast to `/topic/public` by the server.
6. When a user closes the tab, the server detects the disconnect and broadcasts a **LEAVE** event.

### WebSocket Endpoints

| Endpoint                  | Description                          |
|---------------------------|--------------------------------------|
| `/ws`                     | STOMP handshake (with SockJS)        |
| `/app/chat.sendMessage`   | Send a chat message                  |
| `/app/chat.addUser`       | Register username for the session    |
| `/topic/public`           | Subscription topic for all messages  |

## Prerequisites

- Java 17 or later
- Maven 3.6+ (or use the included `mvnw` wrapper)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/shlokagrawal/chat-application.git
cd chat-application
```

### 2. Build and run

**Using the Maven wrapper (recommended):**

```bash
# macOS/Linux
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

**Or with a locally installed Maven:**

```bash
mvn spring-boot:run
```

### 3. Open the app

Navigate to [http://localhost:8080](http://localhost:8080) in your browser. Open multiple tabs to simulate multiple users chatting in real-time.

## Running Tests

```bash
./mvnw test
```

## Building a JAR

```bash
./mvnw package
java -jar target/chat-application-0.0.1-SNAPSHOT.jar
```

## Configuration

The application runs on port `8080` by default. To change this, add the following to `src/main/resources/application.properties`:

```properties
server.port=8081
```

## Author

**Shlok Agrawal**
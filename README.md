# Realtime WebSocket Notifications

Production-ready Spring Boot application for real-time, user-targeted notifications over WebSocket/STOMP. Features user-specific queues, simple subscription APIs, and a minimal HTML client for testing.

## Overview

- Real-time server-to-client push using WebSocket/STOMP
- Per-user delivery via `/user/queue/notifications`
- Simple REST endpoints to manage subscriptions and publish channel events
- MongoDB integration (repositories defined, persistence toggled in code)

Entry point: [`com.developersuraj.realtimenotifications.RealTimeNotificationsApplication`](src/main/java/com/developersuraj/realtimenotifications/RealTimeNotificationsApplication.java)

## Architecture

- WebSocket/STOMP config: [`com.developersuraj.realtimenotifications.config.WebSocketConfig`](src/main/java/com/developersuraj/realtimenotifications/config/WebSocketConfig.java)
  - Endpoint: `/ws` (SockJS enabled)
  - Broker: `/topic`, `/queue`
  - User destination prefix: `/user`
  - Principal mapping via STOMP `login` header
- REST controllers:
  - Subscriptions: [`com.developersuraj.realtimenotifications.controller.SubscriptionController`](src/main/java/com/developersuraj/realtimenotifications/controller/SubscriptionController.java)
  - Notifications: [`com.developersuraj.realtimenotifications.controller.NotificationController`](src/main/java/com/developersuraj/realtimenotifications/controller/NotificationController.java)
- Services:
  - Notifications: [`com.developersuraj.realtimenotifications.service.NotificationService`](src/main/java/com/developersuraj/realtimenotifications/service/NotificationService.java)
  - Subscriptions: [`com.developersuraj.realtimenotifications.service.SubscriptionService`](src/main/java/com/developersuraj/realtimenotifications/service/SubscriptionService.java)
  - WebSocket events: [`com.developersuraj.realtimenotifications.service.WebSocketEventListener`](src/main/java/com/developersuraj/realtimenotifications/service/WebSocketEventListener.java)
- Data layer:
  - [`com.developersuraj.realtimenotifications.repo.SubscriptionRepo`](src/main/java/com/developersuraj/realtimenotifications/repo/SubscriptionRepo.java)
  - [`com.developersuraj.realtimenotifications.repo.NotificationRepository`](src/main/java/com/developersuraj/realtimenotifications/repo/NotificationRepository.java)
- DTOs:
  - [`com.developersuraj.realtimenotifications.dto.SubscriptionRequest`](src/main/java/com/developersuraj/realtimenotifications/dto/SubscriptionRequest.java)
  - [`com.developersuraj.realtimenotifications.dto.ChannelEvent`](src/main/java/com/developersuraj/realtimenotifications/dto/ChannelEvent.java)
  - [`com.developersuraj.realtimenotifications.dto.NotificationDto`](src/main/java/com/developersuraj/realtimenotifications/dto/NotificationDto.java)
  - [`com.developersuraj.realtimenotifications.dto.Subscription`](src/main/java/com/developersuraj/realtimenotifications/dto/Subscription.java)
  - [`com.developersuraj.realtimenotifications.dto.Nofitication`](src/main/java/com/developersuraj/realtimenotifications/dto/Nofitication.java)
  - [`com.developersuraj.realtimenotifications.dto.Channel`](src/main/java/com/developersuraj/realtimenotifications/dto/Channel.java)
  - [`com.developersuraj.realtimenotifications.dto.User`](src/main/java/com/developersuraj/realtimenotifications/dto/User.java)

Client UI: [src/main/resources/static/index.html](src/main/resources/static/index.html)  
Config: [src/main/resources/application.properties](src/main/resources/application.properties)  
Build: [pom.xml](pom.xml)

## Prerequisites

- Java 21
- MongoDB running at `localhost:27017` (default DB: `test`)
- Port `8080` available

## Setup

- Install dependencies offline:
  
  ```bash
  ./mvnw -q dependency:go-offline
  ```

- Configure application properties:
  - Edit [src/main/resources/application.properties](src/main/resources/application.properties)

## Build & Run

```bash
# Windows (PowerShell / CMD)
./mvnw.cmd spring-boot:run

# macOS/Linux
./mvnw spring-boot:run
```

Access demo UI: http://localhost:8080/index.html  
Or open [src/main/resources/static/index.html](src/main/resources/static/index.html) directly.

## How It Works

- The client connects to `/ws` (SockJS) and sets STOMP `login` header to the numeric userId.
- [`com.developersuraj.realtimenotifications.config.WebSocketConfig`](src/main/java/com/developersuraj/realtimenotifications/config/WebSocketConfig.java) maps that header to a `Principal`.
- Server sends per-user messages via [`NotificationService.convertAndSendToUser`](src/main/java/com/developersuraj/realtimenotifications/service/NotificationService.java).
- Client listens on `/user/queue/notifications`.

## API

- Subscribe a user to a channel:
  
  ```bash
  # POST /api/subscriptions/subscribe
  curl -X POST http://localhost:8080/api/subscriptions/subscribe \
    -H "Content-Type: application/json" \
    -d '{"userId":1,"channelId":42}'
  ```

  Payload: [`com.developersuraj.realtimenotifications.dto.SubscriptionRequest`](src/main/java/com/developersuraj/realtimenotifications/dto/SubscriptionRequest.java)

- Publish a channel event (broadcast to subscribers):

  ```bash
  # POST /api/notifications/publish
  curl -X POST http://localhost:8080/api/notifications/publish \
    -H "Content-Type: application/json" \
    -d '{"channelId":42,"videoId":"abc123","videoTitle":"Intro to WebSockets"}'
  ```

  Payload: [`com.developersuraj.realtimenotifications.dto.ChannelEvent`](src/main/java/com/developersuraj/realtimenotifications/dto/ChannelEvent.java)

## End-to-End Demo

1. Start the server.
2. Open http://localhost:8080/index.html.
3. Enter userId `1` and click “Connect.”
4. Subscribe user `1` to channel `42`:
   - Use the subscribe API (see above).
5. Publish a channel event on `42`:
   - Use the publish API.
6. The UI should display: `"[Channel 42] New video: Intro to WebSockets"`.

## Testing

- Basic context test: [`com.developersuraj.realtimenotifications.RealTimeNotificationsApplicationTests`](src/test/java/com/developersuraj/realtimenotifications/RealTimeNotificationsApplicationTests.java)

```bash
./mvnw test
```

## Implementation Notes

- Persistence for notifications is present but commented in [`com.developersuraj.realtimenotifications.service.NotificationService`](src/main/java/com/developersuraj/realtimenotifications/service/NotificationService.java). Enable to record delivery state.
- Allowed origins for WebSocket are currently `*`. Adjust in [`com.developersuraj.realtimenotifications.config.WebSocketConfig`](src/main/java/com/developersuraj/realtimenotifications/config/WebSocketConfig.java).
- Mongo repositories:
  - [`com.developersuraj.realtimenotifications.repo.SubscriptionRepo`](src/main/java/com/developersuraj/realtimenotifications/repo/SubscriptionRepo.java)
  - [`com.developersuraj.realtimenotifications.repo.NotificationRepository`](src/main/java/com/developersuraj/realtimenotifications/repo/NotificationRepository.java)

## Roadmap

- Authentication and session management
- Durable delivery and read receipts
- Topic-based broadcasting with fine-grained permissions
- Integration tests for WebSocket messaging

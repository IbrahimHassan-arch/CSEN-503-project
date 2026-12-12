**Real-Time Messaging System (CSEN 503)**  
Spring Boot microservices: phones and laptops chat in real time over Wi-Fi, with offline sync, no lost and no duplicated messages, and live server metrics.  
| | | |  
|-|-|-|  
| **Part** | **Port** | **What it does** |   
| api-gateway | **8080** | The only port clients use. Routes REST and WebSocket, serves the mobile web client (/) and the metrics page (/metrics.html) |   
| identity-service | 8081 | Register, login (BCrypt), JWT issuing, user lookup/search |   
| chat-core-service | 8082 | Conversations, membership authorization, idempotent send, per-conversation sequence numbers, history/offline sync, transactional outbox + RabbitMQ publisher |   
| realtime-gateway | 8083 | STOMP over WebSocket: JWT on CONNECT, subscription authorization, live push from RabbitMQ, connection and latency metrics |   
| common |   | Shared JWT verification rules and one JSON error format |   
| infra/ |   | Docker Compose: PostgreSQL (databases) and RabbitMQ (live delivery) |   
| tools/Bench.java |   | Performance harness for the report |   
| docs/ |   | Architecture, protocol design, test plan, report outline |   
   
**Requirements**  
- IntelliJ IDEA (Community or Ultimate) and JDK 17+ (IntelliJ can download one)  
- **Docker Desktop**: runs PostgreSQL (stores users and messages, so data survives restarts) and RabbitMQ (live delivery)  
**First run**  
1. Start PostgreSQL and RabbitMQ: docker compose -f infra/docker-compose.yml up -d (do not use down -v before a demo: it deletes the data)  
2. **File > Open** this folder (the one with the root pom.xml), Open as Project, Trust, wait for the Maven import. Set the SDK to JDK 17+ if asked.  
3. Top-right run configurations: pick **Run All Services** and click Run. (If the list is empty, run the four *Application classes yourself: IdentityServiceApplication, ChatCoreApplication, RealtimeGatewayApplication, ApiGatewayApplication.)  
4. Open **http://localhost:8080**, create two accounts in two browser windows (use a private window for the second), start a chat, and talk.  
5. Metrics: http://localhost:8080/metrics.html  
Health checks: http://localhost:8081|8082|8083|8080/actuator/health. (Other URLs on 8081-8083 answer 401 on purpose: they need a token.)  
**Use it from phones**  
1. Phone and laptop on the same Wi-Fi.  
2. Windows: allow the gateway port through the firewall (PowerShell as Administrator):  
 New-NetFirewallRule -DisplayName "Messaging 8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow -Profile Private  
   
 (Make the Wi-Fi a *Private* network, or use -Profile Any.)  
3. Laptop IP: ipconfig, the IPv4 address of the Wi-Fi adapter (for example 192.168.1.23).  
4. Phone browser: http://192.168.1.23:8080. Only 8080 needs to be reachable; the other services are called by the gateway on the laptop.  
5. REST-only mode (Protocol A without WebSocket, for demos): http://192.168.1.23:8080/?mode=rest.  
**Database**  
Identity and Chat Core run on PostgreSQL through their IntelliJ run configurations (SPRING_PROFILES_ACTIVE=postgres, already set in .run/). If you run them from a terminal instead, set the same variable. Data survives restarts. The tests use in-memory H2, so mvn test needs no database.  
PostgreSQL is published on **host port 5433** (container port 5432), because 5432 is often reserved or taken on Windows. The run configurations already set POSTGRES_PORT=5433; from a terminal set the same variable. If you create a .env with a different POSTGRES_PASSWORD, set POSTGRES_PASSWORD to the same value for the services too.  
Look at the data: docker exec -it infra-postgres-1 psql -U messaging_app -d chat_db (use identity_db for users), or any SQL client on localhost:5433, user messaging_app, password messaging_dev_password.  
**API summary**  
Identity (:8081) and Chat Core (:8082), also reachable through :8080  
| | | |  
|-|-|-|  
| **Method + path** | **Auth** | **Notes** |   
| POST /api/auth/register | public | {username, email, password, displayName?} -> 201 |   
| POST /api/auth/login | public | {username (or e-mail), password} -> {accessToken, userId, ...} |   
| GET /api/users/me, /api/users/{id}, /api/users/search?q= | JWT | profiles and search |   
| POST /api/conversations/private | JWT | {targetUserId}; 201 new, 200 if it existed |   
| POST /api/conversations/group | JWT | {name, memberIds[]} |   
| GET /api/conversations | JWT | your conversations, newest activity first |   
| GET /api/conversations/{id}/messages?after=0&limit=50 | JWT | ordered history; reuse nextAfter as the next after |   
| GET /api/conversations/{id}/membership | JWT | 204 if member, 403/404 otherwise |   
| POST /api/messages | JWT | {clientMessageId, conversationId, content}; 201 first time, 200 on retry |   
| GET /api/realtime/metrics, /api/admin/metrics | JWT | live numbers for metrics.html |   
   
WebSocket: ws://localhost:8080/ws (STOMP 1.2). Frames and rules are in docs/protocol-design.md.  

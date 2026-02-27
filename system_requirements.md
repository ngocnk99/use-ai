**📋 TÀI LIỆU YÊU CẦU HỆ THỐNG**

**Social Dating Application -- API Server**

NestJS + TypeScript + MariaDB + Redis + Socket.IO

---

**Thông tin** **Chi tiết**

---

Phiên bản v1.0.0

Ngày tạo 27/2/2026

Tech Stack NestJS · TypeScript · MariaDB · Redis ·
Socket.IO

Scale mục tiêu \< 100,000 người dùng

Môi trường Production-ready, RESTful API + WebSocket

Tài liệu API Swagger / OpenAPI 3.0

---

**1. TỔNG QUAN HỆ THỐNG**

**1.1 Mô tả**

Server API cho ứng dụng mạng xã hội kiểu hẹn hò (dating social app), tập
trung vào tính năng nhắn tin realtime 1-1. Hệ thống được xây dựng trên
NestJS với TypeScript, sử dụng MariaDB làm cơ sở dữ liệu chính, Redis
cho cache và pub/sub, Socket.IO cho giao tiếp realtime.

Server KHÔNG xử lý upload/lưu trữ media. Tất cả URL ảnh (avatar, photos,
post images) được lưu dưới dạng CDN URL string trong database.

**1.2 Kiến trúc tổng thể**

---

**Layer** **Technology** **Vai trò**

---

API Layer NestJS + TypeScript REST API + WebSocket Gateway

Documentation Swagger / OpenAPI 3.0 API docs tự động từ decorators

Database MariaDB Lưu trữ dữ liệu chính, dùng
(MySQL-compatible) TypeORM

Cache / Session Redis Cache hot data, Socket session,
Rate limit

Realtime Socket.IO (ws Chat realtime, Presence,
adapter) Notifications

Auth JWT (Access + Refresh Stateless auth, multi-provider
Token)

Media External CDN (3rd Server chỉ lưu URL, không xử lý
party) upload

ORM TypeORM Entity mapping, Migration, Query
builder

---

**1.3 Constraint & Non-functional Requirements**

---

**Yêu cầu** **Chỉ tiêu** **Ghi chú**

---

Concurrent users \~10,000 Socket connections đồng thời
(online)

Max registered users \< 100,000 Scale không cần
microservices

API response time (P95) \< 300ms Với cache đã warm

Message delivery \< 500ms Realtime chat E2E
latency

JWT Access Token TTL 15 phút Short-lived for security

JWT Refresh Token TTL 30 ngày Stored in Redis + DB

Rate limit (chat) 60 msg/phút/user Chống spam

Rate limit (API) 200 req/phút/user General endpoints

Database connections 20-50 connections MariaDB connection pool
pool

Redis memory limit 512MB - 2GB Tuỳ scale

---

**2. CẤU TRÚC MODULE (NestJS)**

**2.1 Danh sách Module**

---

**Module** **Chức năng chính** **Endpoints/Gateway**

---

AuthModule Đăng ký, đăng nhập, refresh POST /auth/\*
token, social auth

UsersModule CRUD profile, photos, GET/PUT /users/\*
settings, presence

FollowModule Follow/Unfollow, danh sách POST/DELETE /follows/\*
following/followers

PostsModule Tạo/xoá bài đăng (text + GET/POST/DELETE
image URLs) /posts/\*

FeedModule Newsfeed: all posts + GET /feed/\*
following posts

LikesModule Like/Unlike bài đăng, đếm POST/DELETE /likes/\*
like

CommentsModule Comment 2 cấp trên bài đăng GET/POST/DELETE
/comments/\*

MessagesModule Lịch sử tin nhắn, GET /messages/\*
conversation list

ChatGateway Realtime chat qua Socket.IO ws://\... (events)

SearchModule Tìm kiếm user theo filter GET /search/\*
(country, age, gender\...)

NotificationsModule Push notification realtime WS events
qua socket

---

**2.2 Cấu trúc thư mục**

> src/
>
> ├── auth/
>
> │ ├── auth.module.ts
>
> │ ├── auth.controller.ts
>
> │ ├── auth.service.ts
>
> │ ├── strategies/ \# JWT, Local strategy
>
> │ ├── guards/ \# JwtAuthGuard, LocalAuthGuard
>
> │ └── dto/
>
> ├── users/
>
> │ ├── users.module.ts
>
> │ ├── users.controller.ts
>
> │ ├── users.service.ts
>
> │ ├── entities/user.entity.ts
>
> │ └── dto/
>
> ├── posts/ \# Tương tự structure
>
> ├── feed/
>
> ├── follows/
>
> ├── likes/
>
> ├── comments/
>
> ├── messages/
>
> ├── chat/
>
> │ ├── chat.gateway.ts \# Socket.IO Gateway
>
> │ └── chat.service.ts
>
> ├── search/
>
> ├── notifications/
>
> ├── common/
>
> │ ├── decorators/
>
> │ ├── interceptors/
>
> │ ├── filters/
>
> │ └── pipes/
>
> ├── config/ \# env config, typeorm config
>
> ├── database/
>
> │ └── migrations/
>
> └── main.ts

**3. DATABASE SCHEMA (MariaDB)**

**3.1 Bảng users**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK, AUTO_INCREMENT User ID

uuid VARCHAR(36) UNIQUE, NOT NULL Public UUID (dùng ở
API)

name VARCHAR(100) NOT NULL Tên hiển thị

email VARCHAR(255) UNIQUE, NULL Email (NULL nếu chỉ
social login)

password_hash VARCHAR(255) NULL bcrypt hash, NULL
nếu social-only

gender ENUM(male,female,other) NOT NULL Giới tính

birthday DATE NULL Ngày sinh

country VARCHAR(100) NULL

city VARCHAR(100) NULL

description TEXT NULL Bio/About me

looking_for JSON NULL Mảng string goals

traits JSON NULL Personality traits

hobbies JSON NULL Sở thích

language VARCHAR(10) DEFAULT \"en\" Ngôn ngữ

avatar VARCHAR(512) NULL CDN URL avatar

photos JSON NULL Mảng CDN URL ảnh
profile

is_online TINYINT(1) DEFAULT 0 Online status

last_seen_at DATETIME NULL Lần online cuối

is_active TINYINT(1) DEFAULT 1 Tài khoản active

created_at DATETIME NOT NULL

updated_at DATETIME NOT NULL

---

**3.2 Bảng user_social_accounts**

Cho phép 1 user đăng nhập bằng nhiều provider (email, google,
facebook\...).

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

user_id BIGINT UNSIGNED FK users.id

provider VARCHAR(50) NOT NULL google, facebook,
apple\...

provider_id VARCHAR(255) NOT NULL ID từ social
provider

email VARCHAR(255) NULL Email từ provider

created_at DATETIME NOT NULL

---

Index: UNIQUE(provider, provider_id)

**3.3 Bảng refresh_tokens**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

user_id BIGINT UNSIGNED FK users.id, INDEX

token_hash VARCHAR(255) UNIQUE, NOT NULL SHA256 của token

device_info VARCHAR(500) NULL User-Agent / device

expires_at DATETIME NOT NULL

revoked_at DATETIME NULL NULL = còn hiệu lực

created_at DATETIME NOT NULL

---

**3.4 Bảng posts**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK, AUTO_INCREMENT

user_id BIGINT UNSIGNED FK users.id, INDEX

content TEXT NULL Nội dung text

images JSON NULL Mảng CDN URL, tối
đa 10 ảnh

likes_count INT UNSIGNED DEFAULT 0 Cached counter

comments_count INT UNSIGNED DEFAULT 0 Cached counter

is_deleted TINYINT(1) DEFAULT 0 Soft delete

created_at DATETIME NOT NULL INDEX cho feed
ordering

updated_at DATETIME NOT NULL

---

**3.5 Bảng post_likes**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

post_id BIGINT UNSIGNED FK posts.id

user_id BIGINT UNSIGNED FK users.id

created_at DATETIME NOT NULL

---

Index: UNIQUE(post_id, user_id)

**3.6 Bảng comments**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

post_id BIGINT UNSIGNED FK posts.id, INDEX

user_id BIGINT UNSIGNED FK users.id

parent_id BIGINT UNSIGNED FK comments.id, NULL = cấp 1, có
NULL giá trị = cấp 2

content TEXT NOT NULL

is_deleted TINYINT(1) DEFAULT 0 Soft delete

created_at DATETIME NOT NULL

updated_at DATETIME NOT NULL

---

Lưu ý: parent_id chỉ trỏ đến comment cấp 1 (không đệ quy thêm).
Validation: nếu parent_id được set thì parent đó phải có parent_id =
NULL.

**3.7 Bảng follows**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

follower_id BIGINT UNSIGNED FK users.id Người follow

following_id BIGINT UNSIGNED FK users.id Người được follow

created_at DATETIME NOT NULL

---

Index: UNIQUE(follower_id, following_id). Index riêng: follower_id,
following_id.

**3.8 Bảng conversations**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

user1_id BIGINT UNSIGNED FK users.id user1_id \<
user2_id (enforce)

user2_id BIGINT UNSIGNED FK users.id

last_message_id BIGINT UNSIGNED FK messages.id, Tin nhắn mới nhất
NULL

last_activity_at DATETIME INDEX Sắp xếp danh sách
chat

created_at DATETIME NOT NULL

---

Index: UNIQUE(user1_id, user2_id). Luôn store với user1_id \< user2_id
để tránh duplicate.

**3.9 Bảng messages**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

conversation_id BIGINT UNSIGNED FK, INDEX

sender_id BIGINT UNSIGNED FK users.id

type ENUM(text, image, NOT NULL Loại tin nhắn
emoji, sticker)

content TEXT NULL Nội dung text

media_url VARCHAR(512) NULL CDN URL nếu type =
image

is_read TINYINT(1) DEFAULT 0

read_at DATETIME NULL

is_deleted TINYINT(1) DEFAULT 0 Soft delete

created_at DATETIME NOT NULL, INDEX

---

**3.10 Bảng notifications**

---

**Column** **Type** **Constraint** **Mô tả**

---

id BIGINT UNSIGNED PK

user_id BIGINT UNSIGNED FK users.id, INDEX Người nhận
notification

type VARCHAR(50) NOT NULL like, comment,
follow, message

actor_id BIGINT UNSIGNED FK users.id Người trigger
action

entity_type VARCHAR(50) NULL post, comment,
message\...

entity_id BIGINT UNSIGNED NULL ID của entity liên
quan

is_read TINYINT(1) DEFAULT 0

created_at DATETIME NOT NULL

---

**4. AUTHENTICATION & AUTHORIZATION**

**4.1 Luồng đăng ký / đăng nhập**

**Email + Password**

- POST /auth/register -- Tạo tài khoản với email + password (bcrypt,
  cost 12)

- POST /auth/login -- Trả về access_token (JWT, 15 phút) +
  refresh_token (JWT, 30 ngày)

- Refresh token được lưu hash (SHA-256) vào bảng refresh_tokens và
  Redis

- POST /auth/refresh -- Dùng refresh_token để lấy access_token mới

- POST /auth/logout -- Revoke refresh_token hiện tại

- POST /auth/logout-all -- Revoke tất cả refresh_token của user (đăng
  xuất mọi thiết bị)

**Social Login (via external auth server)**

Server của bạn KHÔNG gọi trực tiếp Google/Facebook OAuth. Một auth
server riêng biệt xử lý OAuth flow và gọi endpoint này:

- POST /auth/social -- Nhận payload từ external auth server

Request body từ external server:

> {
>
> \"provider\": \"google\", // google \| facebook \| apple \| \...
>
> \"provider_id\": \"1234567890\", // ID từ provider
>
> \"email\": \"user@gmail.com\", // optional
>
> \"name\": \"Nguyen Van A\" // optional
>
> }

Logic xử lý:

1.  Tìm trong user_social_accounts với (provider, provider_id)

2.  Nếu tìm thấy → login, trả về tokens

3.  Nếu không tìm thấy, check email có tồn tại → link tài khoản existing

4.  Nếu hoàn toàn mới → tạo user mới + social account

5.  Trả về { access_token, refresh_token, is_new_user }

**4.2 JWT Payload**

> {
>
> \"sub\": \"uuid-của-user\",
>
> \"userId\": 12345,
>
> \"email\": \"user@example.com\",
>
> \"iat\": 1700000000,
>
> \"exp\": 1700000900
>
> }

**4.3 Redis Key Patterns cho Auth**

---

**Key Pattern** **Value** **TTL** **Mục đích**

---

auth:refresh:{token_hash} userId 30d Validate refresh token
nhanh

auth:blacklist:{jti} 1 15m Blacklist access token đã
logout

auth:otp:{email} otp_code 5m Nếu có OTP sau này

---

**5. API ENDPOINTS**

**5.1 Auth**

---

**Method** **Endpoint** **Auth** **Mô tả**

---

POST /auth/register Public Đăng ký email + password

POST /auth/login Public Đăng nhập email + password

POST /auth/social Internal Social login từ external server
key

POST /auth/refresh Public Làm mới access token

POST /auth/logout JWT Đăng xuất thiết bị hiện tại

POST /auth/logout-all JWT Đăng xuất tất cả thiết bị

---

**5.2 Users & Profile**

---

**Method** **Endpoint** **Auth** **Mô tả**

---

GET /users/me JWT Lấy profile của chính mình

PUT /users/me JWT Cập nhật profile

PUT /users/me/avatar JWT Cập nhật CDN URL avatar

PUT /users/me/photos JWT Cập nhật danh sách CDN URL photos

GET /users/:uuid JWT Xem profile người khác

GET /users/:uuid/posts JWT Danh sách bài đăng của user

GET /users/:uuid/followers JWT Danh sách followers

GET /users/:uuid/following JWT Danh sách đang follow

---

**5.3 Follow**

---

**Method** **Endpoint** **Auth** **Mô tả**

---

POST /follows/:uuid JWT Follow một user

DELETE /follows/:uuid JWT Unfollow

GET /follows/check/:uuid JWT Kiểm tra đang follow không

---

**5.4 Posts & Feed**

---

**Method** **Endpoint** **Auth** **Mô tả**

---

POST /posts JWT Tạo bài đăng (text + image URLs)

DELETE /posts/:id JWT Xoá bài đăng (soft delete, owner
only)

GET /posts/:id JWT Xem chi tiết bài đăng

GET /feed?type=all&page=1 JWT Feed tất cả bài đăng (pagination)

GET /feed?type=following&page=1 JWT Feed chỉ người đang follow

POST /posts/:id/likes JWT Like bài đăng

DELETE /posts/:id/likes JWT Unlike

GET /posts/:id/comments JWT Danh sách comment (có
sub-comments)

POST /posts/:id/comments JWT Thêm comment (level 1 hoặc level 2)

DELETE /comments/:id JWT Xoá comment (soft delete, owner
only)

---

**5.5 Messages & Chat**

---

**Method** **Endpoint** **Auth** **Mô tả**

---

GET /messages/conversations JWT Danh sách conversations (sort
by last_activity)

GET /messages/conversations/:id JWT Lịch sử chat (cursor-based
pagination)

GET /messages/conversations/with/:uuid JWT Lấy/tạo conversation với user
X

PUT /messages/conversations/:id/read JWT Đánh dấu đã đọc

---

**5.6 Search**

---

**Method** **Endpoint** **Auth** **Mô tả**

---

GET /search/users JWT Tìm kiếm user với filters (query
params)

---

Query params của /search/users:

---

**Param** **Type** **Mô tả**

---

country string Lọc theo quốc gia

age_min number Tuổi tối thiểu

age_max number Tuổi tối đa

gender string male \| female \| other

looking_for string Filter theo looking_for value

online boolean Chỉ hiển thị user online

following boolean Chỉ hiển thị người đang follow

page number Trang (offset pagination)

limit number Số kết quả/trang, max 50

---

**5.7 Notifications**

---

**Method** **Endpoint** **Auth** **Mô tả**

---

GET /notifications JWT Lấy danh sách notifications
(cursor pagination)

PUT /notifications/read-all JWT Đánh dấu tất cả đã đọc

GET /notifications/unread-count JWT Số lượng chưa đọc

---

**6. REALTIME -- SOCKET.IO GATEWAY**

**6.1 Connection & Authentication**

Client kết nối Socket với JWT trong header hoặc query param:

> const socket = io(\"wss://api.example.com\", {
>
> auth: { token: \"Bearer \<access_token\>\" }
>
> });

Server side: ChatGateway dùng WsJwtGuard để validate token, lưu userId
vào socket.data. Khi connect thành công, server:

- Lưu socket.id vào Redis: online:{userId} → socket.id (TTL 24h)

- Join socket vào room cá nhân: user:{userId}

- Cập nhật users.is_online = true, last_seen_at

- Emit sự kiện user:online cho các user liên quan (following)

**6.2 Client → Server Events**

---

**Event** **Payload** **Mô tả**

---

chat:send { conversationId, type, Gửi tin nhắn
content, mediaUrl? }

chat:typing { conversationId, isTyping } Đang gõ / dừng gõ

chat:read { conversationId, Đánh dấu đã đọc đến tin
lastReadMessageId } nào

presence:ping {} Keep-alive presence,
emit 30s/lần

---

**6.3 Server → Client Events**

---

**Event** **Payload** **Mô tả**

---

chat:message { message object đầy đủ } Tin nhắn mới đến

chat:message:sent { messageId, tempId, Xác nhận server đã lưu
createdAt } message

chat:typing { conversationId, userId, Trạng thái đang gõ
isTyping }

chat:read { conversationId, userId, Phía kia đã đọc
lastReadMessageId }

notification:new { notification object } Notification mới (like,
comment, follow)

user:online { userId, isOnline, Trạng thái online/offline
lastSeenAt }

error { code, message } Lỗi socket

---

**6.4 Chat Flow (Message Delivery)**

6.  Client gửi event chat:send với tempId (client-generated ID để dedup)

7.  Server validate JWT, check conversation ownership

8.  Lưu message vào MariaDB (bảng messages)

9.  Cập nhật conversations.last_message_id, last_activity_at

10. Emit chat:message đến room user:{receiverId}

11. Emit chat:message:sent trả về sender với messageId thật và tempId

12. Nếu receiver offline → tạo notification record, có thể push FCM sau

**6.5 Presence Management**

---

**Redis Key** **Value** **TTL**

---

online:{userId} socketId 35 giây (reset khi ping)

socket:{socketId} userId 35 giây

---

Client phải gửi presence:ping mỗi 30 giây. Nếu key expire (user mất kết
nối đột ngột), cron job 1 phút/lần sẽ đồng bộ is_online về DB.

**7. REDIS CACHE STRATEGY**

---

**Key Pattern** **Value** **TTL** **Invalidate khi**

---

user:{userId}:profile JSON user object 10 phút User update profile

feed:all:page:{n} JSON array posts 2 phút Có post mới

feed:{userId}:following:page:{n} JSON array posts 3 phút User
follow/unfollow, có
post mới

post:{postId} JSON post object 5 phút Post update/delete,
like/comment count

post:{postId}:likes:count Integer 5 phút Khi like/unlike

conv:{convId}:messages:cursor:{c} JSON messages 5 phút Có message mới

search:users:{hash_params} JSON results 1 phút TTL tự expire

online:{userId} socketId 35 giây Presence ping /
disconnect

rate:{userId}:chat counter 1 phút Rolling window

rate:{userId}:api counter 1 phút Rolling window

notifications:{userId}:unread_count Integer 5 phút Notification mới /
read all

---

Cache Strategy: Cache-aside (lazy loading). Khi miss → query DB → set
cache. Khi write → invalidate related keys. Không dùng write-through cho
performance.

**8. DATA MODELS & DTO CHÍNH**

**8.1 User Response DTO**

> {
>
> \"id\": \"uuid-string\",
>
> \"name\": \"Qian\",
>
> \"gender\": \"female\",
>
> \"birthday\": \"1988-08-08\",
>
> \"age\": 36, // computed
>
> \"country\": \"China\",
>
> \"city\": \"Baise City\",
>
> \"description\": \"\...\",
>
> \"avatar\": \"https://cdn.example.com/\...\",
>
> \"photos\": \[\"https://\...\", \"https://\...\"\],
>
> \"goal\": \[\"get attention\", \"I am bored\"\],
>
> \"traits\": \[\"honest\", \"cheerful\"\],
>
> \"hobbies\": \[\"Nature\", \"Shopping\"\],
>
> \"language\": \"en\",
>
> \"isOnline\": true,
>
> \"lastSeenAt\": \"2024-01-01T08:00:00Z\",
>
> \"followersCount\": 120,
>
> \"followingCount\": 85,
>
> \"isFollowing\": true, // viewer đang follow user này không
>
> \"createdAt\": \"2024-01-01T00:00:00Z\"
>
> }

**8.2 Post Response DTO**

> {
>
> \"id\": 9876,
>
> \"author\": { \"id\": \"uuid\", \"name\": \"Dave\", \"avatar\":
> \"https://\...\" },
>
> \"content\": \"Everyone faces challenges\...\",
>
> \"images\": \[\"https://cdn\.../img1.jpg\"\],
>
> \"likesCount\": 18,
>
> \"commentsCount\": 5,
>
> \"isLiked\": false, // viewer đã like chưa
>
> \"createdAt\": \"2024-01-01T09:00:00Z\"
>
> }

**8.3 Comment Response DTO**

> {
>
> \"id\": 101,
>
> \"author\": { \"id\": \"uuid\", \"name\": \"Alice\", \"avatar\":
> \"\...\" },
>
> \"content\": \"Great post!\",
>
> \"parentId\": null, // null = cấp 1
>
> \"replies\": \[ // chỉ load nếu có request
>
> { \"id\": 102, \"author\": {\...}, \"content\": \"\...\",
> \"parentId\": 101 }
>
> \],
>
> \"createdAt\": \"2024-01-01T09:05:00Z\"
>
> }

**8.4 Message Response DTO**

> {
>
> \"id\": 5001,
>
> \"conversationId\": 12,
>
> \"sender\": { \"id\": \"uuid\", \"name\": \"Qinyun\", \"avatar\":
> \"\...\" },
>
> \"type\": \"text\", // text \| image \| emoji
>
> \"content\": \"Hi there!\",
>
> \"mediaUrl\": null,
>
> \"isRead\": true,
>
> \"readAt\": \"2024-01-01T09:01:00Z\",
>
> \"createdAt\": \"2024-01-01T09:00:57Z\"
>
> }

**9. SWAGGER / OPENAPI CONFIGURATION**

**9.1 Setup trong main.ts**

> const config = new DocumentBuilder()
>
> .setTitle(\"Social Dating API\")
>
> .setDescription(\"API documentation for social dating app\")
>
> .setVersion(\"1.0.0\")
>
> .addBearerAuth(
>
> { type: \"http\", scheme: \"bearer\", bearerFormat: \"JWT\" },
>
> \"JWT-auth\"
>
> )
>
> .addTag(\"auth\", \"Authentication endpoints\")
>
> .addTag(\"users\", \"User profile management\")
>
> .addTag(\"posts\", \"Posts and feed\")
>
> .addTag(\"messages\", \"Chat and messaging\")
>
> .addTag(\"search\", \"Search profiles\")
>
> .addTag(\"notifications\", \"User notifications\")
>
> .build();

**9.2 Decorators cần dùng**

---

**Decorator** **Dùng ở đâu** **Mục đích**

---

\@ApiTags() Controller Phân nhóm endpoint trong
Swagger UI

\@ApiBearerAuth(\"JWT-auth\") Controller / Route Hiển thị lock icon, yêu cầu JWT

\@ApiOperation() Route handler Mô tả endpoint

\@ApiResponse() Route handler Documenting response codes

\@ApiBody() Route handler Document request body

\@ApiQuery() Route handler Document query params

\@ApiParam() Route handler Document path params

\@ApiProperty() DTO class Document từng field của DTO

\@ApiHideProperty() DTO class Ẩn field nhạy cảm
(password_hash\...)

---

**10. ENVIRONMENT CONFIGURATION**

**10.1 .env Variables**

---

**Variable** **Example** **Mô tả**

---

NODE_ENV production

PORT 3000 Server port

DB_HOST localhost MariaDB host

DB_PORT 3306

DB_NAME social_app

DB_USER app_user

DB_PASSWORD \*\*\*

DB_POOL_SIZE 20 TypeORM connection pool

REDIS_HOST localhost

REDIS_PORT 6379

REDIS_PASSWORD \*\*\*

JWT_ACCESS_SECRET \*\*\* Secret for access token

JWT_REFRESH_SECRET \*\*\* Secret for refresh token

JWT_ACCESS_EXPIRES 15m

JWT_REFRESH_EXPIRES 30d

INTERNAL_API_KEY \*\*\* Key cho external auth server gọi
/auth/social

RATE_LIMIT_CHAT 60 msg/phút

RATE_LIMIT_API 200 req/phút

SWAGGER_ENABLED true Disable trong production nếu
muốn

---

**11. PAGINATION STRATEGY**

---

**Endpoint** **Strategy** **Lý do**

---

GET /feed Offset-based User thường browse từ trang 1,
(page, limit) SEO-friendly

GET /search/users Offset-based Cần jump đến trang cụ thể
(page, limit)

GET /messages/:convId Cursor-based Chat history load thêm khi
(before_id) scroll lên, tránh data shift

GET /notifications Cursor-based Real-time inserts, tránh
(before_id) skip/duplicate

GET Offset-based Comments không thay đổi nhanh
/posts/:id/comments (page, limit)

---

**11.1 Cursor Pagination Response Format**

> {
>
> \"data\": \[\...\],
>
> \"cursor\": {
>
> \"before\": 5001, // ID để load page trước
>
> \"hasMore\": true // còn data không
>
> }
>
> }

**11.2 Offset Pagination Response Format**

> {
>
> \"data\": \[\...\],
>
> \"pagination\": {
>
> \"page\": 1,
>
> \"limit\": 20,
>
> \"total\": 1250,
>
> \"totalPages\": 63
>
> }
>
> }

**12. ERROR HANDLING**

**12.1 Standard Error Response**

> {
>
> \"statusCode\": 400,
>
> \"error\": \"BAD_REQUEST\",
>
> \"message\": \"Email already exists\",
>
> \"timestamp\": \"2024-01-01T09:00:00Z\",
>
> \"path\": \"/auth/register\"
>
> }

**12.2 HTTP Status Codes**

---

**Code** **Khi nào dùng**

---

200 OK Thành công, có data trả về

201 Created Tạo resource mới thành công

204 No Content Xoá thành công, không trả data

400 Bad Request Validation lỗi, request body sai

401 Unauthorized Token không hợp lệ / hết hạn

403 Forbidden Có token nhưng không có quyền

404 Not Found Resource không tồn tại

409 Conflict Duplicate (email, like 2 lần, follow 2 lần\...)

422 Business logic error
Unprocessable  
 Entity

429 Too Many Rate limit exceeded
Requests

500 Internal Lỗi server không xử lý được
Server Error

---

**13. SECURITY CHECKLIST**

---

**Hạng mục** **Implement** **Ghi chú**

---

Password hashing bcrypt (cost 12) Không MD5/SHA1

JWT short-lived Access: 15m, Refresh:
30d

HTTPS only Enforce TLS Redirect HTTP → HTTPS

CORS Whitelist origins Không dùng wildcard \*

Rate limiting Redis sliding window Per-user per-endpoint

SQL Injection TypeORM parameterized Không raw query từ user input
queries

XSS Sanitize user input class-validator +
class-transformer

Helmet.js HTTP security headers CSP, HSTS,
X-Frame-Options\...

Internal API Key /auth/social endpoint Chỉ external auth server gọi
được

Soft delete Không xoá data vật lý Dễ audit, restore nếu cần

UUID public ID Không expose numeric Tránh enumeration attack
DB ID

---

**14. DEPENDENCIES (package.json)**

---

**Package** **Version** **Mục đích**

---

\@nestjs/core \^10.x NestJS core framework

\@nestjs/platform-socket.io \^10.x Socket.IO adapter

\@nestjs/websockets \^10.x WebSocket support

\@nestjs/typeorm \^10.x TypeORM integration

\@nestjs/jwt \^10.x JWT auth

\@nestjs/passport \^10.x Passport strategies

\@nestjs/swagger \^7.x Swagger/OpenAPI docs

\@nestjs/throttler \^5.x Rate limiting

typeorm \^0.3.x ORM

mysql2 \^3.x MariaDB/MySQL driver

ioredis \^5.x Redis client

\@nestjs/cache-manager \^2.x Cache manager

cache-manager-ioredis-yet \^2.x Redis store for cache-manager

bcrypt \^5.x Password hashing

class-validator \^0.14.x DTO validation

class-transformer \^0.5.x DTO serialization

passport-jwt \^4.x JWT strategy

passport-local \^1.x Local email/password strategy

helmet \^7.x Security headers

socket.io \^4.x WebSocket server

---

_--- End of Document ---_

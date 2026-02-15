# GlobaLingo — Complete Architecture Walkthrough

> A real-time language exchange chat application where users find language learning partners, chat with them, translate messages using AI, and make video calls — all from the browser.

---

## Project Overview

GlobaLingo (internally "Streamify" / "ChattingApp") is a full-stack chat application built for language learners. Users sign up, complete an onboarding profile (native language, learning language, bio, location), discover other learners, send friend requests, chat in real time, translate messages with Google Gemini AI, and video call friends using WebRTC — all in a single web app.

---

## Architecture Overview

```mermaid
graph TB
    subgraph Frontend
        A[React 19 + Vite] --> B[React Router v7]
        A --> C[React Query]
        A --> D[Zustand Store]
        A --> E[Socket.IO Client]
        A --> F[WebRTC PeerService]
    end

    subgraph Backend
        G[Express.js Server]
        H[Socket.IO Server]
        I[JWT Auth Middleware]
        J[Gemini AI Service]
        K[Stream Chat SDK]
    end

    subgraph Database
        L[(MongoDB)]
    end

    A -->|HTTP Axios| G
    A -->|WebSocket| H
    G -->|Read/Write| L
    G --> I
    G --> J
    G --> K
    H -->|Broadcast| E
    F -->|Signaling via| H
```

**How it connects:**
- The **browser** runs the React app and talks to the backend in two ways:
  1. **HTTP requests** (Axios) — login, fetch friends, send messages to the database
  2. **WebSocket** (Socket.IO) — instant message delivery and video call signaling
- The **backend** (Express.js) handles API requests, checks authentication, talks to MongoDB, and coordinates real-time events
- **MongoDB** stores all permanent data: users, messages, friend requests

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend Framework | React 19 + Vite | Fast UI development with HMR |
| Styling | Tailwind CSS + DaisyUI | Utility-first CSS with themed components |
| State Management | Zustand | Lightweight global state (themes) |
| Server State | React Query (TanStack) | Caching, fetching, syncing server data |
| Routing | React Router v7 | Client-side page navigation |
| HTTP Client | Axios | API requests to the backend |
| Real-Time (Client) | Socket.IO Client | Live messaging and call signaling |
| Video Calls | WebRTC + ReactPlayer | Peer-to-peer video/audio streaming |
| Styled Components | styled-components | CSS-in-JS for video call UI |
| Backend Framework | Express.js | REST API server |
| Database | MongoDB + Mongoose | Document-based data storage |
| Authentication | JWT + httpOnly Cookies | Secure stateless auth |
| Real-Time (Server) | Socket.IO Server | Broadcasting messages and signals |
| AI Translation | Google Gemini 1.5 Flash | Translating chat messages |
| Chat SDK | Stream Chat | External chat user sync |
| Password Security | bcrypt.js | Hashing passwords before storing |

---

## Directory Structure

```
ChattingApp/
├── package.json                    # Root: build + start scripts
│
├── backend/
│   ├── package.json                # Backend dependencies
│   └── src/
│       ├── server.js               # Entry point — Express + Socket.IO setup
│       ├── controllers/
│       │   ├── auth.controller.js  # Signup, Login, Logout, Onboarding
│       │   ├── chat.controller.js  # Stream token, conversations
│       │   └── user.controller.js  # Friends, recommendations, requests
│       ├── models/
│       │   ├── User.js             # User schema (profile + friends)
│       │   ├── Message.js          # Chat message schema
│       │   └── FriendRequest.js    # Friend request schema
│       ├── routes/
│       │   ├── auth.route.js       # /api/auth/* routes
│       │   ├── chat.route.js       # /api/chat/* routes
│       │   ├── friend.route.js     # /api/friends/* routes
│       │   └── user.route.js       # /api/users/* routes
│       ├── middleware/
│       │   └── auth.middleware.js   # JWT verification middleware
│       ├── lib/
│       │   ├── db.js               # MongoDB connection
│       │   ├── socket.js           # Socket.IO event handlers
│       │   └── stream.js           # Stream Chat SDK helpers
│       └── services/
│           ├── gemini.js           # Google Gemini translation
│           └── peer.js             # WebRTC PeerService
│
└── frontend/
    ├── package.json                # Frontend dependencies
    ├── index.html                  # HTML entry point
    ├── vite.config.js              # Vite config
    ├── tailwind.config.js          # Tailwind config
    └── src/
        ├── main.jsx                # React entry (providers)
        ├── App.jsx                 # Routes + auth guards
        ├── pages/
        │   ├── LoginPage.jsx       # Login form
        │   ├── SignUpPage.jsx      # Registration form
        │   ├── OnboardingPage.jsx  # Profile setup wizard
        │   ├── HomePage.jsx        # Friends + recommended users
        │   ├── FriendsPage.jsx     # Friends grid
        │   ├── ChatPage.jsx        # 1-on-1 chat
        │   ├── NotificationsPage.jsx # Friend requests
        │   ├── VideoCallLobby.jsx  # Video call entry
        │   ├── VideoCallRoom.jsx   # Active video call
        │   └── CallPage.jsx        # Call routing
        ├── components/
        │   ├── Layout.jsx          # Sidebar + Navbar wrapper
        │   ├── Navbar.jsx          # Top nav bar
        │   ├── Sidebar.jsx         # Left sidebar
        │   ├── FriendCard.jsx      # Friend card (message + call)
        │   ├── ThemeSelector.jsx   # Theme picker
        │   └── SocketEvents.jsx    # Global socket listener
        ├── hooks/
        │   ├── useAuthUser.js      # Current user query
        │   ├── useLogin.js         # Login mutation
        │   ├── useSignUp.js        # Signup mutation
        │   └── useLogout.js        # Logout mutation
        ├── lib/
        │   ├── api.js              # All API call functions
        │   ├── axios.js            # Axios instance (base URL)
        │   ├── peer.js             # WebRTC PeerService class
        │   ├── genId.js            # Deterministic room ID generator
        │   └── utils.js            # String capitalize utility
        ├── store/
        │   └── useThemeStore.js    # Zustand theme store
        ├── context/
        │   └── SocketProvider.jsx  # Socket.IO connection provider
        └── constants/
            └── index.js            # Themes, languages, flag mappings
```

---

## Database Schema

```mermaid
erDiagram
    USER {
        ObjectId _id PK
        String fullName
        String email UK
        String password
        String bio
        String profilePic
        String nativeLanguage
        String learningLanguage
        String location
        Boolean isOnboarded
        ObjectId[] friends FK
        Date createdAt
        Date updatedAt
    }

    MESSAGE {
        ObjectId _id PK
        String conversationId
        ObjectId senderId FK
        ObjectId receiverId FK
        String text
        Date createdAt
        Date updatedAt
    }

    FRIEND_REQUEST {
        ObjectId _id PK
        ObjectId sender FK
        ObjectId recipient FK
        String status
        Date createdAt
        Date updatedAt
    }

    USER ||--o{ MESSAGE : "sends"
    USER ||--o{ FRIEND_REQUEST : "sends/receives"
    USER }o--o{ USER : "friends with"
```

### Key Points:

- **User.password** is hashed with bcrypt before saving (never stored in plain text)
- **User.friends** is an array of ObjectIds referencing other User documents
- **User.isOnboarded** tracks whether the user completed the onboarding wizard
- **Message.conversationId** is a deterministic string: `pair-{sortedId1}-and-{sortedId2}` — no separate Conversation collection needed
- **FriendRequest.status** can be `"pending"` or `"accepted"`

---

## REST API Endpoints

### Auth Routes (`/api/auth`)

| Method | Endpoint | Auth Required | Description |
|--------|---------|:---:|-------------|
| POST | `/signup` | ❌ | Create new account |
| POST | `/login` | ❌ | Log in with email + password |
| POST | `/logout` | ❌ | Clear JWT cookie |
| POST | `/onboarding` | ✅ | Complete profile setup |
| GET | `/me` | ✅ | Get current logged-in user |

### User Routes (`/api/users`)

| Method | Endpoint | Auth Required | Description |
|--------|---------|:---:|-------------|
| GET | `/` | ✅ | Get recommended users (not friends, onboarded) |
| GET | `/friends` | ✅ | Get your friends list |
| POST | `/friend-request/:id` | ✅ | Send a friend request |
| PUT | `/friend-request/:id/accept` | ✅ | Accept a friend request |
| GET | `/friend-requests` | ✅ | Get incoming + accepted requests |
| GET | `/outgoing-friend-requests` | ✅ | Get requests you sent |

### Chat Routes (`/api/chat`)

| Method | Endpoint | Auth Required | Description |
|--------|---------|:---:|-------------|
| GET | `/:conversationId` | ✅ | Get all messages in a conversation |
| POST | `/message` | ✅ | Send a new message (save to DB) |
| POST | `/translate` | ✅ | Translate text to English via Gemini AI |

### Friend Routes (`/api/friends`)

| Method | Endpoint | Auth Required | Description |
|--------|---------|:---:|-------------|
| GET | `/:id` | ✅ | Get a friend's profile details |

---

## Socket.IO Events

| Event | Direction | Purpose |
|-------|----------|---------|
| `chat:join` | Client → Server | Join a conversation room |
| `chat:send` | Client → Server | Broadcast a saved message to a room |
| `chat:receive` | Server → Client | Deliver a new message to room members |
| `room:join` | Client → Server | Join a video call room |
| `user:joined` | Server → Client | Notify when someone joins the room |
| `user:call` | Client → Server | Send WebRTC offer to start a call |
| `incoming:call` | Server → Client | Deliver call offer to the receiver |
| `call:accepted` | Bidirectional | Exchange WebRTC answer |
| `ice-candidate` | Bidirectional | Exchange ICE candidates |
| `peer:nego:needed` | Bidirectional | Handle WebRTC renegotiation |
| `peer:nego:done` / `peer:nego:final` | Bidirectional | Complete renegotiation |
| `call:ended` | Bidirectional | Signal that a call has ended |

---

## Data Flow

### 1. User Registration & Login

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database
    participant StreamChat

    User->>Frontend: Fill signup form (name, email, password)
    Frontend->>Backend: POST /api/auth/signup
    Backend->>Backend: Validate input (email format, password length)
    Backend->>Database: Check if email already exists
    Database-->>Backend: No existing user
    Backend->>Backend: Hash password with bcrypt (salt rounds: 10)
    Backend->>Backend: Generate random avatar URL
    Backend->>Database: Create User document
    Database-->>Backend: User created
    Backend->>StreamChat: Upsert user (sync to Stream Chat)
    StreamChat-->>Backend: User synced
    Backend->>Backend: Sign JWT token (expires in 7 days)
    Backend->>Backend: Set httpOnly cookie "jwt"
    Backend-->>Frontend: { success: true, user }
    Frontend->>Frontend: React Query invalidates "authUser" cache
    Frontend-->>User: Redirect to /onboarding

    User->>Frontend: Fill login form (email, password)
    Frontend->>Backend: POST /api/auth/login
    Backend->>Database: Find user by email
    Database-->>Backend: User found
    Backend->>Backend: Compare password with bcrypt
    Backend->>Backend: Sign JWT token (expires in 7 days)
    Backend->>Backend: Set httpOnly cookie "jwt"
    Backend-->>Frontend: { success: true, user }
    Frontend->>Frontend: React Query invalidates "authUser" cache
    Frontend-->>User: Redirect to / (home)
```

### 2. User Onboarding

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database
    participant StreamChat

    User->>Frontend: Fill onboarding form (bio, languages, location)
    User->>Frontend: Click "Generate Random Avatar" (optional)
    Frontend->>Frontend: Generate random avatar URL (1-100)
    User->>Frontend: Click "Complete Onboarding"
    Frontend->>Backend: POST /api/auth/onboarding (JWT cookie sent)
    Backend->>Backend: protectRoute middleware verifies JWT
    Backend->>Database: Find user by decoded userId
    Database-->>Backend: User found, attach to req.user
    Backend->>Backend: Validate all fields present
    Backend->>Database: Update user (bio, languages, location, isOnboarded=true)
    Database-->>Backend: Updated user
    Backend->>StreamChat: Upsert updated user
    StreamChat-->>Backend: User synced
    Backend-->>Frontend: { success: true, user }
    Frontend->>Frontend: React Query invalidates "authUser" cache
    Frontend-->>User: Redirect to / (home page)
```

### 3. Discovering Users & Sending Friend Requests

```mermaid
sequenceDiagram
    participant UserA
    participant Frontend
    participant Backend
    participant Database

    UserA->>Frontend: Open home page
    Frontend->>Backend: GET /api/users (JWT cookie)
    Backend->>Backend: protectRoute middleware verifies JWT
    Backend->>Database: Find users where id ≠ me AND not in my friends AND isOnboarded=true
    Database-->>Backend: List of recommended users
    Backend-->>Frontend: [user1, user2, user3, ...]
    Frontend-->>UserA: Display recommended user cards

    Frontend->>Backend: GET /api/users/outgoing-friend-requests (JWT cookie)
    Backend->>Database: Find FriendRequests where sender=me AND status="pending"
    Database-->>Backend: List of outgoing requests
    Backend-->>Frontend: [request1, request2, ...]
    Frontend->>Frontend: Mark already-sent users with "Request Sent" badge

    UserA->>Frontend: Click "Send Friend Request" on a user card
    Frontend->>Backend: POST /api/users/friend-request/:userId (JWT cookie)
    Backend->>Backend: Check not sending to self
    Backend->>Database: Check recipient exists
    Backend->>Database: Check not already friends
    Backend->>Database: Check no existing request between them
    Backend->>Database: Create FriendRequest {sender: A, recipient: B, status: "pending"}
    Database-->>Backend: Request created
    Backend-->>Frontend: 201 { friendRequest }
    Frontend->>Frontend: React Query invalidates "outgoingFriendReqs" cache
    Frontend-->>UserA: Button changes to "Request Sent ✓"
```

### 4. Accepting Friend Requests

```mermaid
sequenceDiagram
    participant UserB
    participant Frontend
    participant Backend
    participant Database

    UserB->>Frontend: Open /notifications page
    Frontend->>Backend: GET /api/users/friend-requests (JWT cookie)
    Backend->>Backend: protectRoute middleware verifies JWT
    Backend->>Database: Find FriendRequests where recipient=me AND status="pending" (populate sender info)
    Backend->>Database: Find FriendRequests where sender=me AND status="accepted" (populate recipient info)
    Database-->>Backend: { incomingReqs, acceptedReqs }
    Backend-->>Frontend: { incomingReqs: [...], acceptedReqs: [...] }
    Frontend-->>UserB: Display incoming requests + accepted notifications

    UserB->>Frontend: Click "Accept" on a friend request
    Frontend->>Backend: PUT /api/users/friend-request/:requestId/accept (JWT cookie)
    Backend->>Backend: protectRoute middleware verifies JWT
    Backend->>Database: Find FriendRequest by ID
    Database-->>Backend: FriendRequest found
    Backend->>Backend: Verify recipient matches current user
    Backend->>Database: Update FriendRequest status to "accepted"
    Backend->>Database: Add UserB to UserA's friends array ($addToSet)
    Backend->>Database: Add UserA to UserB's friends array ($addToSet)
    Database-->>Backend: Both users updated
    Backend-->>Frontend: { message: "Friend request accepted" }
    Frontend->>Frontend: React Query invalidates "friendRequests" + "friends" cache
    Frontend-->>UserB: Request disappears, friend appears in friends list
```

### 5. Loading Friends & Opening Chat

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database

    User->>Frontend: Open home page or /friends page
    Frontend->>Backend: GET /api/users/friends (JWT cookie)
    Backend->>Backend: protectRoute middleware verifies JWT
    Backend->>Database: Find user, populate friends array (fullName, profilePic, languages)
    Database-->>Backend: Friends list with populated details
    Backend-->>Frontend: [friend1, friend2, ...]
    Frontend-->>User: Display friend cards with "Message" and "Call" buttons

    User->>Frontend: Click "Message" on friend card
    Frontend->>Frontend: Navigate to /chat/:friendId
    Frontend->>Frontend: Generate conversationId = "pair-{sorted(myId, friendId)}"
    Frontend->>Backend: GET /api/chat/:conversationId (JWT cookie)
    Backend->>Database: Find Messages where conversationId matches, sort by createdAt
    Database-->>Backend: [msg1, msg2, msg3, ...]
    Backend-->>Frontend: Array of messages
    Frontend-->>User: Display chat history

    Frontend->>Frontend: Socket.IO emit "chat:join" { conversationId }
    Frontend-->>User: Ready to send/receive messages in real time
```

### 6. Sending & Receiving Real-Time Messages

```mermaid
sequenceDiagram
    participant UserA
    participant FrontendA
    participant Backend
    participant Database
    participant SocketIO
    participant FrontendB
    participant UserB

    UserA->>FrontendA: Type message and press Enter
    FrontendA->>Backend: POST /api/chat/message { conversationId, text, receiverId } (JWT cookie)
    Backend->>Backend: protectRoute middleware verifies JWT
    Backend->>Backend: Extract senderId from req.user._id
    Backend->>Database: Create Message { conversationId, senderId, receiverId, text }
    Database-->>Backend: Saved message with _id and timestamps
    Backend-->>FrontendA: 201 { savedMessage }
    FrontendA->>FrontendA: Add message to local state (optimistic update)

    FrontendA->>SocketIO: emit "chat:send" { conversationId, message: savedMessage }
    SocketIO->>SocketIO: Validate message has _id, senderId, receiverId, text
    SocketIO->>SocketIO: Broadcast to all clients in conversationId room
    SocketIO->>FrontendA: emit "chat:receive" { conversationId, message }
    SocketIO->>FrontendB: emit "chat:receive" { conversationId, message }
    FrontendB->>FrontendB: Check if message already exists (by _id)
    FrontendB->>FrontendB: Add new message to local state
    FrontendB->>FrontendB: Auto-scroll to bottom
    FrontendB-->>UserB: Message appears instantly
```

### 7. AI Message Translation

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant GeminiAI

    User->>Frontend: Click "Translate" button on a received message
    Frontend->>Backend: POST /api/chat/translate { text: "Hola amigo, cómo estás?" } (JWT cookie)
    Backend->>Backend: protectRoute middleware verifies JWT
    Backend->>GeminiAI: Prompt: "Translate to English. Only return the translated text: Hola amigo, cómo estás?"
    GeminiAI->>GeminiAI: Process with Gemini 1.5 Flash model
    GeminiAI-->>Backend: "Hello friend, how are you?"
    Backend-->>Frontend: { translatedText: "Hello friend, how are you?" }
    Frontend->>Frontend: Update message state with translatedText
    Frontend-->>User: Show "Hello friend, how are you?" instead of original

    User->>Frontend: Click "Show Original"
    Frontend->>Frontend: Toggle showOriginal flag on message
    Frontend-->>User: Show "Hola amigo, cómo estás?" (original text)

    User->>Frontend: Click "Show Translation"
    Frontend->>Frontend: Toggle showOriginal flag on message
    Frontend-->>User: Show "Hello friend, how are you?" (translated text)
```

### 8. Video Call (WebRTC Signaling)

```mermaid
sequenceDiagram
    participant Caller
    participant CallerBrowser
    participant SocketIO
    participant ReceiverBrowser
    participant Receiver

    Caller->>CallerBrowser: Click "Call" on friend card
    CallerBrowser->>CallerBrowser: Generate roomId from sorted user IDs
    CallerBrowser->>CallerBrowser: Navigate to /video/room/:roomId
    CallerBrowser->>SocketIO: emit "room:join" { email, room: roomId }
    SocketIO->>SocketIO: Add caller to room

    Receiver->>ReceiverBrowser: Navigate to same room (via notification)
    ReceiverBrowser->>SocketIO: emit "room:join" { email, room: roomId }
    SocketIO->>CallerBrowser: emit "user:joined" { email, id: receiverSocketId }
    CallerBrowser->>CallerBrowser: Store remoteSocketId

    Caller->>CallerBrowser: Click "Start Call"
    CallerBrowser->>CallerBrowser: getUserMedia (camera + microphone)
    CallerBrowser->>CallerBrowser: Add local tracks to RTCPeerConnection
    CallerBrowser->>CallerBrowser: Create WebRTC offer
    CallerBrowser->>CallerBrowser: Set local description (offer)
    CallerBrowser->>SocketIO: emit "user:call" { to: remoteSocketId, offer }
    SocketIO->>ReceiverBrowser: emit "incoming:call" { from: callerSocketId, offer }

    ReceiverBrowser->>ReceiverBrowser: getUserMedia (camera + microphone)
    ReceiverBrowser->>ReceiverBrowser: Add local tracks to RTCPeerConnection
    ReceiverBrowser->>ReceiverBrowser: Set remote description (offer)
    ReceiverBrowser->>ReceiverBrowser: Create WebRTC answer
    ReceiverBrowser->>ReceiverBrowser: Set local description (answer)
    ReceiverBrowser->>SocketIO: emit "call:accepted" { to: callerSocketId, ans: answer }
    SocketIO->>CallerBrowser: emit "call:accepted" { from: receiverSocketId, ans: answer }
    CallerBrowser->>CallerBrowser: Set remote description (answer)

    CallerBrowser->>SocketIO: emit "ice-candidate" { to: remoteSocketId, candidate }
    SocketIO->>ReceiverBrowser: emit "ice-candidate" { candidate }
    ReceiverBrowser->>ReceiverBrowser: Add ICE candidate to peer connection

    ReceiverBrowser->>SocketIO: emit "ice-candidate" { to: callerSocketId, candidate }
    SocketIO->>CallerBrowser: emit "ice-candidate" { candidate }
    CallerBrowser->>CallerBrowser: Add ICE candidate to peer connection

    Note over CallerBrowser,ReceiverBrowser: Peer-to-peer video/audio stream established!

    Caller->>CallerBrowser: Click "End Call"
    CallerBrowser->>CallerBrowser: Stop all local media tracks
    CallerBrowser->>CallerBrowser: Close RTCPeerConnection
    CallerBrowser->>SocketIO: emit "call:ended" { to: remoteSocketId }
    SocketIO->>ReceiverBrowser: emit "call:ended"
    ReceiverBrowser->>ReceiverBrowser: Stop all local media tracks
    ReceiverBrowser->>ReceiverBrowser: Close RTCPeerConnection
    ReceiverBrowser-->>Receiver: Navigate back to home
    CallerBrowser-->>Caller: Navigate back to home
```

### 9. Authentication Check (Every Page Load)

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend
    participant Database

    User->>Frontend: Open any page in the app
    Frontend->>Frontend: React Query fires useAuthUser hook
    Frontend->>Backend: GET /api/auth/me (JWT cookie sent automatically)
    Backend->>Backend: Extract JWT from cookies
    Backend->>Backend: Verify JWT signature with secret key
    Backend->>Database: Find user by decoded userId (exclude password)
    Database-->>Backend: User document
    Backend-->>Frontend: { success: true, user }
    Frontend->>Frontend: Cache user in React Query under "authUser" key

    Frontend->>Frontend: Check isAuthenticated and isOnboarded
    
    alt Not authenticated
        Frontend-->>User: Redirect to /login
    else Authenticated but not onboarded
        Frontend-->>User: Redirect to /onboarding
    else Authenticated and onboarded
        Frontend-->>User: Show the requested page
    end
```

### 10. Logout

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Backend

    User->>Frontend: Click logout button in Navbar
    Frontend->>Backend: POST /api/auth/logout
    Backend->>Backend: Clear "jwt" cookie
    Backend-->>Frontend: { success: true, message: "Logout successful" }
    Frontend->>Frontend: React Query invalidates "authUser" cache
    Frontend->>Frontend: authUser becomes null
    Frontend-->>User: Redirect to /login
```

---

## Frontend Details

### Provider Hierarchy (main.jsx)

```
StrictMode
  └── QueryClientProvider    ← React Query: caches all API data
       └── SocketProvider     ← Socket.IO: provides real-time connection
            └── BrowserRouter  ← React Router: enables page navigation
                 └── App       ← Routes + auth guards
```

### Route Protection Logic

Every route in `App.jsx` checks two conditions before rendering:

| Condition | Action |
|-----------|--------|
| Not logged in (`authUser` is null) | Redirect to `/login` |
| Logged in but `isOnboarded` is false | Redirect to `/onboarding` |
| Logged in and onboarded | Show the page with Layout (Sidebar + Navbar) |

### Pages Overview

| Page | Path | What It Shows |
|------|------|--------------|
| SignUpPage | `/signup` | Registration form (name, email, password) |
| LoginPage | `/login` | Login form (email, password) |
| OnboardingPage | `/onboarding` | Profile wizard (bio, languages, location, avatar) |
| HomePage | `/` | Friends list + recommended users + send friend requests |
| FriendsPage | `/friends` | Grid of friend cards with Message and Call buttons |
| ChatPage | `/chat/:id` | Real-time 1-on-1 chat with AI translation |
| NotificationsPage | `/notifications` | Incoming friend requests + accepted notifications |
| VideoCallRoom | `/video/room/:id` | Active WebRTC video call with mute/camera controls |

### Key Frontend Libraries

| Library | What It Does |
|---------|-------------|
| `@tanstack/react-query` | Caches API responses, auto-refetch, invalidation |
| `zustand` | Tiny state manager for theme persistence in localStorage |
| `socket.io-client` | WebSocket connection for real-time chat + call signaling |
| `axios` | HTTP client with cookie support and base URL config |
| `react-hot-toast` | Toast notifications for success/error messages |
| `lucide-react` | Icon library (Bell, Users, Send, LogOut, etc.) |
| `react-player` | Video rendering for WebRTC streams |
| `styled-components` | CSS-in-JS styling for the video call page |
| `daisyui` | Pre-built Tailwind component classes with 30+ themes |

### Theme System

- **30+ themes** defined in `constants/index.js` (light, dark, coffee, cyberpunk, dracula, etc.)
- Selected theme stored in `localStorage` under key `"streamify-theme"`
- Applied via DaisyUI's `data-theme` attribute on the root div
- Users switch themes from the `ThemeSelector` dropdown in the Navbar

---

## Backend Details

### Server Startup (server.js)

When the server starts, it does these steps in order:
1. Creates an Express app + HTTP server
2. Configures CORS (allows frontend origin with credentials)
3. Adds JSON body parser and cookie parser middleware
4. Mounts 3 route groups: `/api/auth`, `/api/users`, `/api/chat`
5. In production: serves the built frontend from `frontend/dist/`
6. Starts listening on PORT
7. Connects to MongoDB
8. Sets up Socket.IO

### Auth Middleware (`protectRoute`)

Every protected route passes through this middleware:

```
1. Extract JWT from req.cookies.jwt
2. If no token → 401 "No token provided"
3. Verify token with JWT_SECRET_KEY
4. If invalid → 401 "Invalid token"
5. Find user in DB by decoded userId (exclude password)
6. If user not found → 401 "User not found"
7. Attach user to req.user
8. Call next() → route handler proceeds
```

### Password Hashing (User Model)

The User model has a Mongoose **pre-save hook**:
- Before saving, checks if the password field was modified
- If yes, generates a salt (10 rounds) and hashes the password with bcrypt
- The plain password is never stored in the database

### ConversationId Strategy

Instead of a separate Conversation collection, the app generates a **deterministic ID**:
```
pair-{sortedSmallerId}-and-{sortedLargerId}
```
This means the same two users always produce the same conversation ID, no matter who initiates.

---

## Environment Variables

### Backend (.env)

| Variable | Purpose |
|----------|---------|
| `PORT` | Server port (default: 8000) |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET_KEY` | Secret for signing JWT tokens |
| `CLIENT_URL` | Frontend URL for CORS (default: `http://localhost:5173`) |
| `NODE_ENV` | `development` or `production` |
| `STEAM_API_KEY` | Stream Chat API key |
| `STEAM_API_SECRET` | Stream Chat API secret |
| `GEMINI_API_KEY` | Google Gemini API key |

### Frontend (.env)

| Variable | Purpose |
|----------|---------|
| `VITE_API_BASE_URL` | Backend URL (e.g., `http://localhost:5001`) |
| `VITE_SOCKET_URL` | Socket.IO server URL |

---

## Running the Project

### Requirements
- Node.js v18+
- MongoDB (local or Atlas cloud)
- Google Gemini API key
- Stream Chat API key + secret

### Commands

```bash
# Install all dependencies (root + backend + frontend)
npm run build

# Start backend in development mode (with hot reload)
cd backend && npm run dev

# Start frontend in development mode (in another terminal)
cd frontend && npm run dev

# Production: build frontend + start backend
npm run build
npm start
```

### Service URLs

| Service | URL |
|---------|-----|
| Frontend (dev) | `http://localhost:5173` |
| Backend API | `http://localhost:8000` (or PORT env) |
| Socket.IO | Same as backend URL |

---

## Summary

GlobaLingo is a monorepo with a **React + Vite** frontend and an **Express.js + MongoDB** backend. Users authenticate via **JWT cookies**, find language partners through a recommendation system, manage friendships through a **request/accept flow**, chat in real-time via **Socket.IO**, translate messages using **Google Gemini AI**, and make video calls using **WebRTC** with Socket.IO as the signaling server. The frontend uses **React Query** for server state, **Zustand** for theme persistence, and **DaisyUI** for 30+ beautiful themes.

Welcome to the ft_transcendence wiki!

# High Level Design (HLD)

## API Endpoints
Authentication & Authorization

#### `POST /api/auth/register`
Register a new user with username/password.

**Request Body:**
```json
{
  "username": "string (3-20 chars, alphanumeric + _)",
  "email": "string (valid email)",
  "password": "string (min 8 chars)",
  "displayName": "string (optional, 1-20 chars)"
}
```

**Response:** `201 Created`
```json
{
  "user": {
    "id": 1,
    "username": "player1",
    "email": "player1@example.com",
    "displayName": "Player One",
    "avatarUrl": "/avatars/default.png",
    "is2FAEnabled": false,
    "createdAt": "2025-01-15T10:00:00Z"
  }
}
```

**Errors:**
- `409 Conflict` - Username or email already exists
- `400 Bad Request` - Invalid input

#### `POST /api/auth/login`
Login with username/password.

**Request Body:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Response:** `200 OK`
```json
{
  "requiresTwoFactor": false,
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "random_secure_token",
  "expiresIn": 900,
  "user": { /* user object */ }
}
```

**If 2FA is enabled:**
```json
{
  "requiresTwoFactor": true,
  "tempToken": "temp_token_for_2fa_verification"
}
```

**Errors:**
- `401 Unauthorized` - Invalid credentials

---

#### `POST /api/auth/oauth/initiate`
Start OAuth flow (Google).

**Request Body:**
```json
{
  "provider": "google",
  "redirectUri": "string (frontend callback URL)"
}
```

**Response:** `200 OK`
```json
{
  "authorizationUrl": "https://accounts.google.com/o/oauth2/v2/auth?...",
  "state": "random_csrf_token"
}
```

---

#### `POST /api/auth/oauth/callback`
Complete OAuth flow after provider redirect.

**Request Body:**
```json
{
  "provider": "google",
  "code": "string (authorization code)",
  "state": "string (CSRF token)"
}
```

**Response:** `200 OK` (same as login)

**Errors:**
- `400 Bad Request` - Invalid code or state mismatch
- `409 Conflict` - Email already registered

---

#### `POST /api/auth/2fa/setup`
Enable 2FA for user account. **Auth Required**

**Response:** `200 OK`
```json
{
  "qrCode": "data:image/png;base64,...",
  "secret": "JBSWY3DPEHPK3PXP",
  "backupCodes": [
    "ABC-DEF-GHI",
    "JKL-MNO-PQR"
  ]
}
```

---

#### `POST /api/auth/2fa/verify`
Verify 2FA setup or login. **Auth Required** (temp token for login)

**Request Body:**
```json
{
  "code": "string (6-digit TOTP code)",
  "tempToken": "string (optional, for login flow)"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "accessToken": "...",
  "refreshToken": "..."
}
```

**Errors:**
- `401 Unauthorized` - Invalid code
- `429 Too Many Requests` - Too many failed attempts

---

#### `POST /api/auth/2fa/disable`
Disable 2FA. 🔒 **Auth Required**

**Request Body:**
```json
{
  "code": "string (6-digit TOTP code or backup code)",
  "password": "string"
}
```

**Response:** `200 OK`

---

#### `POST /api/auth/refresh`
Get new access token using refresh token.

**Request Body:**
```json
{
  "refreshToken": "string"
}
```

**Response:** `200 OK`
```json
{
  "accessToken": "...",
  "expiresIn": 900
}
```

**Errors:**
- `401 Unauthorized` - Invalid or expired refresh token

---

#### `POST /api/auth/logout`
Invalidate refresh token. **Auth Required**

**Request Body:**
```json
{
  "refreshToken": "string"
}
```

**Response:** `204 No Content`

---

### 👤 User Management

#### `GET /api/users/me`
Get current user profile. **Auth Required**

**Response:** `200 OK`
```json
{
  "id": 1,
  "username": "player1",
  "email": "player1@example.com",
  "displayName": "Player One",
  "avatarUrl": "/avatars/user_1.png",
  "is2FAEnabled": true,
  "isOnline": true,
  "stats": {
    "gamesPlayed": 42,
    "gamesWon": 25,
    "gamesLost": 17,
    "tournamentsWon": 3,
    "winRate": 59.52
  },
  "createdAt": "2025-01-15T10:00:00Z"
}
```

---

#### `PATCH /api/users/me`
Update current user profile. **Auth Required**

**Request Body:** (all fields optional)
```json
{
  "displayName": "string (1-20 chars)",
  "email": "string (valid email)",
  "currentPassword": "string (required if changing password)",
  "newPassword": "string (min 8 chars)"
}
```

**Response:** `200 OK` (updated user object)

**Errors:**
- `409 Conflict` - Email already exists
- `401 Unauthorized` - Invalid current password

---

#### `POST /api/users/me/avatar`
Upload user avatar. **Auth Required**

**Request:** `multipart/form-data`
- `avatar`: File (image/png, image/jpeg, max 5MB)

**Response:** `200 OK`
```json
{
  "avatarUrl": "/avatars/user_1_123456789.png"
}
```

**Errors:**
- `400 Bad Request` - Invalid file type or size
- `413 Payload Too Large`

---

#### `DELETE /api/users/me`
Delete user account (GDPR compliance). **Auth Required**

**Request Body:**
```json
{
  "password": "string",
  "confirmation": "DELETE_MY_ACCOUNT"
}
```

**Response:** `204 No Content`

**Note:** Anonymizes user data instead of hard delete (preserves match history stats).

---

#### `GET /api/users/:id`
Get public user profile. **Auth Required**

**Response:** `200 OK`
```json
{
  "id": 2,
  "username": "player2",
  "displayName": "Player Two",
  "avatarUrl": "/avatars/user_2.png",
  "isOnline": true,
  "stats": { /* same as /me */ },
  "isFriend": true,
  "friendshipStatus": "accepted"
}
```

---

#### `GET /api/users/search`
Search users by username. **Auth Required**

**Query Parameters:**
- `q` (required): Search query (min 2 chars)
- `limit` (optional): Max results (default: 20, max: 50)

**Response:** `200 OK`
```json
{
  "users": [
    {
      "id": 3,
      "username": "player3",
      "displayName": "Player Three",
      "avatarUrl": "/avatars/user_3.png",
      "isOnline": false,
      "isFriend": false
    }
  ],
  "total": 1
}
```

---

### Friends Management

#### `GET /api/friends`
Get user's friends list. **Auth Required**

**Query Parameters:**
- `status` (optional): `accepted | pending | blocked` (default: accepted)

**Response:** `200 OK`
```json
{
  "friends": [
    {
      "id": 123,
      "user": {
        "id": 2,
        "username": "player2",
        "displayName": "Player Two",
        "avatarUrl": "/avatars/user_2.png",
        "isOnline": true,
        "lastSeen": "2025-01-15T12:30:00Z"
      },
      "status": "accepted",
      "createdAt": "2025-01-10T10:00:00Z"
    }
  ]
}
```

---

#### `POST /api/friends`
Send friend request. **Auth Required**

**Request Body:**
```json
{
  "userId": 2
}
```

**Response:** `201 Created`
```json
{
  "id": 124,
  "friend": { /* user object */ },
  "status": "pending",
  "createdAt": "2025-01-15T14:00:00Z"
}
```

**Errors:**
- `404 Not Found` - User doesn't exist
- `409 Conflict` - Already friends or pending request exists

---

#### `PATCH /api/friends/:id`
Accept/reject friend request. **Auth Required**

**Request Body:**
```json
{
  "action": "accept | reject | block"
}
```

**Response:** `200 OK`

---

#### `DELETE /api/friends/:id`
Remove friend or cancel request. **Auth Required**

**Response:** `204 No Content`

---

### Tournaments

#### `GET /api/tournaments`
List tournaments. **Auth Required**

**Query Parameters:**
- `status` (optional): `registration | in_progress | finished`
- `creatorId` (optional): Filter by creator
- `limit` (optional): Default 20, max 100
- `offset` (optional): For pagination

**Response:** `200 OK`
```json
{
  "tournaments": [
    {
      "id": 1,
      "name": "Friday Night Pong",
      "creator": { /* user object */ },
      "status": "registration",
      "playerCount": 5,
      "winner": null,
      "createdAt": "2025-01-15T18:00:00Z"
    }
  ],
  "total": 15,
  "hasMore": true
}
```

---

#### `POST /api/tournaments`
Create new tournament. **Auth Required**

**Request Body:**
```json
{
  "name": "string (optional, max 50 chars)",
  "gameSettings": {
    "winningScore": 11,
    "ballSpeed": 5
  }
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "name": "Friday Night Pong",
  "creator": { /* user object */ },
  "status": "registration",
  "maxPlayers": 8,
  "players": [],
  "matches": [],
  "gameSettings": { /* settings */ },
  "createdAt": "2025-01-15T18:00:00Z"
}
```

---

#### `GET /api/tournaments/:id`
Get tournament details. **Auth Required**

**Response:** `200 OK`
```json
{
  "id": 1,
  "name": "Friday Night Pong",
  "creator": { /* user object */ },
  "status": "in_progress",
  "playerCount": 8,
  "players": [
    {
      "id": 10,
      "user": { /* user object or null */ },
      "playerAlias": "Player One",
      "seed": 1,
      "isEliminated": false,
      "joinedAt": "2025-01-15T18:05:00Z"
    }
  ],
  "matches": [
    {
      "id": 1,
      "round": 1,
      "matchNumber": 1,
      "player1": { /* tournament player */ },
      "player2": { /* tournament player */ },
      "player1Score": 5,
      "player2Score": 3,
      "winner": { /* tournament player */ },
      "status": "finished",
      "startedAt": "2025-01-15T18:30:00Z",
      "finishedAt": "2025-01-15T18:35:00Z"
    }
  ],
  "currentMatch": { /* current match or null */ },
  "winner": null,
  "startedAt": "2025-01-15T18:30:00Z",
  "blockchainRecord": null,
  "createdAt": "2025-01-15T18:00:00Z"
}
```

---

#### `POST /api/tournaments/:id/join`
Join tournament. **Auth Required**

**Request Body:**
```json
{
  "displayName": "string (optional, uses user's display name if logged in)"
}
```

**Response:** `200 OK`
```json
{
  "tournamentPlayer": {
    "id": 11,
    "user": { /* user object */ },
    "playerAlias": "Player One",
    "seed": 2,
    "isEliminated": false,
    "joinedAt": "2025-01-15T18:06:00Z"
  }
}
```

**Errors:**
- `409 Conflict` - Tournament full or already joined
- `400 Bad Request` - Tournament already started

---

#### `DELETE /api/tournaments/:id/players/:playerId`
Leave tournament or kick player (creator only). **Auth Required**

**Response:** `204 No Content`

**Errors:**
- `403 Forbidden` - Not creator (when kicking others)
- `400 Bad Request` - Tournament already started

---

#### `POST /api/tournaments/:id/start`
Start tournament (creator only). **Auth Required**

**Response:** `200 OK`
```json
{
  "tournament": { /* updated tournament with generated matches */ }
}
```

**Errors:**
- `403 Forbidden` - Not creator
- `400 Bad Request` - Not enough players (min 2)

---

#### `POST /api/tournaments/:id/matches/:matchId/result`
Submit match result (server-side validation). **Auth Required**

**Request Body:**
```json
{
  "player1Score": 5,
  "player2Score": 3,
  "gameSessionId": 123
}
```

**Response:** `200 OK`
```json
{
  "match": { /* updated match */ },
  "nextMatch": { /* next match or null if tournament finished */ },
  "tournamentFinished": false
}
```

**Errors:**
- `403 Forbidden` - Not a participant
- `400 Bad Request` - Invalid scores or game session

---

#### `DELETE /api/tournaments/:id`
Delete tournament (creator only, only if not started).  **Auth Required**

**Response:** `204 No Content`

---

###  Matches & Game Sessions

#### `GET /api/matches`
Get match history.  **Auth Required**

**Query Parameters:**
- `userId` (optional): Filter by user
- `tournamentId` (optional): Filter by tournament
- `status` (optional): `pending | in_progress | finished`
- `limit` (optional): Default 20, max 100
- `offset` (optional)

**Response:** `200 OK`
```json
{
  "matches": [
    {
      "id": 1,
      "tournament": { /* tournament summary or null */ },
      "round": 1,
      "player1": { /* user object */ },
      "player2": { /* user object */ },
      "player1Score": 5,
      "player2Score": 3,
      "winner": { /* user object */ },
      "status": "finished",
      "duration": 320,
      "finishedAt": "2025-01-15T18:35:00Z"
    }
  ],
  "total": 42
}
```

---

#### `GET /api/matches/:id`
Get match details. **Auth Required**

**Response:** `200 OK` (detailed match object)

---

#### `POST /api/matches`
Create standalone 1v1 match (remote play). **Auth Required**

**Request Body:**
```json
{
  "opponentId": 2,
  "gameSettings": { /* optional */ }
}
```

**Response:** `201 Created`
```json
{
  "match": { /* match object */ },
  "gameSession": {
    "id": 1,
    "sessionToken": "secure_random_token",
    "status": "waiting",
    "websocketUrl": "wss://api.example.com/game"
  }
}
```

---

#### `POST /api/game-sessions`
Create game session for server-side Pong. **Auth Required**

**Request Body:**
```json
{
  "matchId": 1
}
```

**Response:** `201 Created`
```json
{
  "id": 1,
  "matchId": 1,
  "sessionToken": "secure_random_token",
  "status": "waiting",
  "websocketUrl": "wss://api.example.com/game",
  "players": [
    {
      "playerId": 1,
      "playerNumber": 1,
      "isReady": false
    }
  ]
}
```

---

#### `GET /api/game-sessions/:id`
Get game session state. **Auth Required**

**Response:** `200 OK`
```json
{
  "id": 1,
  "matchId": 1,
  "status": "active",
  "gameState": {
    "ball": { "x": 400, "y": 300, "vx": 5, "vy": 3 },
    "paddles": {
      "player1": { "y": 250 },
      "player2": { "y": 300 }
    },
    "scores": { "player1": 2, "player2": 1 }
  },
  "players": [ /* player states with latency */ ],
  "lastUpdate": "2025-01-15T18:32:15.123Z"
}
```

---

### Statistics & Leaderboards

#### `GET /api/stats/users/:id`
Get detailed user statistics. **Auth Required**

**Response:** `200 OK`
```json
{
  "userId": 1,
  "overall": {
    "gamesPlayed": 42,
    "gamesWon": 25,
    "gamesLost": 17,
    "winRate": 59.52,
    "tournamentsPlayed": 8,
    "tournamentsWon": 3,
    "totalScore": 234,
    "totalScoreAgainst": 189,
    "averageScorePerGame": 5.57,
    "longestWinStreak": 7,
    "currentWinStreak": 3
  },
  "byGameMode": {
    "classic": { /* same stats */ },
    "3d": { /* same stats */ }
  },
  "recentForm": [
    { "date": "2025-01-15", "wins": 3, "losses": 1 }
  ]
}
```

---

#### `GET /api/stats/leaderboard`
Get global leaderboard. **Auth Required**

**Query Parameters:**
- `metric`: `winRate | tournamentsWon | gamesWon` (default: winRate)
- `gameMode` (optional): Filter by game mode
- `limit` (optional): Default 100

**Response:** `200 OK`
```json
{
  "leaderboard": [
    {
      "rank": 1,
      "user": { /* user object */ },
      "value": 75.5,
      "gamesPlayed": 100
    }
  ],
  "currentUser": {
    "rank": 42,
    "value": 59.52
  }
}
```

---

### Blockchain Integration

#### `POST /api/blockchain/sync/:tournamentId`
Sync tournament to blockchain (creator only). **Auth Required**

**Response:** `202 Accepted`
```json
{
  "blockchainRecord": {
    "id": 1,
    "tournamentId": 1,
    "status": "pending",
    "transactionHash": null,
    "createdAt": "2025-01-15T19:00:00Z"
  },
  "estimatedConfirmationTime": 30
}
```

**Errors:**
- `403 Forbidden` - Not creator
- `400 Bad Request` - Tournament not finished
- `409 Conflict` - Already synced

---

#### `GET /api/blockchain/verify/:tournamentId`
Verify tournament on blockchain. **Auth Required**

**Response:** `200 OK`
```json
{
  "verified": true,
  "blockchainRecord": {
    "id": 1,
    "tournamentId": 1,
    "transactionHash": "0x1234...",
    "contractAddress": "0x6B6E...",
    "blockNumber": 12345,
    "network": "avalanche-fuji",
    "status": "confirmed",
    "tournamentData": {
      "players": [ /* player aliases */ ],
      "matches": [ /* match results */ ],
      "winner": "Player One"
    },
    "syncedAt": "2025-01-15T19:01:30Z"
  },
  "explorerUrl": "https://testnet.snowtrace.io/tx/0x1234..."
}
```

---

#### `GET /api/blockchain/records`
List blockchain records. **Auth Required**

**Query Parameters:**
- `status` (optional): `pending | confirmed | failed`
- `limit`, `offset`

**Response:** `200 OK` (list of blockchain records)

---

### CLI & API Integration (Server-Side Pong)

#### `POST /api/cli/auth`
Authenticate CLI client.

**Request Body:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Response:** `200 OK`
```json
{
  "accessToken": "...",
  "refreshToken": "...",
  "user": { /* user object */ },
  "apiVersion": "1.0"
}
```

---

#### `GET /api/cli/matches/available`
Get available matches for CLI players. **Auth Required**

**Response:** `200 OK`
```json
{
  "matches": [
    {
      "id": 123,
      "opponent": { /* user object */ },
      "gameMode": "classic",
      "status": "waiting",
      "createdAt": "2025-01-15T19:00:00Z"
    }
  ]
}
```

---

#### `POST /api/cli/matches/:id/join`
CLI player joins match. **Auth Required**

**Response:** `200 OK`
```json
{
  "gameSession": {
    "id": 1,
    "sessionToken": "...",
    "websocketUrl": "wss://...",
    "gameState": { /* initial state */ }
  }
}
```

---

## WebSocket Events (Real-Time Gameplay)

### Connection
```
wss://api.example.com/game?sessionToken=<token>
```

### Client → Server Events

#### `paddle_move`
```json
{
  "event": "paddle_move",
  "y": 250,
  "timestamp": 1705334400000
}
```

#### `player_ready`
```json
{
  "event": "player_ready"
}
```

#### `chat_message` (in-game chat) ????
```json
{
  "event": "chat_message",
  "message": "Good game!"
}
```

### Server → Client Events

#### `game_state`
Sent every frame (60 FPS).
```json
{
  "event": "game_state",
  "timestamp": 1705334400000,
  "ball": { "x": 400, "y": 300, "vx": 5, "vy": 3 },
  "paddles": {
    "player1": { "y": 250 },
    "player2": { "y": 300 }
  },
  "scores": { "player1": 2, "player2": 1 }
}
```

#### `score_update`
```json
{
  "event": "score_update",
  "player": 1,
  "newScore": 3
}
```

#### `game_finished`
```json
{
  "event": "game_finished",
  "winner": 1,
  "finalScores": { "player1": 5, "player2": 3 },
  "matchId": 123
}
```

#### `player_disconnected`
```json
{
  "event": "player_disconnected",
  "player": 2,
  "reason": "timeout"
}
```

#### `error`
```json
{
  "event": "error",
  "code": "INVALID_MOVE",
  "message": "Paddle position out of bounds"
}
```

---

## 📝 Common Response Patterns

### Success Response
```json
{
  "data": { /* resource or result */ },
  "message": "Optional success message"
}
```

### Error Response
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Username must be between 3-20 characters",
    "details": {
      "field": "username",
      "constraint": "length"
    }
  }
}
```

### Pagination Response
```json
{
  "data": [ /* array of items */ ],
  "pagination": {
    "total": 100,
    "limit": 20,
    "offset": 0,
    "hasMore": true
  }
}
```

---

## Security Notes
**HTTPS Only**: All connections must use TLS
**CORS**
**SQL Injection**
**XSS Protection**: Input sanitization
**Password Hashing**: bcrypt or argon2
**JWT**
**TOTP**: 30-second window, 6 digits
**Refresh Token**: not stored in database
**WebSocket**: Authenticated via session token

---

## Status Codes Summary

- `200 OK` - Success
- `201 Created` - Resource created
- `204 No Content` - Success (no body)
- `400 Bad Request` - Invalid input
- `401 Unauthorized` - Auth required/failed
- `403 Forbidden` - No permission
- `404 Not Found` - Resource not found
- `409 Conflict` - Resource conflict
- `413 Payload Too Large` - File too big
- `429 Too Many Requests` - Rate limited
- `500 Internal Server Error` - Server error
- `503 Service Unavailable` - Maintenance

## ERD Diagram

[see diagram](https://www.mermaidchart.com/play#pako:eNq9V0tv4zYQ_iuETy1goxv3UuS2QLGXPWyBxaIXA8KYGslMKFLlI14jm__eGVFKZJt0nHTRHIJEMx85882Tjwtpa1zcLtD9qaB10G2MoJ_o0Xnx48dqZR9FsNEZ6NAEL26FdAgB_UW9qtdwYMmt6MEFJVVfwHQQ5A5ZcbNgkBfgRULfbBZvA6yzgMYpNLXfqZ5ByqigCra0ZHvl0XtlzWA6H5_R438qH2CgYwejypylS4RcArw4J60JoExZdautvJc70qkcSutqRqW_sK6UScDpwIKHiUKsiZaJu7m_j-kf_lEmYItOqFr89fnlsw9OmXZQZ_vEt890ZjTqn4hL8ftq_UGQic5Ph88g2IHSx_qNdeLLxxh2GfUevN-TbxXRtyOMiVrDVqP4ZUAkg3_NAGvl2cdqMG-z4DtmbC7FBRPhAQK4KjpNwBobiDoIwsdeWyCWMxALZEzVO_ugamJrs2itbTX5xvYW9YnUiQXRE2zCZwDBhp4iSEUYRm_Wnz4uBRrpDn04tmlrrUYwQvlq3UCFhgmrZ740oD0WENZoZZixPW49pRrdxykfj4gKqkP62vVCgw9kF5qcMLWMuoKQk8a-PpI-zRNxXr2vp-P0eahQkn3i9HJIvPpwTOekmc6f6UpUD1nmk_dcMgSgD0sBUiJzvkzFeEz-T_F-XvfXez9caEcCzvwYC8H2gZoA6NkdgyhHUkdNZmpgm8V69UdWCb6XlU45dNgq-gZsw1Lw8c62jhoTdQFq0X53TOZ0x14ZM4vs1ATyvNNvV-Z9uqYgPg1aISzPHl8fnRn4JEDZ7H1udFzrLSfyOO1yHStJKtAK_NgewFhz6Gz0vw3gHKtUttwVtg6GMu-tVxyXQmNArSgfmJwcb3eWukaBtmkYvZ-rUz5uHm5yDjkbDXt0Q-2dxtCgOnqXz1yyqzKx2w4te_Kf5OmkHGZcUUohHBeSy-KbytO4xjK6IC5UgYgm0EjN1U-xhb1aeSNyWBw6WhUJLKnXeyWJWOp8MvpguznizhN146IRAoH5Qt8j98ne7tHFnu7CIP_vqj1efq5PwpQer0TybXkwxSMZUwV7jybtQpyqf-P2a5q4kF-GnuO4BxXGURRobL2EcMl7D-2QBuXJUjALD53C8dyC1lz0FB6oa8qj4e8h9_yl1NcEN_JAJ3QX9NZFvZPlIQ3Ctw_Qs5R4Ol1kx139PevDuYyp86nt1yXp3pqSSFsfLvW58tFznewFtBqCLvWMmbCCll8WMzNqlKqjVWDPj4mUFBK0jBpCfg5ra1qiv2IA5STCfWYLic5x487pXLn-ZN44P2POTqu0A-O5cKgCh1fFt3MdfobR4AgVVQY3yfNrBhvH4XG-a2GgR8s98UlvCQ2Gxt-qiXfqqt5MdzfKdVzMDb2VMmU8c5FYBO6zBnq_s_RMaegx6GnJL5ScPxj5vjbqsKGTd6lp_deqen7VpAZ4_nrDByWRnrONHTYUu6dDluLL17xX-L1XZNy1bi2e_gVkiYne)

<details>

<summary>Mermaid chart</summary>

```
erDiagram
    users ||--o{ tournaments : creates
    users ||--o{ tournament_players : participates
    users ||--o{ matches : "plays as player1"
    users ||--o{ matches : "plays as player2"
    users ||--o{ friendships : initiates
    users ||--o{ game_sessions : plays
    users ||--o{ user_stats : has
    tournaments ||--o{ tournament_players : has
    tournaments ||--o{ matches : contains
    tournaments ||--o{ blockchain_records : recorded_in
    matches ||--o{ game_sessions : "played in"
    
    users {
        integer id PK
        string username UK "unique, 3-20 chars"
        string email UK "unique, for OAuth"
        string password_hash "nullable (OAuth users)"
        string display_name "for tournaments, 20 chars"
        string avatar_url "default or uploaded"
        string oauth_provider "google, null"
        string oauth_id "unique per provider"
        string totp_secret "for 2FA, encrypted"
        boolean is_2fa_enabled "default false"
        boolean is_online "websocket status"
        timestamp last_seen
        timestamp created_at
        timestamp updated_at
    }
    
    friendships {
        integer id PK
        integer user_id FK "requester"
        integer friend_id FK "receiver"
        string status "pending, accepted, blocked"
        timestamp created_at
        timestamp updated_at
    }
    
    tournaments {
        integer id PK
        integer creator_id FK
        string name "optional tournament name"
        integer min_players "2-8"
        integer max_players "2-8"
        string status "registration, in_progress, finished"
        integer winner_id FK "nullable"
        timestamp started_at
        timestamp finished_at
        timestamp created_at
    }
    
    tournament_players {
        integer id PK
        integer tournament_id FK
        integer user_id FK "nullable for guest players"
        string player_alias "for anonymous/guest"
        integer seed "bracket position"
        boolean is_eliminated
        timestamp joined_at
    }
    
    matches {
        integer id PK
        integer tournament_id FK "nullable for 1v1"
        integer round "1, 2, 3 for bracket"
        integer match_number "position in round"
        integer player1_id FK
        integer player2_id FK
        integer player1_score
        integer player2_score
        integer winner_id FK "nullable until finished"
        string status "pending, in_progress, finished"
        string game_mode "classic, 3d, custom"
        json game_settings "speed, powerups, etc"
        timestamp started_at
        timestamp finished_at
        timestamp created_at
    }
    
    game_sessions {
        integer id PK
        integer match_id FK
        integer player1_id FK
        integer player2_id FK
        string session_token UK "for WebSocket auth"
        string status "waiting, active, finished, disconnected"
        json game_state "ball pos, paddle pos, scores"
        integer player1_latency "ms"
        integer player2_latency "ms"
        timestamp last_update
        timestamp created_at
        timestamp finished_at
    }
    
    user_stats {
        integer id PK
        integer user_id FK
        integer games_played
        integer games_won
        integer games_lost
        integer tournaments_played
        integer tournaments_won
        integer total_score
        integer total_score_against
        decimal win_rate "calculated"
        integer longest_win_streak
        integer current_win_streak
        timestamp updated_at
    }
    
    blockchain_records {
        integer id PK
        integer tournament_id FK
        string transaction_hash UK
        string contract_address
        integer block_number
        string network "avalanche-fuji"
        string status "pending, confirmed, failed"
        json tournament_data "snapshot of results"
        timestamp synced_at
        timestamp created_at
    }
    
    refresh_tokens {
        integer id PK
        integer user_id FK
        string token UK
        string device_info "browser, OS"
        timestamp expires_at
        timestamp created_at
    }
```

</details>

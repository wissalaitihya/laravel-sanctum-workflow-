# 🛡️ Laravel 13 API & Sanctum Authentication Workflow

---

## Phase 1 — Token Generation (Login Path)

```text
┌──────────────────────┐
│      Postman         │
│  POST /api/login     │
│  Content-Type: json  │
│  { email, password } │
└──────────┬───────────┘
           │ ① Send credentials
           ▼
┌──────────────────────┐
│   routes/api.php     │
│  Route::post(        │
│   '/login',          │
│   AuthController     │
│  )                   │
└──────────┬───────────┘
           │ ② Forward to controller
           ▼
┌──────────────────────┐
│  AuthController      │
│    @login()          │
│                      │
│  $request->validate  │
│  Auth::attempt()     │
└──────────┬───────────┘
           │ ③ Verify credentials
           ▼
┌──────────────────────┐
│    users table       │
│  ┌────────────────┐  │
│  │ id │email│pass │  │
│  └────────────────┘  │
└──────────┬───────────┘
           │ ④ User found & valid
           ▼
┌──────────────────────┐
│  Laravel Sanctum     │
│  createToken(        │
│   'auth_token'       │
│  )->plainTextToken   │
└──────────┬───────────┘
           │ ⑤ Store hashed token
           ▼
┌──────────────────────┐
│ personal_access_     │
│ tokens               │
│ ┌──────────────────┐ │
│ │ id │ token(hash) │ │
│ │ user_id │ name   │ │
│ └──────────────────┘ │
└──────────┬───────────┘
           │ ⑥ Return token to client
           ▼
┌──────────────────────┐
│   HTTP 201 Created   │
│  {                   │
│    "user": { ... },  │
│    "token": "1|abc…" │
│  }                   │
└──────────────────────┘
```

---

## Phase 2 — Authenticated Request (Protected Path)

```text
┌──────────────────────┐
│      Postman         │
│  GET /api/campaigns  │
└──────────┬───────────┘
           │ ① Attach token to header
           │
           │  Authorization: Bearer 1|abc…
           │
           ▼
┌──────────────────────┐
│   routes/api.php     │
│  Route::middleware(  │
│   'auth:sanctum'     │
│  )->group(...)       │
└──────────┬───────────┘
           │ ② Route is protected
           ▼
┌──────────────────────┐
│   Sanctum Guard      │
│                      │
│  Extract Bearer      │
│  token from header   │
│  Split → id|hash     │
└──────────┬───────────┘
           │ ③ Validate token
           ▼
┌──────────────────────┐
│ personal_access_     │
│ tokens               │
│                      │
│  ✓ Token exists?     │
│  ✓ Not revoked?      │
│  ✓ Belongs to user?  │
│  ✓ Hash matches?     │
└──────────┬───────────┘
           │ ④ Decision
           ▼
     ◇ Token Valid? ◇
           │
      ┌────┴─────┐
      │          │
     NO         YES
      │          │
      ▼          ▼
┌──────────┐  ┌──────────────────────┐
│ HTTP 401 │  │  Sanctum attaches    │
│          │  │  user to $request    │
│ {        │  │  $request->user()    │
│  message:│  └──────────┬───────────┘
│  Unauth. │             │ ⑤ Proceed to controller
│ }        │             ▼
└──────────┘  ┌──────────────────────┐
              │ CampaignController   │
              │   @index()           │
              │                      │
              │ Campaign::query()    │
              │   ->paginate(15)     │
              └──────────┬───────────┘
                         │ ⑥ Query database
                         ▼
              ┌──────────────────────┐
              │   campaigns table    │
              │ ┌──────────────────┐ │
              │ │ id │title │ body │ │
              │ └──────────────────┘ │
              └──────────┬───────────┘
                         │ ⑦ Return raw data
                         ▼
              ┌──────────────────────┐
              │   CampaignResource   │
              │                      │
              │  Transforms Eloquent │
              │  model → strict JSON │
              └──────────┬───────────┘
                         │ ⑧ Return response
                         ▼
              ┌──────────────────────┐
              │    HTTP 200 OK       │
              │  {                   │
              │    "data": [         │
              │      { id, title }   │
              │    ]                 │
              │  }                   │
              └──────────────────────┘
```

---

## Stateless API

```text
┌─────────────────────────────────────────────────────┐
│                   STATELESS API                     │
│                                                     │
│  ✅ Authentication via Bearer Tokens only           │
│  ✅ No Cookies                                      │
│  ✅ No Sessions                                     │
│  ✅ No CSRF Tokens                                  │
│                                                     │
│  Every request is self-contained.                   │
│  The server holds zero session state between calls. │
└─────────────────────────────────────────────────────┘
```

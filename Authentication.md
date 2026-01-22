## Login

- URL

```
POST: /api/v1/auth/login
```

- PAYLOAD

```
{
  "email": "superadmin@example.com",
  "password": "password123"
}

```

- Response

```
Body:
{
  "code": 200,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 86400,
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer"
  },
  "message": "Operation successful",
  "success": true,
  "timestamp": "string"
}
```

## Register

- URL

```
POST: /api/v1/auth/register
```

- PAYLOAD

```
{
  "email": "patient@example.com",
  "name": "John Doe",
  "password": "password123"
}

```

- Response

```
Body:
{
  "code": 201,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 86400,
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer",
    "user": {
      "created_at": "string",
      "email": "patient@example.com",
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "John Doe",
      "role": "patient",
      "updated_at": "string"
    }
  },
  "message": "Operation successful",
  "success": true,
  "timestamp": "string"
}
```

## Refresh Token

- URL

```
POST: /api/v1/auth/register
```

- PAYLOAD

```
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}

```

- Response

```
Body:
{
  "code": 200,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 86400,
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Logout

- URL

```
POST: /api/v1/auth/logout
```

```
Authentication: Bearer <Token>
```

- Response

```
Body:
{
  "code": 200,
  "data": "string",
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Get Profiles

- URL

```
GET: /api/v1/auth/profile
```

```
Authentication: Bearer <Token>
```

- Response

```
Body:
{
  "code": 200,
  "data": {
    "created_at": "string",
    "email": "patient@example.com",
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "role": "patient",
    "updated_at": "string"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## List All Permissions

- URL

```
GET: /api/v1/super-admin/permissions
```

- Response

```
Body:
{
  "code": 200,
  "data": [
    {
      "action": "read",
      "created_at": "string",
      "description": "View users",
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "users:read",
      "resource": "users"
    }
  ],
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## List All Roles

- URL

```
GET: /api/v1/super-admin/roles
```

- Response

```
Body:
{
  "code": 200,
  "data": [
    {
      "created_at": "string",
      "description": "Administrator role",
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "admin"
    }
  ],
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Add Roles

- URL

```
GET: /api/v1/super-admin/roles
```

- PAYLOAD

```
{
  "description": "Content moderator",
  "name": "moderator"
}

```

- Response

```
Body:
{
  "code": 201,
  "data": {
    "created_at": "string",
    "description": "Administrator role",
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "admin"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```
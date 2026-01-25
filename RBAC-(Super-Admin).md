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

## Get Role By UUID

- URL

```
GET: /api/v1/super-admin/roles/{uuid}
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Response

```
Body:
{
  "code": 200,
  "data": {
    "created_at": "string",
    "description": "Full system access",
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "superadmin"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Update Role By UUID

- URL

```
PUT: /api/v1/super-admin/roles
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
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
  "code": 200,
  "data": {
    "created_at": "string",
    "description": "Full system access",
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "superadmin"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Delete Role By UUID

- URL

```
DELETE: /api/v1/super-admin/roles/{uuid}
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Response

```
Body:
{
  "code": 200,
  "data": {
    "created_at": "string",
    "description": "Full system access",
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "superadmin"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```
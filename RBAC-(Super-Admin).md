# RBAC API Documentation

API endpoints untuk Role-Based Access Control (RBAC) module.

> **Authorization:** Semua endpoint membutuhkan `Bearer Token` dan role `super_admin`

---

# Permissions

## List All Permissions

- URL

```
GET: /api/v1/super-admin/permissions
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "name": "users:read",
      "description": "View users",
      "resource": "users",
      "action": "read",
      "created_at": "2026-01-26T10:00:00Z"
    },
    {
      "uuid": "660e8400-e29b-41d4-a716-446655440001",
      "name": "users:write",
      "description": "Create and update users",
      "resource": "users",
      "action": "write",
      "created_at": "2026-01-26T10:00:00Z"
    }
  ],
  "message": "Permissions retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Get Permission By UUID

- URL

```
GET: /api/v1/super-admin/permissions/{uuid}
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Response

```json
{
  "code": 200,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440000",
    "name": "users:read",
    "description": "View users",
    "resource": "users",
    "action": "read",
    "created_at": "2026-01-26T10:00:00Z"
  },
  "message": "Permission retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

- Error Response (404)

```json
{
  "code": 404,
  "error_code": -3001,
  "message": "Resource not found",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Create Permission

- URL

```
POST: /api/v1/super-admin/permissions
```

- Payload

```json
{
  "name": "alerts:read",
  "description": "Read access to alerts",
  "resource": "alerts",
  "action": "read"
}
```

- Response (201)

```json
{
  "code": 201,
  "data": {
    "uuid": "770e8400-e29b-41d4-a716-446655440002",
    "name": "alerts:read",
    "description": "Read access to alerts",
    "resource": "alerts",
    "action": "read",
    "created_at": "2026-01-26T10:26:00Z"
  },
  "message": "Permission created successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

- Error Response (400 - Validation)

```json
{
  "code": 400,
  "error_code": -2002,
  "errors": [
    {
      "field": "name",
      "message": "Name is required"
    },
    {
      "field": "action",
      "message": "Action must be one of: read, write, delete"
    }
  ],
  "message": "Validation failed",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

- Error Response (409 - Conflict)

```json
{
  "code": 409,
  "error_code": -3003,
  "message": "Resource already exists",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Update Permission

- URL

```
PUT: /api/v1/super-admin/permissions/{uuid}
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Payload

```json
{
  "name": "users:read",
  "description": "View all users in system"
}
```

- Response

```json
{
  "code": 200,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440000",
    "name": "users:read",
    "description": "View all users in system",
    "resource": "users",
    "action": "read",
    "created_at": "2026-01-26T10:00:00Z"
  },
  "message": "Permission updated successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Delete Permission

- URL

```
DELETE: /api/v1/super-admin/permissions/{uuid}
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Permission deleted successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

# Roles

## List All Roles

- URL

```
GET: /api/v1/super-admin/roles
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "name": "super_admin",
      "description": "Full system access",
      "created_at": "2026-01-26T10:00:00Z"
    },
    {
      "uuid": "660e8400-e29b-41d4-a716-446655440001",
      "name": "admin",
      "description": "Administrator role",
      "created_at": "2026-01-26T10:00:00Z"
    }
  ],
  "message": "Roles retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## List All Roles With Permissions

- URL

```
GET: /api/v1/super-admin/roles/permissions
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "name": "super_admin",
      "description": "Full system access",
      "created_at": "2026-01-26T10:00:00Z",
      "permissions": [
        {
          "uuid": "770e8400-e29b-41d4-a716-446655440002",
          "name": "users:read",
          "description": "View users",
          "resource": "users",
          "action": "read",
          "created_at": "2026-01-26T10:00:00Z"
        },
        {
          "uuid": "880e8400-e29b-41d4-a716-446655440003",
          "name": "users:write",
          "description": "Create and update users",
          "resource": "users",
          "action": "write",
          "created_at": "2026-01-26T10:00:00Z"
        }
      ]
    }
  ],
  "message": "Roles with permissions retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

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

```json
{
  "code": 200,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440000",
    "name": "super_admin",
    "description": "Full system access",
    "created_at": "2026-01-26T10:00:00Z"
  },
  "message": "Role retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Create Role

- URL

```
POST: /api/v1/super-admin/roles
```

- Payload

```json
{
  "name": "moderator",
  "description": "Content moderator"
}
```

- Response (201)

```json
{
  "code": 201,
  "data": {
    "uuid": "990e8400-e29b-41d4-a716-446655440004",
    "name": "moderator",
    "description": "Content moderator",
    "created_at": "2026-01-26T10:26:00Z"
  },
  "message": "Role created successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Update Role

- URL

```
PUT: /api/v1/super-admin/roles/{uuid}
```

- Parameters

```
uuid=990e8400-e29b-41d4-a716-446655440004
```

- Payload

```json
{
  "name": "moderator",
  "description": "Content and comment moderator"
}
```

- Response

```json
{
  "code": 200,
  "data": {
    "uuid": "990e8400-e29b-41d4-a716-446655440004",
    "name": "moderator",
    "description": "Content and comment moderator",
    "created_at": "2026-01-26T10:26:00Z"
  },
  "message": "Role updated successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Delete Role

- URL

```
DELETE: /api/v1/super-admin/roles/{uuid}
```

- Parameters

```
uuid=990e8400-e29b-41d4-a716-446655440004
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Role deleted successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

- Error Response (403 - Forbidden - System Role)

```json
{
  "code": 403,
  "error_code": -4001,
  "message": "Forbidden - cannot delete system role",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

# Role Permissions

## Get Role Permissions

- URL

```
GET: /api/v1/super-admin/roles/{uuid}/permissions
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "770e8400-e29b-41d4-a716-446655440002",
      "name": "users:read",
      "description": "View users",
      "resource": "users",
      "action": "read",
      "created_at": "2026-01-26T10:00:00Z"
    },
    {
      "uuid": "880e8400-e29b-41d4-a716-446655440003",
      "name": "users:write",
      "description": "Create and update users",
      "resource": "users",
      "action": "write",
      "created_at": "2026-01-26T10:00:00Z"
    }
  ],
  "message": "Role permissions retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Add Permissions to Role

- URL

```
POST: /api/v1/super-admin/roles/{uuid}/permissions
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Payload (by UUID)

```json
{
  "permissions": [
    {
      "uuid": "770e8400-e29b-41d4-a716-446655440002"
    },
    {
      "uuid": "880e8400-e29b-41d4-a716-446655440003"
    }
  ]
}
```

- Payload (by Resource:Action)

```json
{
  "permissions": [
    {
      "resource": "alerts",
      "action": "read"
    },
    {
      "resource": "alerts",
      "action": "write"
    }
  ]
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Permissions added to role successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Set Role Permissions (Replace All)

- URL

```
PUT: /api/v1/super-admin/roles/{uuid}/permissions
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Payload

```json
{
  "permissions": [
    {
      "resource": "users",
      "action": "read"
    }
  ]
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Role permissions updated successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Remove Permissions from Role

- URL

```
DELETE: /api/v1/super-admin/roles/{uuid}/permissions
```

- Parameters

```
uuid=550e8400-e29b-41d4-a716-446655440000
```

- Payload

```json
{
  "permissions": [
    {
      "uuid": "770e8400-e29b-41d4-a716-446655440002"
    }
  ]
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Permissions removed from role successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

# Bulk Role Permissions

## Bulk Add Permissions to Roles

- URL

```
POST: /api/v1/super-admin/roles/permissions/bulk
```

- Payload

```json
{
  "assignments": [
    {
      "role_uuid": "550e8400-e29b-41d4-a716-446655440000",
      "permissions": [
        {
          "resource": "alerts",
          "action": "read"
        }
      ]
    },
    {
      "role_uuid": "660e8400-e29b-41d4-a716-446655440001",
      "permissions": [
        {
          "resource": "users",
          "action": "read"
        }
      ]
    }
  ]
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Bulk permissions added successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Bulk Set Permissions to Roles (Replace All)

- URL

```
PUT: /api/v1/super-admin/roles/permissions/bulk
```

- Payload

```json
{
  "assignments": [
    {
      "role_uuid": "550e8400-e29b-41d4-a716-446655440000",
      "permissions": [
        {
          "resource": "alerts",
          "action": "read"
        },
        {
          "resource": "alerts",
          "action": "write"
        }
      ]
    }
  ]
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Bulk role permissions updated successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Bulk Remove Permissions from Roles

- URL

```
DELETE: /api/v1/super-admin/roles/permissions/bulk
```

- Payload

```json
{
  "assignments": [
    {
      "role_uuid": "550e8400-e29b-41d4-a716-446655440000",
      "permissions": [
        {
          "uuid": "770e8400-e29b-41d4-a716-446655440002"
        }
      ]
    }
  ]
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Bulk permissions removed successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

# User Roles

## Get User Roles

- URL

```
GET: /api/v1/super-admin/users/{userUuid}/roles
```

- Parameters

```
userUuid=550e8400-e29b-41d4-a716-446655440000
```

- Response

```json
{
  "code": 200,
  "data": {
    "user_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "roles": [
      {
        "uuid": "660e8400-e29b-41d4-a716-446655440001",
        "name": "admin",
        "description": "Administrator role",
        "created_at": "2026-01-26T10:00:00Z"
      }
    ]
  },
  "message": "User roles retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Assign Role to User

- URL

```
POST: /api/v1/super-admin/users/{userUuid}/roles
```

- Parameters

```
userUuid=550e8400-e29b-41d4-a716-446655440000
```

- Payload

```json
{
  "role_uuid": "660e8400-e29b-41d4-a716-446655440001"
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Role assigned to user successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Remove Role from User

- URL

```
DELETE: /api/v1/super-admin/users/{userUuid}/roles/{roleUuid}
```

- Parameters

```
userUuid=550e8400-e29b-41d4-a716-446655440000
roleUuid=660e8400-e29b-41d4-a716-446655440001
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Role removed from user successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

# Auth - My Roles & Permissions

## Get My Roles

- URL

```
GET: /api/v1/auth/my-roles
```

- Response

```json
{
  "code": 200,
  "data": {
    "user_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "roles": [
      {
        "uuid": "660e8400-e29b-41d4-a716-446655440001",
        "name": "admin",
        "description": "Administrator role",
        "created_at": "2026-01-26T10:00:00Z"
      }
    ]
  },
  "message": "User roles retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

## Get My Permissions

- URL

```
GET: /api/v1/auth/my-permissions
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "770e8400-e29b-41d4-a716-446655440002",
      "name": "users:read",
      "description": "View users",
      "resource": "users",
      "action": "read",
      "created_at": "2026-01-26T10:00:00Z"
    },
    {
      "uuid": "880e8400-e29b-41d4-a716-446655440003",
      "name": "alerts:read",
      "description": "View alerts",
      "resource": "alerts",
      "action": "read",
      "created_at": "2026-01-26T10:00:00Z"
    }
  ],
  "message": "User permissions retrieved successfully",
  "status": true,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

---

# Common Error Responses

## 401 Unauthorized

```json
{
  "code": 401,
  "error_code": -1001,
  "message": "Unauthorized - invalid or expired token",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

## 403 Forbidden

```json
{
  "code": 403,
  "error_code": -4001,
  "message": "Forbidden - insufficient permissions",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

## 404 Not Found

```json
{
  "code": 404,
  "error_code": -3001,
  "message": "Resource not found",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

## 409 Conflict

```json
{
  "code": 409,
  "error_code": -3003,
  "message": "Resource already exists",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

## 422 Validation Error

```json
{
  "code": 422,
  "error_code": -2002,
  "errors": [
    {
      "field": "name",
      "message": "Name is required"
    }
  ],
  "message": "Validation failed",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

## 500 Internal Server Error

```json
{
  "code": 500,
  "error_code": -5001,
  "message": "Internal server error",
  "status": false,
  "timestamp": "2026-01-26T10:26:00Z"
}
```

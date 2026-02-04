# Staff Management API

Complete API documentation for the Staff Management module with building-based room assignment authorization.

## Table of Contents
- [Staff CRUD Operations](#staff-crud-operations)
- [Staff Management](#staff-management)
- [Room Assignments](#room-assignments)
- [Account Management](#account-management)
- [Authorization Rules](#authorization-rules)
- [Common Error Responses](#common-error-responses)

---

# Staff CRUD Operations

## Get All Staff

- URL

```
GET: /api/v1/staff
```

- Query Parameters

```
type=nurse           # Optional: Filter by staff type (nurse, doctor, manager, super_admin, head_nurse)
department=ICU       # Optional: Filter by department
shift=morning        # Optional: Filter by shift (morning, afternoon, night, on_call)
on_duty=true         # Optional: Filter by on-duty status (true/false)
page=1               # Optional: Page number (default: 1)
limit=10             # Optional: Items per page (default: 10)
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "00000000-0000-0000-0002-000000000002",
      "user_uuid": "00000000-0000-0000-0000-000000000011",
      "employee_id": "DOC-001",
      "type": "doctor",
      "department": "General Medicine",
      "shift": "morning",
      "on_duty": true,
      "phone": "+62822222222",
      "created_at": "2026-02-03T11:31:14.137032Z",
      "updated_at": "2026-02-03T11:31:14.137032Z",
      "user_name": "Dr. John Smith",
      "user_email": "doctor@hospital.com",
      "user_role": "doctor",
      "user_is_active": true,
      "user_last_login": "2026-02-03T12:00:00Z",
      "roles": []
    }
  ],
  "message": "Data berhasil diambil",
  "meta": {
    "is_back": false,
    "is_next": true,
    "page": 1,
    "page_size": 10,
    "total": 25,
    "total_page": 3
  },
  "status": true,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

---

## Get On-Duty Staff

- URL

```
GET: /api/v1/staff/on-duty
```

- Query Parameters

```
type=nurse  # Optional: Filter by staff type
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "00000000-0000-0000-0002-000000000003",
      "user_uuid": "00000000-0000-0000-0000-000000000012",
      "employee_id": "NRS-001",
      "type": "nurse",
      "department": "General Ward",
      "shift": "morning",
      "on_duty": true,
      "phone": "+62833333333",
      "created_at": "2026-01-25T13:28:21.372065Z",
      "updated_at": "2026-01-25T13:28:21.372065Z",
      "user_name": "Nurse Alice",
      "user_email": "nurse1@hospital.com",
      "user_role": "nurse",
      "user_is_active": true,
      "roles": []
    }
  ],
  "message": "Data berhasil diambil",
  "status": true,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

---

## Get Staff by ID

- URL

```
GET: /api/v1/staff/{uuid}
```

- Parameters

```
uuid=00000000-0000-0000-0002-000000000002
```

- Response

```json
{
  "code": 200,
  "data": {
    "uuid": "00000000-0000-0000-0002-000000000002",
    "user_uuid": "00000000-0000-0000-0000-000000000011",
    "employee_id": "DOC-001",
    "type": "doctor",
    "department": "General Medicine",
    "shift": "morning",
    "on_duty": true,
    "phone": "+62822222222",
    "created_at": "2026-02-03T11:31:14.137032Z",
    "updated_at": "2026-02-03T11:31:14.137032Z",
    "user_name": "Dr. John Smith",
    "user_email": "doctor@hospital.com",
    "user_role": "doctor",
    "user_is_active": true,
    "user_last_login": "2026-02-03T12:00:00Z",
    "roles": []
  },
  "message": "Data berhasil diambil",
  "status": true,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

---

## Create Staff

- URL

```
POST: /api/v1/staff
```

- Payload

```json
{
  "user_id": "550e8400-e29b-41d4-a716-446655440000",
  "employee_id": "NRS-003",
  "type": "nurse",
  "department": "Emergency",
  "shift": "night",
  "phone": "+628123456789"
}
```

- Response

```json
{
  "code": 201,
  "data": {
    "uuid": "660e8400-e29b-41d4-a716-446655440001",
    "user_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "employee_id": "NRS-003",
    "type": "nurse",
    "department": "Emergency",
    "shift": "night",
    "on_duty": false,
    "phone": "+628123456789",
    "created_at": "2026-02-03T12:00:00Z",
    "updated_at": "2026-02-03T12:00:00Z",
    "user_name": "Nurse Sarah",
    "user_email": "sarah@hospital.com",
    "user_role": "nurse",
    "user_is_active": true,
    "roles": []
  },
  "message": "Data berhasil dibuat",
  "status": true,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

---

## Update Staff

- URL

```
PUT: /api/v1/staff/{uuid}
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Payload

```json
{
  "department": "ICU",
  "shift": "morning",
  "phone": "+628987654321"
}
```

- Response

```json
{
  "code": 200,
  "data": {
    "uuid": "660e8400-e29b-41d4-a716-446655440001",
    "user_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "employee_id": "NRS-003",
    "type": "nurse",
    "department": "ICU",
    "shift": "morning",
    "on_duty": false,
    "phone": "+628987654321",
    "created_at": "2026-02-03T12:00:00Z",
    "updated_at": "2026-02-03T12:05:00Z",
    "user_name": "Nurse Sarah",
    "user_email": "sarah@hospital.com",
    "user_role": "nurse",
    "user_is_active": true,
    "roles": []
  },
  "message": "Data berhasil diupdate",
  "status": true,
  "timestamp": "2026-02-03T12:05:00Z"
}
```

---

## Delete Staff

- URL

```
DELETE: /api/v1/staff/{uuid}
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Data berhasil dihapus",
  "status": true,
  "timestamp": "2026-02-03T12:10:00Z"
}
```

---

# Staff Management

## Update Staff Shift

- URL

```
PUT: /api/v1/staff/{uuid}/shift
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Payload

```json
{
  "shift": "afternoon"
}
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Data berhasil diupdate",
  "status": true,
  "timestamp": "2026-02-03T12:15:00Z"
}
```

---

## Toggle On-Duty Status

- URL

```
POST: /api/v1/staff/{uuid}/toggle-duty
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Data berhasil diupdate",
  "status": true,
  "timestamp": "2026-02-03T12:20:00Z"
}
```

---

# Room Assignments

## Get Staff Room Assignments

- URL

```
GET: /api/v1/staff/{uuid}/rooms
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Response

```json
{
  "code": 200,
  "data": [
    {
      "uuid": "770e8400-e29b-41d4-a716-446655440002",
      "room_uuid": "880e8400-e29b-41d4-a716-446655440003",
      "is_primary": true,
      "assigned_at": "2026-02-03T10:00:00Z"
    },
    {
      "uuid": "990e8400-e29b-41d4-a716-446655440004",
      "room_uuid": "aa0e8400-e29b-41d4-a716-446655440005",
      "is_primary": false,
      "assigned_at": "2026-02-03T11:00:00Z"
    }
  ],
  "message": "Data berhasil diambil",
  "status": true,
  "timestamp": "2026-02-03T12:25:00Z"
}
```

---

## Assign Staff to Room

- URL

```
POST: /api/v1/staff/{uuid}/rooms
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Payload

```json
{
  "room_id": "880e8400-e29b-41d4-a716-446655440003",
  "is_primary": true
}
```

- Response (Success)

```json
{
  "code": 200,
  "data": null,
  "message": "Staff successfully assigned to room",
  "status": true,
  "timestamp": "2026-02-03T12:30:00Z"
}
```

- Response (Error - Head Nurse Wrong Building)

```json
{
  "code": 400,
  "error_code": -2001,
  "message": "Head nurse can only assign staff to rooms in their assigned building",
  "status": false,
  "timestamp": "2026-02-03T12:30:00Z"
}
```

**Note**: See [Authorization Rules](#authorization-rules) for building-based authorization details.

---

## Remove Staff from Room

- URL

```
DELETE: /api/v1/staff/{uuid}/rooms/{roomId}
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
roomId=880e8400-e29b-41d4-a716-446655440003
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Staff successfully removed from room",
  "status": true,
  "timestamp": "2026-02-03T12:35:00Z"
}
```

**Note**: Same authorization rules apply as Assign Staff to Room.

---

# Account Management

## Activate Staff Account

- URL

```
POST: /api/v1/staff/{uuid}/activate
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Staff account successfully activated",
  "status": true,
  "timestamp": "2026-02-03T12:40:00Z"
}
```

---

## Deactivate Staff Account

- URL

```
POST: /api/v1/staff/{uuid}/deactivate
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Response

```json
{
  "code": 200,
  "data": null,
  "message": "Staff account successfully deactivated",
  "status": true,
  "timestamp": "2026-02-03T12:45:00Z"
}
```

**Note**: Deactivated users cannot login to the system.

---

## Reset Staff Password

- URL

```
POST: /api/v1/staff/{uuid}/reset-password
```

- Parameters

```
uuid=660e8400-e29b-41d4-a716-446655440001
```

- Response

```json
{
  "code": 200,
  "data": {
    "new_password": "TempPass123!"
  },
  "message": "Password successfully reset",
  "status": true,
  "timestamp": "2026-02-03T12:50:00Z"
}
```

**Note**: The new password is randomly generated and returned in the response. Make sure to save it and provide it to the staff member.

---

# Authorization Rules

## Staff Types

| Type | Value | Description |
|------|-------|-------------|
| **Nurse** | `nurse` | Regular nursing staff |
| **Doctor** | `doctor` | Medical doctors |
| **Manager** | `manager` | Hospital managers |
| **Super Admin** | `super_admin` | System administrators |
| **Head Nurse** | `head_nurse` | Nursing supervisors |

---

## Room Assignment Authorization

### Permission Required

All room assignment operations require `staff:write` permission.

### Role-Based Authorization

| Role | Can Assign/Remove Nurses? | Scope |
|------|--------------------------|-------|
| **super_admin** | ✅ Yes | All rooms in all buildings |
| **manager** | ✅ Yes | All rooms in all buildings |
| **head_nurse** | ✅ Yes | Only rooms in buildings they manage* |
| **nurse** | ❌ No | - |
| **doctor** | ❌ No | - |

### Building-Based Authorization for Head Nurse

**How it works:**

1. Head nurses are assigned to specific rooms via `staff_room_assignments` table
2. When assigning/removing a nurse, the system checks if the head nurse has **any room assignment** in the **same building** as the target room
3. If yes → Assignment allowed ✅
4. If no → Assignment denied ❌

**Example Scenario:**

```
Head Nurse: Jane Smith
Assigned Rooms: 
  - Room 101 (Building A, Floor 1)
  - Room 105 (Building A, Floor 1)

Target Room: Room 102 (Building A, Floor 1)
Result: ✅ ALLOWED (same building)

Target Room: Room 201 (Building B, Floor 2)
Result: ❌ DENIED (different building)
```

**Error Response:**

```json
{
  "code": 400,
  "error_code": -2001,
  "message": "Head nurse can only assign staff to rooms in their assigned building",
  "status": false,
  "timestamp": "2026-02-04T13:00:00Z"
}
```

---

## Example Workflow

### 1. Create Head Nurse

```http
POST /api/v1/staff
Content-Type: application/json
Authorization: Bearer {admin_token}

{
  "user_id": "user-uuid",
  "employee_id": "HN001",
  "type": "head_nurse",
  "department": "Nursing",
  "shift": "morning",
  "phone": "+628123456789"
}
```

### 2. Assign Head Nurse to Room in Building A

```http
POST /api/v1/staff/{head_nurse_uuid}/rooms
Content-Type: application/json
Authorization: Bearer {admin_token}

{
  "room_id": "room-101-uuid",  // Room 101 in Building A
  "is_primary": true
}
```

### 3. Head Nurse Assigns Nurse to Same Building (✅ Success)

```http
POST /api/v1/staff/{nurse_uuid}/rooms
Content-Type: application/json
Authorization: Bearer {head_nurse_token}

{
  "room_id": "room-102-uuid",  // Room 102 in Building A
  "is_primary": false
}
```

Response:
```json
{
  "code": 200,
  "data": null,
  "message": "Staff successfully assigned to room",
  "status": true
}
```

### 4. Head Nurse Assigns Nurse to Different Building (❌ Denied)

```http
POST /api/v1/staff/{nurse_uuid}/rooms
Content-Type: application/json
Authorization: Bearer {head_nurse_token}

{
  "room_id": "room-201-uuid",  // Room 201 in Building B
  "is_primary": false
}
```

Response:
```json
{
  "code": 400,
  "error_code": -2001,
  "message": "Head nurse can only assign staff to rooms in their assigned building",
  "status": false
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
  "timestamp": "2026-02-03T12:00:00Z"
}
```

## 403 Forbidden

```json
{
  "code": 403,
  "error_code": -4001,
  "message": "Forbidden - insufficient permissions",
  "status": false,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

**Note**: Staff endpoints require `staff:read`, `staff:write`, or `staff:delete` permissions depending on the operation.

## 404 Not Found

```json
{
  "code": 404,
  "error_code": -3001,
  "message": "Resource not found",
  "status": false,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

## 409 Conflict

```json
{
  "code": 409,
  "error_code": -3003,
  "message": "Resource already exists",
  "status": false,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

**Example**: Attempting to create a staff record for a user who already has one.

## 422 Validation Error

```json
{
  "code": 422,
  "error_code": -2002,
  "errors": [
    {
      "field": "employee_id",
      "message": "Employee ID is required"
    },
    {
      "field": "type",
      "message": "Type must be one of: nurse, doctor, manager, super_admin, head_nurse"
    }
  ],
  "message": "Validation failed",
  "status": false,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

## 500 Internal Server Error

```json
{
  "code": 500,
  "error_code": -5001,
  "message": "Internal server error",
  "status": false,
  "timestamp": "2026-02-03T12:00:00Z"
}
```

---

# Field Descriptions

## Staff Response Fields

| Field | Type | Description |
|-------|------|-------------|
| `uuid` | string | Staff unique identifier |
| `user_uuid` | string | Associated user account UUID |
| `employee_id` | string | Employee identification number |
| `type` | string | Staff type: `nurse`, `doctor`, `manager`, `super_admin`, `head_nurse` |
| `department` | string | Department name |
| `shift` | string | Work shift: `morning`, `afternoon`, `night`, `on_call` |
| `on_duty` | boolean | Current on-duty status |
| `phone` | string | Contact phone number |
| `created_at` | string | Creation timestamp (ISO 8601) |
| `updated_at` | string | Last update timestamp (ISO 8601) |
| `user_name` | string | User's full name |
| `user_email` | string | User's email address |
| `user_role` | string | User's system role |
| `user_is_active` | boolean | User account active status |
| `user_last_login` | string | Last login timestamp (ISO 8601, optional) |
| `roles` | array | RBAC roles assigned to user |

---

# Permissions Required

| Endpoint | Permission |
|----------|------------|
| GET /staff | `staff:read` |
| GET /staff/:uuid | `staff:read` |
| GET /staff/on-duty | `staff:read` |
| GET /staff/:uuid/rooms | `staff:read` |
| POST /staff | `staff:write` |
| PUT /staff/:uuid | `staff:write` |
| PUT /staff/:uuid/shift | `staff:write` |
| POST /staff/:uuid/toggle-duty | `staff:write` |
| POST /staff/:uuid/rooms | `staff:write` + role-based authorization |
| POST /staff/:uuid/activate | `staff:write` |
| POST /staff/:uuid/deactivate | `staff:write` |
| POST /staff/:uuid/reset-password | `staff:write` |
| DELETE /staff/:uuid | `staff:delete` |
| DELETE /staff/:uuid/rooms/:roomId | `staff:write` + role-based authorization |

**Note**: Room assignment endpoints have additional role-based authorization checks. See [Authorization Rules](#authorization-rules) for details.

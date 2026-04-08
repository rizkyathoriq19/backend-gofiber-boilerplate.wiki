# Message Module

All endpoints in this module require `Authorization: Bearer <Token>`.

## Send Message

- URL

```text
POST: /api/v1/messages
```

- PAYLOAD

```json
{
  "room_id": "550e8400-e29b-41d4-a716-446655440010",
  "patient_id": "550e8400-e29b-41d4-a716-446655440020",
  "receiver_staff_id": "550e8400-e29b-41d4-a716-446655440030",
  "direction": "to_patient",
  "content": "Please press the call button if you need help",
  "is_urgent": true
}
```

- Response

```json
Body:
{
  "code": 201,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440060",
    "room_id": "550e8400-e29b-41d4-a716-446655440010",
    "patient_id": "550e8400-e29b-41d4-a716-446655440020",
    "sender_staff_id": "550e8400-e29b-41d4-a716-446655440030",
    "receiver_staff_id": "550e8400-e29b-41d4-a716-446655440031",
    "direction": "to_patient",
    "content": "Please press the call button if you need help",
    "is_read": false,
    "is_urgent": true,
    "created_at": "string",
    "read_at": null,
    "room_name": "Room A",
    "patient_name": "John Doe",
    "sender_name": "Nurse Alice",
    "receiver_name": "Patient John"
  },
  "message": "Data created successfully",
  "status": true,
  "timestamp": "string"
}
```

## Get Messages

- URL

```text
GET: /api/v1/messages?room_id=550e8400-e29b-41d4-a716-446655440010&page=1&limit=20&direction=to_patient
```

- Authentication

```text
Bearer <Token>
```

- Response

```json
Body:
{
  "code": 200,
  "data": [
    {
      "uuid": "550e8400-e29b-41d4-a716-446655440060",
      "room_id": "550e8400-e29b-41d4-a716-446655440010",
      "patient_id": "550e8400-e29b-41d4-a716-446655440020",
      "sender_staff_id": "550e8400-e29b-41d4-a716-446655440030",
      "receiver_staff_id": "550e8400-e29b-41d4-a716-446655440031",
      "direction": "to_patient",
      "content": "Please press the call button if you need help",
      "is_read": false,
      "is_urgent": true,
      "created_at": "string",
      "read_at": null,
      "room_name": "Room A",
      "patient_name": "John Doe",
      "sender_name": "Nurse Alice",
      "receiver_name": "Patient John"
    }
  ],
  "meta": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_page": 1,
    "is_next": false,
    "is_back": false
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Get Message By ID

- URL

```text
GET: /api/v1/messages/{uuid}
```

- Authentication

```text
Bearer <Token>
```

- Response

```json
Body:
{
  "code": 200,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440060",
    "room_id": "550e8400-e29b-41d4-a716-446655440010",
    "patient_id": "550e8400-e29b-41d4-a716-446655440020",
    "sender_staff_id": "550e8400-e29b-41d4-a716-446655440030",
    "receiver_staff_id": "550e8400-e29b-41d4-a716-446655440031",
    "direction": "to_patient",
    "content": "Please press the call button if you need help",
    "is_read": false,
    "is_urgent": true,
    "created_at": "string",
    "read_at": null,
    "room_name": "Room A",
    "patient_name": "John Doe",
    "sender_name": "Nurse Alice",
    "receiver_name": "Patient John"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Get My Messages

- URL

```text
GET: /api/v1/messages/my?page=1&limit=20&direction=to_patient
```

- Authentication

```text
Bearer <Token>
```

- Response

```json
Body:
{
  "code": 200,
  "data": [
    {
      "uuid": "550e8400-e29b-41d4-a716-446655440060",
      "room_id": "550e8400-e29b-41d4-a716-446655440010",
      "patient_id": "550e8400-e29b-41d4-a716-446655440020",
      "sender_staff_id": "550e8400-e29b-41d4-a716-446655440030",
      "receiver_staff_id": "550e8400-e29b-41d4-a716-446655440031",
      "direction": "to_patient",
      "content": "Please press the call button if you need help",
      "is_read": false,
      "is_urgent": true,
      "created_at": "string",
      "read_at": null,
      "room_name": "Room A",
      "patient_name": "John Doe",
      "sender_name": "Nurse Alice",
      "receiver_name": "Patient John"
    }
  ],
  "meta": {
    "page": 1,
    "page_size": 20,
    "total": 1,
    "total_page": 1,
    "is_next": false,
    "is_back": false
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Get Unread Count

- URL

```text
GET: /api/v1/messages/unread-count
```

- Authentication

```text
Bearer <Token>
```

- Response

```json
Body:
{
  "code": 200,
  "data": {
    "unread_count": 3
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Mark As Read

- URL

```text
PUT: /api/v1/messages/{uuid}/read
```

- Authentication

```text
Bearer <Token>
```

- Response

```json
Body:
{
  "code": 200,
  "data": null,
  "message": "Data updated successfully",
  "status": true,
  "timestamp": "string"
}
```

## Mark All As Read

- URL

```text
PUT: /api/v1/messages/read-all?room_id=550e8400-e29b-41d4-a716-446655440010
```

- Authentication

```text
Bearer <Token>
```

- Response

```json
Body:
{
  "code": 200,
  "data": null,
  "message": "Data updated successfully",
  "status": true,
  "timestamp": "string"
}
```

## Delete Message

- URL

```text
DELETE: /api/v1/messages/{uuid}
```

- Authentication

```text
Bearer <Token>
```

- Response

```json
Body:
{
  "code": 200,
  "data": null,
  "message": "Data deleted successfully",
  "status": true,
  "timestamp": "string"
}
```

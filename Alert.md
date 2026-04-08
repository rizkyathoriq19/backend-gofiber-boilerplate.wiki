# Alert Module

All endpoints in this module require `Authorization: Bearer <Token>`.

## Create Alert

- URL

```text
POST: /api/v1/alerts
```

- PAYLOAD

```json
{
  "room_id": "550e8400-e29b-41d4-a716-446655440010",
  "patient_id": "550e8400-e29b-41d4-a716-446655440020",
  "type": "voice_call",
  "priority": "high",
  "message": "Patient is calling for assistance"
}
```

- Response

```json
Body:
{
  "code": 201,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440030",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
    "patient_uuid": "550e8400-e29b-41d4-a716-446655440020",
    "device_uuid": null,
    "assigned_staff_uuid": null,
    "resolved_by_staff_uuid": null,
    "type": "voice_call",
    "priority": "high",
    "status": "pending",
    "message": "Patient is calling for assistance",
    "detected_keywords": [],
    "escalation_count": 0,
    "escalation_timeout_minutes": 5,
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Get Alerts

- URL

```text
GET: /api/v1/alerts?room_id=&patient_id=&type=&priority=&status=&page=1&limit=10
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
      "uuid": "550e8400-e29b-41d4-a716-446655440030",
      "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
      "patient_uuid": "550e8400-e29b-41d4-a716-446655440020",
      "device_uuid": null,
      "assigned_staff_uuid": null,
      "resolved_by_staff_uuid": null,
      "type": "voice_call",
      "priority": "high",
      "status": "pending",
      "message": "Patient is calling for assistance",
      "detected_keywords": [],
      "escalation_count": 0,
      "escalation_timeout_minutes": 5,
      "created_at": "string",
      "acknowledged_at": null,
      "resolved_at": null,
      "updated_at": "string",
      "room_name": "Room A",
      "patient_name": "John Doe",
      "assigned_staff": ""
    }
  ],
  "meta": {
    "page": 1,
    "page_size": 10,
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

## Get Active Alerts

- URL

```text
GET: /api/v1/alerts/active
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
  "data": [],
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Get Alert By ID

- URL

```text
GET: /api/v1/alerts/{uuid}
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
    "uuid": "550e8400-e29b-41d4-a716-446655440030",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
    "patient_uuid": "550e8400-e29b-41d4-a716-446655440020",
    "device_uuid": null,
    "assigned_staff_uuid": null,
    "resolved_by_staff_uuid": null,
    "type": "voice_call",
    "priority": "high",
    "status": "pending",
    "message": "Patient is calling for assistance",
    "detected_keywords": [],
    "escalation_count": 0,
    "escalation_timeout_minutes": 5,
    "created_at": "string",
    "acknowledged_at": null,
    "resolved_at": null,
    "updated_at": "string"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Acknowledge Alert

- URL

```text
POST: /api/v1/alerts/{uuid}/acknowledge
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
  "message": "Alert acknowledged successfully",
  "status": true,
  "timestamp": "string"
}
```

## Resolve Alert

- URL

```text
POST: /api/v1/alerts/{uuid}/resolve
```

- Authentication

```text
Bearer <Token>
```

- PAYLOAD

```json
{
  "notes": "Patient assisted and alert closed"
}
```

- Response

```json
Body:
{
  "code": 200,
  "data": null,
  "message": "Alert resolved successfully",
  "status": true,
  "timestamp": "string"
}
```

## Get Alert History

- URL

```text
GET: /api/v1/alerts/{uuid}/history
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
      "uuid": "550e8400-e29b-41d4-a716-446655440040",
      "action": "acknowledged",
      "previous_status": "pending",
      "new_status": "acknowledged",
      "notes": "Nurse is on the way",
      "created_at": "string"
    }
  ],
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

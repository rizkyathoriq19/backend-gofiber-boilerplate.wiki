# Device Module

All protected endpoints require `Authorization: Bearer <Token>`. The heartbeat endpoint uses `X-API-Key`.

## Register Device

- URL

```text
POST: /api/v1/devices
```

- PAYLOAD

```json
{
  "room_id": "550e8400-e29b-41d4-a716-446655440010",
  "type": "sensor",
  "serial_number": "DEV-10001",
  "name": "Room Sensor 1",
  "config": {
    "sensitivity": "high"
  }
}
```

- Response

```json
Body:
{
  "code": 201,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440050",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
    "type": "sensor",
    "serial_number": "DEV-10001",
    "name": "Room Sensor 1",
    "status": "offline",
    "config": {
      "sensitivity": "high"
    },
    "last_heartbeat": null,
    "created_at": "string",
    "updated_at": "string",
    "api_key": "dev_api_key_here"
  },
  "message": "Data created successfully",
  "status": true,
  "timestamp": "string"
}
```

## Get Devices

- URL

```text
GET: /api/v1/devices?room_id=&type=&status=&page=1&limit=10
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
      "uuid": "550e8400-e29b-41d4-a716-446655440050",
      "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
      "type": "sensor",
      "serial_number": "DEV-10001",
      "name": "Room Sensor 1",
      "status": "online",
      "config": {
        "sensitivity": "high"
      },
      "last_heartbeat": "string",
      "created_at": "string",
      "updated_at": "string"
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

## Get Device By ID

- URL

```text
GET: /api/v1/devices/{uuid}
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
    "uuid": "550e8400-e29b-41d4-a716-446655440050",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
    "type": "sensor",
    "serial_number": "DEV-10001",
    "name": "Room Sensor 1",
    "status": "online",
    "config": {
      "sensitivity": "high"
    },
    "last_heartbeat": "string",
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Update Device

- URL

```text
PUT: /api/v1/devices/{uuid}
```

- Authentication

```text
Bearer <Token>
```

- PAYLOAD

```json
{
  "room_id": "550e8400-e29b-41d4-a716-446655440011",
  "name": "Room Sensor 1 Updated",
  "config": {
    "sensitivity": "medium"
  }
}
```

- Response

```json
Body:
{
  "code": 200,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440050",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440011",
    "type": "sensor",
    "serial_number": "DEV-10001",
    "name": "Room Sensor 1 Updated",
    "status": "online",
    "config": {
      "sensitivity": "medium"
    },
    "last_heartbeat": "string",
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Data updated successfully",
  "status": true,
  "timestamp": "string"
}
```

## Update Device Status

- URL

```text
PUT: /api/v1/devices/{uuid}/status
```

- Authentication

```text
Bearer <Token>
```

- PAYLOAD

```json
{
  "status": "online"
}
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

## Heartbeat

- URL

```text
POST: /api/v1/devices/heartbeat
```

- Headers

```text
X-API-Key: device_api_key_here
```

- Response

```json
Body:
{
  "code": 200,
  "data": null,
  "message": "Heartbeat successful",
  "status": true,
  "timestamp": "string"
}
```

## Delete Device

- URL

```text
DELETE: /api/v1/devices/{uuid}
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

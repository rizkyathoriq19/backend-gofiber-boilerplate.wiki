# Room Module

All endpoints in this module require `Authorization: Bearer <Token>`.

## Create Room

- URL

```text
POST: /api/v1/rooms
```

- PAYLOAD

```json
{
  "name": "Room A",
  "type": "patient_room",
  "floor": "2",
  "building": "Main Building",
  "capacity": 2
}
```

- Response

```json
Body:
{
  "code": 201,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440080",
    "name": "Room A",
    "type": "patient_room",
    "floor": "2",
    "building": "Main Building",
    "capacity": 2,
    "is_active": true,
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Data created successfully",
  "status": true,
  "timestamp": "string"
}
```

## Get Rooms

- URL

```text
GET: /api/v1/rooms?type=&floor=&building=&is_active=&page=1&limit=10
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
      "uuid": "550e8400-e29b-41d4-a716-446655440080",
      "name": "Room A",
      "type": "patient_room",
      "floor": "2",
      "building": "Main Building",
      "capacity": 2,
      "is_active": true,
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

## Get Room By ID

- URL

```text
GET: /api/v1/rooms/{uuid}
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
    "uuid": "550e8400-e29b-41d4-a716-446655440080",
    "name": "Room A",
    "type": "patient_room",
    "floor": "2",
    "building": "Main Building",
    "capacity": 2,
    "is_active": true,
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Get Room Hierarchy

- URL

```text
GET: /api/v1/rooms/hierarchy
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
    "buildings": [
      {
        "building": "Main Building",
        "floors": [
          {
            "floor": "2",
            "rooms": [
              {
                "uuid": "550e8400-e29b-41d4-a716-446655440080",
                "name": "Room A",
                "type": "patient_room",
                "floor": "2",
                "building": "Main Building",
                "capacity": 2,
                "is_active": true,
                "created_at": "string",
                "updated_at": "string"
              }
            ]
          }
        ]
      }
    ]
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Update Room

- URL

```text
PUT: /api/v1/rooms/{uuid}
```

- Authentication

```text
Bearer <Token>
```

- PAYLOAD

```json
{
  "name": "Room A Updated",
  "type": "patient_room",
  "floor": "3",
  "building": "Main Building",
  "capacity": 3,
  "is_active": true
}
```

- Response

```json
Body:
{
  "code": 200,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440080",
    "name": "Room A Updated",
    "type": "patient_room",
    "floor": "3",
    "building": "Main Building",
    "capacity": 3,
    "is_active": true,
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Data updated successfully",
  "status": true,
  "timestamp": "string"
}
```

## Delete Room

- URL

```text
DELETE: /api/v1/rooms/{uuid}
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

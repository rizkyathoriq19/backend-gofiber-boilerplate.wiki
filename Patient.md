# Patient Module

All endpoints in this module require `Authorization: Bearer <Token>`.

## Admit Patient

- URL

```text
POST: /api/v1/patients
```

- PAYLOAD

```json
{
  "room_id": "550e8400-e29b-41d4-a716-446655440010",
  "medical_record_number": "MRN-0001",
  "name": "John Doe",
  "date_of_birth": "1990-01-01T00:00:00Z",
  "gender": "male",
  "condition_level": "stable",
  "diagnosis": "Observation",
  "notes": "Admitted from ER"
}
```

- Response

```json
Body:
{
  "code": 201,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440070",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
    "medical_record_number": "MRN-0001",
    "name": "John Doe",
    "date_of_birth": "1990-01-01T00:00:00Z",
    "gender": "male",
    "condition_level": "stable",
    "diagnosis": "Observation",
    "notes": "Admitted from ER",
    "admission_date": "string",
    "discharge_date": null,
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Data created successfully",
  "status": true,
  "timestamp": "string"
}
```

## Get Patients

- URL

```text
GET: /api/v1/patients?room_id=&condition_level=&is_admitted=&page=1&limit=10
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
      "uuid": "550e8400-e29b-41d4-a716-446655440070",
      "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
      "medical_record_number": "MRN-0001",
      "name": "John Doe",
      "date_of_birth": "1990-01-01T00:00:00Z",
      "gender": "male",
      "condition_level": "stable",
      "diagnosis": "Observation",
      "notes": "Admitted from ER",
      "admission_date": "string",
      "discharge_date": null,
      "created_at": "string",
      "updated_at": "string",
      "room_name": "Room A",
      "room_type": "patient_room",
      "floor": "2",
      "building": "Main Building"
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

## Get Patient By ID

- URL

```text
GET: /api/v1/patients/{uuid}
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
    "uuid": "550e8400-e29b-41d4-a716-446655440070",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440010",
    "medical_record_number": "MRN-0001",
    "name": "John Doe",
    "date_of_birth": "1990-01-01T00:00:00Z",
    "gender": "male",
    "condition_level": "stable",
    "diagnosis": "Observation",
    "notes": "Admitted from ER",
    "admission_date": "string",
    "discharge_date": null,
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Operation successful",
  "status": true,
  "timestamp": "string"
}
```

## Update Patient

- URL

```text
PUT: /api/v1/patients/{uuid}
```

- Authentication

```text
Bearer <Token>
```

- PAYLOAD

```json
{
  "room_id": "550e8400-e29b-41d4-a716-446655440011",
  "name": "John Doe Updated",
  "condition_level": "moderate",
  "diagnosis": "Observation updated",
  "notes": "Moved to another room"
}
```

- Response

```json
Body:
{
  "code": 200,
  "data": {
    "uuid": "550e8400-e29b-41d4-a716-446655440070",
    "room_uuid": "550e8400-e29b-41d4-a716-446655440011",
    "medical_record_number": "MRN-0001",
    "name": "John Doe Updated",
    "date_of_birth": "1990-01-01T00:00:00Z",
    "gender": "male",
    "condition_level": "moderate",
    "diagnosis": "Observation updated",
    "notes": "Moved to another room",
    "admission_date": "string",
    "discharge_date": null,
    "created_at": "string",
    "updated_at": "string"
  },
  "message": "Data updated successfully",
  "status": true,
  "timestamp": "string"
}
```

## Update Condition

- URL

```text
PUT: /api/v1/patients/{uuid}/condition
```

- Authentication

```text
Bearer <Token>
```

- PAYLOAD

```json
{
  "condition_level": "critical"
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

## Discharge Patient

- URL

```text
POST: /api/v1/patients/{uuid}/discharge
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
  "message": "Patient successfully discharged",
  "status": true,
  "timestamp": "string"
}
```

## Delete Patient

- URL

```text
DELETE: /api/v1/patients/{uuid}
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

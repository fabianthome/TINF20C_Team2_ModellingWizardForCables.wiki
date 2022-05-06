# 1. Scope

The Graphical User Interface (MOD.001) serves as the frontend and the Controller (MOD.002) serves the backend of this web
application. They communicate via a REST API defined here.

# 2. Abbreviations

**API** Application Programming Interface

**REST** Representational State Transfer

# 3. Routes

## 3.1. `GET /api/v2/products`

Get a list of components with minimal information.

### Parameters

None

### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |

### Schema

JSON

```json
[
  "97c27f39-5aac-4d26-b305-6bfc256d05a6",
  "c64d11f4-bb03-4554-948c-38dab940ac97",
  "a40c8efe-9cac-4103-9b96-36cf8fbb73ed"
]
```

## 3.2. `GET /api/v2/product-details/{id}`

Get detailed information about a component with a simplified format to store the properties contained within AML.

### Parameters

| Key | Description                 |
|-----|-----------------------------|
| id  | Id of the desired component |

### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |
| 404  | Not found   |

### Schema

JSON

```json
{
  "id": "a9c79bdb-81d4-4098-9eb8-bebb796d2842",
  "name": "BCC M313-M313-30-300-EX43T2-050",
  "library": "ProductLibrary_BALLUFF",
  "attributes": {
    "manufacturer": "Balluff GmbH",
    "manufacturerUri": "www.balluff.com",
    "deviceClass": "Double-Ended Cordsets",
    "model": "BCC M313-M313-30-300-EX43T2-050",
    "productCode": "BCC051J",
    "ipCode": "IP67",
    "material": "Zinc",
    "length": 224,
    "width": 68,
    "height": 38,
    "weight": 695,
    "temperatureMin": -5,
    "temperatureMax": 70
  },
  "wires": [
    "C1",
    "C2",
    "C3"
  ],
  "connectors": [
    {
      "type": "M12A3PinFemale",
      "path": "ConnectorLib_IEC61076/IEC61076-2/IEC61076-2-104/M8A/M8A3Pin",
      "pins": [
        {
          "type": "PinType",
          "name": "1",
          "connectedWire": "C1"
        },
        {
          "type": "PinType",
          "name": "2",
          "connectedWire": "C2"
        },
        {
          "type": "PinType",
          "name": "3",
          "connectedWire": "C3"
        }
      ]
    },
    {
      "type": "M12A3PinMale",
      "path": "ConnectorLib_IEC61076/IEC61076-2/IEC61076-2-104/M8A/M8A3Pin",
      "pins": [
        {
          "type": "PinType",
          "name": "1",
          "connectedWire": "C1"
        },
        {
          "type": "PinType",
          "name": "2",
          "connectedWire": "C2"
        },
        {
          "type": "PinType",
          "name": "3",
          "connectedWire": "C3"
        }
      ]
    }
  ]
}
```

## 3.3. `POST /api/v2/product-details`

Create or update a specific component.

### Parameters

| Key | Description                  |
|-----|------------------------------|
| id  | Id of the specific component |

### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |
| 400  | Bad request |

### Schema

JSON

See above.

## 3.4. `DELETE /api/v2/product-details`

Delete a specific component.

### Parameters

| Key | Description                  |
|-----|------------------------------|
| id  | Id of the specific component |

### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |
| 404  | Not found   |

### Schema

None

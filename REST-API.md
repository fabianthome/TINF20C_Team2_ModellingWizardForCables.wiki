#### Table of Contents

# 1. Scope

The Graphical User Interace (MOD.001) serves as the frontend and the Controller (MOD.002) serves the backend of this web
application. They communicate via a REST API defined here.

# 2. Abbreviations

**API** Application Programming Interface

**REST** Representational State Transfer

# 3. Routes

## 3.1. `/api/v2/products`

### 3.1.1 `GET /api/v2/products`

Get a list of components with minimal information-

#### Parameters

None

#### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |

#### Schema

JSON

```json
[
  {
    "id": 1,
    "name": "BCC M313-M313-30-300-EX43T2-050",
    "producer": "Balluff"
  }
]
```

## `/api/v2/product-details`

### 3.2.1. `GET /api/v2/product-details`

Get detailed information about a component with a simplified format to store the properties contained within AML.

#### Parameters

| Key | Description                 |
|-----|-----------------------------|
| id  | Id of the desired component |

#### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |
| 404  | Not found   |

#### Schema

JSON

```json
{
  "id": 1,
  "name": "cable-name",
  "producer": "BCC M313-M313-30-300-EX43T2-050",
  "wires": [
    "C1",
    "C2",
    "C3"
  ],
  "connectors": [
    {
      "type": "M12A3PinFemale",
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

### 3.2.2. `POST /api/v2/product-details`

Create or update a specific component.

#### Parameters

| Key | Description                  |
|-----|------------------------------|
| id  | Id of the specific component |

#### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |
| 400  | Bad request |

#### Schema

JSON

See above.

### 3.2.3. `DELETE /api/v2/product-details`

Create or update a specific component.

#### Parameters

| Key | Description                  |
|-----|------------------------------|
| id  | Id of the specific component |

#### Responses

| Code | Description |
|------|-------------|
| 200  | Success     |
| 404  | Not found   |

#### Schema

None

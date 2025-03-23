# Endpoints

| **Implemented** | **Path** | **Method** | **Auth** | **Description** | **Specification** |
| --- | --- | --- | --- | --- | --- |
| ❌ | `/api/v1/procedure/search` | POST | No | Search for procedures | [Link](#apiv1proceduresearch--post) |
| ❌ | `/api/v1/procedure/{procedureId}/by-insurance/{insuranceId}` | GET | No | Get procedure by procedure and insurance ID | [Link](#apiv1procedureprocedureidby-insuranceinsuranceid--get) |

### Notes

**Query builder object**

- Supports the following matchers:
    - `lessThanOrEqual` - integer, decimal
    - `biggerThanOrEqual` - integer, decimal
    - `startsWith` - string
    - `exact` - integer, decimal, string
- Returns error 400 if trying to create invalid matchers, such as: `"startsWith": ["cost", 500.00]`.
- Example usage:

```json
{
  "exact": [
    ["hospital_name", "Mayo Clinic"]
  ],
  "startsWith": [
    ["procedure_name", "Tons"]
  ],
}
```

---

For anything other than status code 200, expect the response body to be:

```json
{
  "message": "..."
}
```

---

If auth is needed, token should be passed in request headers when calling the backend:
`Authorization: Bearer jwttoken`

# Specification

## `/api/v1/procedure/search`- POST

[Back to top](#endpoints)

### Request

```jsx
{
  /*
    Query builder object
    Fields: procedure_name
  */
  "startsWith": [
    ["procedure_name", "Tons"]
  ],
}
```

### Response

```jsx
[
  {
    "procedure_id": 3,
    "procedure_name": "Tonsil Tumor Removal"
  }
]
```

## `/api/v1/procedure/{procedureId}/by-insurance/{insuranceId}`- GET

[Back to top](#endpoints)

### Request

None

### Response

```jsx
{
  "procedure_id": 3,
  "procedure_name": "Tonsil Tumor Removal",
  "insurance_id": 4,
  "insurance_name": "Medicare",
  "hospitals": [
    {
      "hospital_id": 66,
      "price": 55.00,
      "hospital_info": { 
        "latitude": 40.30294700983545,
        "longitude": -111.70807616049915,
        "website": "https://web-ih-sc-prd-hdl-wus2.azurewebsites.net/locations/orem-community-hospital"
      }
    }
  ],
  /* Statistics returned only when querying by id */
  "statistics": {
    "avg_cost": 500000.00
  }
}
```

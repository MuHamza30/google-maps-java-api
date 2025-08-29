
# Geocoding Results

## Structure

`GeocodingResults`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Origin` | [`Origin1`](../../doc/models/origin-1.md) | Required | - | Origin1 getOrigin() | setOrigin(Origin1 origin) |
| `Destination` | [`Destination1`](../../doc/models/destination-1.md) | Required | - | Destination1 getDestination() | setDestination(Destination1 destination) |

## Example (as JSON)

```json
{
  "origin": {
    "geocoderStatus": {},
    "type": [
      "locality",
      "political"
    ],
    "placeId": "ChIJW-T2Wt7Gt4kRKl2I1CJFUsI"
  },
  "destination": {
    "geocoderStatus": {},
    "type": [
      "locality",
      "political"
    ],
    "placeId": "ChIJOwg_06VPwokRYv534QaPC8g"
  }
}
```


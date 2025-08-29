
# Get a Route Request

## Structure

`GetARouteRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Origin` | [`Origin`](../../doc/models/origin.md) | Required | - | Origin getOrigin() | setOrigin(Origin origin) |
| `Destination` | [`Destination`](../../doc/models/destination.md) | Required | - | Destination getDestination() | setDestination(Destination destination) |

## Example (as JSON)

```json
{
  "origin": {
    "address": "address 1"
  },
  "destination": {
    "address": "address 2"
  }
}
```



# Element

## Structure

`Element`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Distance` | [`Distance`](../../doc/models/distance.md) | Required | - | Distance getDistance() | setDistance(Distance distance) |
| `Duration` | [`Duration`](../../doc/models/duration.md) | Required | - | Duration getDuration() | setDuration(Duration duration) |
| `Status` | `String` | Required | - | String getStatus() | setStatus(String status) |

## Example (as JSON)

```json
{
  "distance": {
    "text": "341 km",
    "value": 341123
  },
  "duration": {
    "text": "5 hours 36 mins",
    "value": 20168
  },
  "status": "OK"
}
```


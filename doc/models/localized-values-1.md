
# Localized Values 1

## Structure

`LocalizedValues1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Distance` | [`Distance6`](../../doc/models/distance-6.md) | Required | - | Distance6 getDistance() | setDistance(Distance6 distance) |
| `Duration` | [`Duration6`](../../doc/models/duration-6.md) | Required | - | Duration6 getDuration() | setDuration(Duration6 duration) |
| `StaticDuration` | [`StaticDuration`](../../doc/models/static-duration.md) | Required | - | StaticDuration getStaticDuration() | setStaticDuration(StaticDuration staticDuration) |

## Example (as JSON)

```json
{
  "distance": {
    "text": "225 mi"
  },
  "duration": {
    "text": "3 hours 54 mins"
  },
  "staticDuration": {
    "text": "3 hours 54 mins"
  }
}
```


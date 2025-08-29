
# Roof Segment Stat

## Structure

`RoofSegmentStat`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PitchDegrees` | `double` | Required | - | double getPitchDegrees() | setPitchDegrees(double pitchDegrees) |
| `AzimuthDegrees` | [`RoofSegmentStatAzimuthDegrees`](../../doc/models/containers/roof-segment-stat-azimuth-degrees.md) | Required | This is a container for one-of cases. | RoofSegmentStatAzimuthDegrees getAzimuthDegrees() | setAzimuthDegrees(RoofSegmentStatAzimuthDegrees azimuthDegrees) |
| `Stats` | [`Stats`](../../doc/models/stats.md) | Required | - | Stats getStats() | setStats(Stats stats) |
| `Center` | [`Center`](../../doc/models/center.md) | Required | - | Center getCenter() | setCenter(Center center) |
| `BoundingBox` | [`BoundingBox`](../../doc/models/bounding-box.md) | Required | - | BoundingBox getBoundingBox() | setBoundingBox(BoundingBox boundingBox) |
| `PlaneHeightAtCenterMeters` | `double` | Required | - | double getPlaneHeightAtCenterMeters() | setPlaneHeightAtCenterMeters(double planeHeightAtCenterMeters) |

## Example (as JSON)

```json
{
  "pitchDegrees": 113.04,
  "azimuthDegrees": 26,
  "stats": {
    "areaMeters2": 406.101,
    "sunshineQuantiles": [
      331.0002,
      922.07104,
      1125.0071,
      1144.3197,
      1156.3679,
      1170.8007,
      1186.2493,
      1197.3727,
      1209.4093,
      1228.6555,
      1311.0188
    ],
    "groundAreaMeters2": 406.1
  },
  "center": {
    "latitude": 40.748442,
    "longitude": -73.985661
  },
  "boundingBox": {
    "sw": {
      "latitude": 40.7480842,
      "longitude": -73.9854016
    },
    "ne": {
      "latitude": 40.7484383,
      "longitude": -73.985073
    }
  },
  "planeHeightAtCenterMeters": 211.08
}
```


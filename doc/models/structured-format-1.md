
# Structured Format 1

## Structure

`StructuredFormat1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MainText` | [`MainText`](../../doc/models/main-text.md) | Required | - | MainText getMainText() | setMainText(MainText mainText) |
| `SecondaryText` | [`SecondaryText`](../../doc/models/secondary-text.md) | Required | - | SecondaryText getSecondaryText() | setSecondaryText(SecondaryText secondaryText) |

## Example (as JSON)

```json
{
  "mainText": {
    "text": "PizzArte",
    "matches": [
      {
        "endOffset": 5
      }
    ]
  },
  "secondaryText": {
    "text": "West 55th Street, New York, NY, USA"
  }
}
```


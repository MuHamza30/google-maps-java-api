
# Savings

## Structure

`Savings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SavingsYear1` | [`SavingsYear1`](../../doc/models/savings-year-1.md) | Required | - | SavingsYear1 getSavingsYear1() | setSavingsYear1(SavingsYear1 savingsYear1) |
| `SavingsYear20` | [`SavingsYear1`](../../doc/models/savings-year-1.md) | Required | - | SavingsYear1 getSavingsYear20() | setSavingsYear20(SavingsYear1 savingsYear20) |
| `PresentValueOfSavingsYear20` | [`PresentValueOfSavingsYear20`](../../doc/models/present-value-of-savings-year-20.md) | Required | - | PresentValueOfSavingsYear20 getPresentValueOfSavingsYear20() | setPresentValueOfSavingsYear20(PresentValueOfSavingsYear20 presentValueOfSavingsYear20) |
| `FinanciallyViable` | `boolean` | Required | - | boolean getFinanciallyViable() | setFinanciallyViable(boolean financiallyViable) |
| `SavingsLifetime` | [`SavingsLifetime`](../../doc/models/savings-lifetime.md) | Required | - | SavingsLifetime getSavingsLifetime() | setSavingsLifetime(SavingsLifetime savingsLifetime) |
| `PresentValueOfSavingsLifetime` | [`PresentValueOfSavingsLifetime`](../../doc/models/present-value-of-savings-lifetime.md) | Required | - | PresentValueOfSavingsLifetime getPresentValueOfSavingsLifetime() | setPresentValueOfSavingsLifetime(PresentValueOfSavingsLifetime presentValueOfSavingsLifetime) |

## Example (as JSON)

```json
{
  "savingsYear1": {
    "currencyCode": "USD",
    "units": "310"
  },
  "savingsYear20": {
    "currencyCode": "USD",
    "units": "8394"
  },
  "presentValueOfSavingsYear20": {
    "currencyCode": "USD",
    "units": "5569",
    "nanos": 946289063
  },
  "financiallyViable": true,
  "savingsLifetime": {
    "currencyCode": "USD",
    "units": "8394"
  },
  "presentValueOfSavingsLifetime": {
    "currencyCode": "USD",
    "units": "5569",
    "nanos": 946289063
  }
}
```


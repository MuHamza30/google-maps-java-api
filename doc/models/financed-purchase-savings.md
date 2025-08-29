
# Financed Purchase Savings

## Structure

`FinancedPurchaseSavings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AnnualLoanPayment` | [`AnnualLoanPayment`](../../doc/models/annual-loan-payment.md) | Required | - | AnnualLoanPayment getAnnualLoanPayment() | setAnnualLoanPayment(AnnualLoanPayment annualLoanPayment) |
| `RebateValue` | [`RebateValue1`](../../doc/models/rebate-value-1.md) | Required | - | RebateValue1 getRebateValue() | setRebateValue(RebateValue1 rebateValue) |
| `LoanInterestRate` | `double` | Required | - | double getLoanInterestRate() | setLoanInterestRate(double loanInterestRate) |
| `Savings` | [`Savings`](../../doc/models/savings.md) | Required | - | Savings getSavings() | setSavings(Savings savings) |

## Example (as JSON)

```json
{
  "annualLoanPayment": {
    "currencyCode": "USD",
    "units": "257",
    "nanos": 73425293
  },
  "rebateValue": {
    "currencyCode": "USD"
  },
  "loanInterestRate": 0.0349,
  "savings": {
    "savingsYear1": {
      "currencyCode": "USD",
      "units": "346"
    },
    "savingsYear20": {
      "currencyCode": "USD",
      "units": "9107"
    },
    "presentValueOfSavingsYear20": {
      "currencyCode": "USD",
      "units": "6073",
      "nanos": 933593750
    },
    "financiallyViable": true,
    "savingsLifetime": {
      "currencyCode": "USD",
      "units": "9107"
    },
    "presentValueOfSavingsLifetime": {
      "currencyCode": "USD",
      "units": "6073",
      "nanos": 933593750
    }
  }
}
```


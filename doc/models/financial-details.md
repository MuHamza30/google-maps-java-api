
# Financial Details

## Structure

`FinancialDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InitialAcKwhPerYear` | `double` | Required | - | double getInitialAcKwhPerYear() | setInitialAcKwhPerYear(double initialAcKwhPerYear) |
| `RemainingLifetimeUtilityBill` | [`RemainingLifetimeUtilityBill`](../../doc/models/remaining-lifetime-utility-bill.md) | Required | - | RemainingLifetimeUtilityBill getRemainingLifetimeUtilityBill() | setRemainingLifetimeUtilityBill(RemainingLifetimeUtilityBill remainingLifetimeUtilityBill) |
| `FederalIncentive` | [`FederalIncentive`](../../doc/models/federal-incentive.md) | Required | - | FederalIncentive getFederalIncentive() | setFederalIncentive(FederalIncentive federalIncentive) |
| `StateIncentive` | [`StateIncentive`](../../doc/models/state-incentive.md) | Required | - | StateIncentive getStateIncentive() | setStateIncentive(StateIncentive stateIncentive) |
| `UtilityIncentive` | [`UtilityIncentive`](../../doc/models/utility-incentive.md) | Required | - | UtilityIncentive getUtilityIncentive() | setUtilityIncentive(UtilityIncentive utilityIncentive) |
| `LifetimeSrecTotal` | [`LifetimeSrecTotal`](../../doc/models/lifetime-srec-total.md) | Required | - | LifetimeSrecTotal getLifetimeSrecTotal() | setLifetimeSrecTotal(LifetimeSrecTotal lifetimeSrecTotal) |
| `CostOfElectricityWithoutSolar` | [`CostOfElectricityWithoutSolar`](../../doc/models/cost-of-electricity-without-solar.md) | Required | - | CostOfElectricityWithoutSolar getCostOfElectricityWithoutSolar() | setCostOfElectricityWithoutSolar(CostOfElectricityWithoutSolar costOfElectricityWithoutSolar) |
| `NetMeteringAllowed` | `boolean` | Required | - | boolean getNetMeteringAllowed() | setNetMeteringAllowed(boolean netMeteringAllowed) |
| `SolarPercentage` | `double` | Required | - | double getSolarPercentage() | setSolarPercentage(double solarPercentage) |
| `PercentageExportedToGrid` | `int` | Required | - | int getPercentageExportedToGrid() | setPercentageExportedToGrid(int percentageExportedToGrid) |

## Example (as JSON)

```json
{
  "initialAcKwhPerYear": 1959.802,
  "remainingLifetimeUtilityBill": {
    "currencyCode": "USD",
    "units": "5578"
  },
  "federalIncentive": {
    "currencyCode": "USD",
    "units": "2114"
  },
  "stateIncentive": {
    "currencyCode": "USD",
    "units": "1233"
  },
  "utilityIncentive": {
    "currencyCode": "USD",
    "units": "320"
  },
  "lifetimeSrecTotal": {
    "currencyCode": "USD"
  },
  "costOfElectricityWithoutSolar": {
    "currencyCode": "USD",
    "units": "19826"
  },
  "netMeteringAllowed": true,
  "solarPercentage": 99.8461,
  "percentageExportedToGrid": 0
}
```


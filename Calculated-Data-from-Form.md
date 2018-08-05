The core function `calculate_costs` in the file `coreFunctions.js` gets as input the several fields from the form, and returns an object with the calculated data.

The returned calculated data object has the following structure (the values are just a simple example):

```
calculatedData: {
  "monthly_costs": {
    "depreciation": 0,
    "insurance": 1.8333333333333333,
    "credit": 0,
    "inspection": 0.004464285714285714,
    "car_tax": 0.08333333333333333,
    "fuel": 1,
    "maintenance": 0.08333333333333333,
    "repairs_improv": 0.08333333333333333,
    "parking": 1,
    "tolls": 1,
    "fines": 0.08333333333333333,
    "washing": 0.3333333333333333
  },
  "alternative_to_car_costs_calculated": false,
  "fin_effort_calculated": false,
  "driving_distance_calculated": false,
  "time_spent_driving_calculated": false,
  "external_costs": {
    "handbook_extern_URL": "http://ec.europa.eu/transport/themes/sustainable/doc/2008_costs_handbook.pdf",
    "polution": 0.005,
    "ghg": 0.007,
    "noise": 0.004,
    "fatalities": 0.03,
    "congestion": 0.1,
    "infrastr": 0.001
  },
  "age_months": 224,
  "month_cred": 0,
  "total_interests": 0,
  "fuel_period_km": "1",
  "fuel_cost_period": "1",
  "tolls_period": "1",
  "fines_period": "5",
  "washing_period": "3",
  "total_standing_costs_month": 1.962797619047619,
  "total_running_costs_month": 3.541666666666667,
  "total_costs_month": 5.504464285714285,
  "total_costs_year": 66.05357142857142
}
```
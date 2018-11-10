The core function `calculateCosts` in the file `coreFunctions.js` gets as input the several fields from the form, and returns an object with the calculated data.

The returned calculated data object has the following structure (the values are just a simple example):

```
{
    monthlyCosts: {
        depreciation,
        insurance,
        credit,
        inspection,
        car_tax,
        fuel,
        maintenance,
        repairs_improv,
        parking,
        tolls,
        fines,
        washing
    },
    "publicTransports": {
        calculated, //boolean
        ratioThreshold,
        ratioThreshold2,
        taxiPricePerKm,
        totalCostsPt,
        totalAltern,
        pt_carcost_ratio,
        taxiCost,
        distanceByTaxi,
        displayOtherPt,
        other_pt
    },
    "drivingDistance": {
        "perYear": ,
        "drive_to_work_days_per_week": 0,
        "dist_home_job": 0,
        "journey_weekend": 0,
        "aver_drive_per_week": 0,
        "fuel_period_km": "1"
    },
    "driving_distance_calculated": true,
    "time_spent_driving": {
        "time_home_job": 0,
        "time_weekend": 0,
        "min_drive_per_week": 0,
        "min_drive_per_day": 60,
        "days_drive_per_month": 22,
        "hours_drive_per_month": 22,
        "hours_drive_per_year": 264
    },
    "time_spent_driving_calculated": true,
    "external_costs": {
        "handbook_extern_URL": "http://ec.europa.eu/transport/themes/sustainable/doc/2008_costs_handbook.pdf",
        "polution": 0.005,
        "ghg": 0.007,
        "noise": 0.004,
        "fatalities": 0.03,
        "congestion": 0.1,
        "infrastr": 0.001
    },
    "distance_per_month": 140,
    "age_months": 212,
    "month_cred": 0,
    "total_interests": 0,
    "fuel_period_km": "1",
    "fuel_cost_period": "1",
    "tolls_period": "1",
    "fines_period": "5",
    "washing_period": "3",
    "total_standing_costs_month": 97.67924528301889,
    "total_running_costs_month": 239.16666666666669,
    "total_costs_month": 336.84591194968556,
    "total_costs_year": 4042.1509433962265,
    "running_costs_p_unit_distance": 1.7083333333333335,
    "total_costs_p_unit_distance": 2.4060422282120397,
    "kinetic_speed": 6.363636363636363
}
```
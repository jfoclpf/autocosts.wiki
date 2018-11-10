The core function `calculateCosts` in the file `coreFunctions.js` gets as input the several fields from the form, and returns an object with the calculated data.

The returned calculated data object has the following structure (the values are just a simple example):

```
{
    monthlyCosts: {
        depreciation,
        insurance,
        credit,
        inspection,
        roadTaxes,
        fuel,
        maintenance,
        repairsImprovements,
        parking,
        tolls,
        fines,
        washing
    },

    publicTransports: { 
        calculated,                              //boolean whether the public transports info was calculated
        totalCostsOfPublicTransports,            //total costs of public transports for whole family              
        totalAlternativeCostsWhenUserHasNoCar,   //total alternative costs by not having a car
        furtherPublicTransports:{                //further alternative public transports (train, outside residence city, etc.),
            display,                             //boolean for further alternative public transports
            costs,                               //costs set to these further public transports
        },
        taxi: {
            totalCosts,                          //usage of taxi as an alternative to car
            costPerUnitDistance,                 //average price of taxi per unit distance            
            possibleKmDoneByTaxi,                //km that could be done by taxi with amount of this.taxiCosts
        },
        ratios: {
            ptCostsOverCarCosts,                 //public transports over car costs ratio
            ptCostsOverCarCostsThreshold,        //ratio (total price of public transports)/(total price of car), under which it shows the alternatives of public transports
            furtherPtCostsOverCarCostsThreshold, //ratio of (costs of Public Transports)/(car costs) under which shows other alternatives, with further public transports (intercity trains for example)
        }
    },

    "drivingDistance": {
        calculated,                             //boolean
        perMonth,                               //total distance driven per month
        perYear,                                //total distance driven per year
        numberOfDaysPerWeekUserDrivesToJob,     //number of days per week, the user drives to job
        distanceBetweenHomeAndJob,              //distance between home and job (one-way)
        distanceDrivenDuringWeekend,            //distance the user drives during weekend
        averageDistanceDrivenPerWeek            //average distance driven per week
    },

    timeSpentInDriving: {
        calculated,                //boolean
        minutesBetweenHomeAndJob,  //time (in minutes) driven between home and job
        minutesInEachWeekend,      //time (in minutes) driven during weekends
        minutesPerWeek,            //time (in minutes) driven per week
        minutesPerDay,             //time (in minutes) driven per day
        daysPerMonth,              //number of days driven per month
        hoursPerMonth,             //number of hours driven per month
        hoursPerYear               //number of hours driven per year
    },

    "externalCosts": {
        handbookOfeExternalCostsURL,
        pollution,
        greenHouseGases,
        noise,
        fatalities,
        congestion,
        infrastructure
    },

    ageOfCarInMonths,
    "month_cred": 0,
    "total_interests": 0,

    "total_standing_costs_month": 97.67924528301889,
    "total_running_costs_month": 239.16666666666669,
    "total_costs_month": 336.84591194968556,
    "total_costs_year": 4042.1509433962265,
    "running_costs_p_unit_distance": 1.7083333333333335,
    "total_costs_p_unit_distance": 2.4060422282120397,
    "kinetic_speed": 6.363636363636363
}
```
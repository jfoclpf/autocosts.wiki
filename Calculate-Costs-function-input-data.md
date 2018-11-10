The core function `calculateCosts` which receives the core data, for example from the user input form, and calculates and outputs the car costs object, has as input, an object with the following structure:

```
{
    depreciation: {
        acquisitionMonth,  
        acquisitionYear,   
        acquisitionCost,   
        presentValue   
    },

    insurance: {
        amountPerPeriod, 
        period 
    },

    credit: {
        creditBool, //binary variable: "true" or "false"
        yesCredit: {
            borrowedAmount,
            numberInstallments,
            amountInstallment,
            residualValue
        }
    },

    inspection: {
        averageInspectionCost,
        numberOfInspections
    },

    car_tax: {
        amountPerYear
    },

    //Form Part 2
    fuel: {
        typeOfCalculation, //binary variable: "currency" or "distance"
        currencyBased: {
            amountPerPeriod,
            period         //month, two months,  trimester, semester, year
        },
        distanceBased: {
            considerCarToJob,  //binary variable: true or false
            carToJob: {
                daysPerWeek,
                distanceBetweenHomeAndJob,
                distanceDuringWeekends
            },
            noCarToJob : {
                distancePerPeriod,
                period             //month, two months,  trimester, semester, year
            },
            fuelEfficiency, //fuel efficiency of the vehicle
            fuelPrice       //fuel price per unit volume
        }
    },

    maintenance:  {
        amountPerYear
    },

    repairs_improv:  {
        amountPerYear
    },

    parking: {
        amountPerMonth
    },

    tolls: {
        calculationBasedOnDay, //binary variable: "true" or "false"
        yesBasedOnDay: {
            amountPerDay,
            daysPerMonth
        },
        noBasedOnDay: {
            amountPerPeriod,
            period          //month, two months,  trimester, semester, year
        }
    },

    fines: {
        amountPerPeriod,
        period           //month, two months,  trimester, semester, year
    },

    washing: {
        amountPerPeriod,
        period           //month, two months,  trimester, semester, year
    },

    //Form Part 3
    publicTransports: {
        isOk,                   //boolean whether this section was correctly filled in
        numberOfPeopleInFamily,
        monthlyPassCost
    },

    income: {
        isOk,         //boolean whether this section was correctly filled in
        incomePeriod, //"year", "month", "week" or "hour"
        year: {
            amount
        },
        month: {
            amountPerMonth,
            monthsPerYear
        },
        week: {
            amountPerWeek,
            weeksPerYear
        },
        hour: {
            amountPerHour,
            hoursPerWeek,
            weeksPerYear
        }
    },

    workingTime: {
        isActivated,
        monthsPerYear,
        hoursPerWeek
    },

    distance: {
        considerCarToJob, //binary variable: "true" or "false"
        carToJob: {
            daysPerWeek,
            distanceBetweenHomeAndJob,
            distanceDuringWeekends,
        },
        noCarToJob: {
            distancePerPeriod,
            period
        }
    },

    timeSpentInDriving: {
        option1: {
            minutesBetweenHomeAndJob,
            minutesDuringWeekend
        },
        option2: {
            minutesPerDay,
            daysPerMonth
        }
    }
}
```  
## Input

The core function `calculateCosts` which receives the core data, for example from the user input form, and calculates and outputs the car costs object, has as input, an object with the following structure:

```javascript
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

    roadTaxes: {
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
                period              //month, two months,  trimester, semester, year
            },
            fuelEfficiency,         //fuel efficiency of the vehicle
            fuelPrice               //fuel price per unit volume
        }
    },

    maintenance:  {
        amountPerYear
    },

    repairsImprovements:  {
        amountPerYear
    },

    parking: {
        amountPerMonth
    },

    tolls: {
        calculationBasedOnDay,   //binary variable: "true" or "false"
        yesBasedOnDay: {
            amountPerDay,
            daysPerMonth
        },
        noBasedOnDay: {
            amountPerPeriod,
            period               //month, two months,  trimester, semester, year
        }
    },

    fines: {
        amountPerPeriod,
        period                   //month, two months,  trimester, semester, year
    },

    washing: {
        amountPerPeriod,
        period                   //month, two months,  trimester, semester, year
    },

    //Form Part 3
    publicTransports: {
        isOk,                    //boolean whether this section was correctly filled in
        numberOfPeopleInFamily,
        monthlyPassCost
    },

    income: {
        isOk,           //boolean whether this section was correctly filled in
        incomePeriod,   //"year", "month", "week" or "hour"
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
        considerCarToJob,    //binary variable: "true" or "false"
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

## Output

The core function `calculateCosts` in the file `coreFunctions.js` gets as input the several fields from the form, and returns an object with the calculated data.

The returned calculated data object has the following structure:

```javascript
{
    costs: {
        totalPerYear,
        totalEver,

        perMonth: {
            items: {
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
            standingCosts,
            runningCosts,
            total
        },
        
        perUnitDistance: { //"km", "mile", etc.
            runningCosts,
            totalCosts
        },
    },

    speeds: {
        averageKineticSpeed,
        averageConsumerSpeed       //see for more details https://en.wikipedia.org/wiki/Effects_of_the_car_on_societies#Private_or_internal_costs
    },

    publicTransports: { 
        calculated,                              //boolean whether the public transports info was calculated
        toBeDisplayed:                           //boolean whether makes sense to display public transports
        totalCostsOfStandardPublicTransports,    //total costs of public transports in the city with monthly pass              
        furtherPublicTransports: {               //further alternative public transports (train, outside residence city, etc.),
            display,                             //boolean for further alternative public transports
            totalCosts,                          //costs set to these further public transports
        },
        taxi: {
            totalCosts,                          //usage of taxi as an alternative to car
            costPerUnitDistance,                 //average price of taxi per unit distance            
            possibleDistanceDoneByTaxi,          //km/miles/etc. that could be done by taxi with amount of this.taxiCosts
        },
        totalAlternativeCostsWhenUserHasNoCar,   //total alternative costs by not having a car       
        ratios: {
            ptCostsOverCarCosts,                   //public transports over car costs ratio

            //ratio (costs of public transports)/(car costs) under which it shows public transports as alternative         
            ptCostsOverCarCostsThresholdForShowPt, 

            //ratio (costs of public transports)/(car costs) under which shows other alternatives, with further public transports (intercity trains for example)                                                   
            ptCostsOverCarCostsThresholdForShowFurtherPt, 
        }
    },

    financialEffort: {
        calculated,            //boolean whether the public transports info was calculated
        income: {
            averagePerHour,
            averagePerWeek,
            averagePerMonth,
            perYear, 
        },
        workingTime: {
            hoursPerWeek,      //hours of work per week
            weeksPerYear,      //weeks of work per year
            monthsPerYear,     //months of work per year
            hoursPerMonth,     //average total working hours per month
            hoursPerYear,      //average total working hours per year
        },        
        totalCarCostsPerYear,               //total costs per year
        workingHoursPerYearToAffordCar,     //hours per year to afford the car
        workingMonthsPerYearToAffordCar,    //months per year to afford the car
        daysForCarToBePaid,                 //number of days till the car is paid
        financialEffortPercentage           //percentage of income that car costs represent
    },

    drivingDistance: {
        calculated,                //boolean
        perWeek,                   //average distance driven per month
        perMonth,                  //total distance driven per month
        perYear,                   //total distance driven per year
        betweenHomeAndJob,         //distance between home and job (one-way)
        duringEachWeekend,         //distance the user drives during weekend
        details: {
            daysPerWeekUserDrivesToJob,
        }    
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

    externalCosts: {
        calculated,                //boolean
        handbookOfeExternalCostsURL,
        pollution,
        greenhouseGases,
        noise,
        fatalities,
        congestion,
        infrastructure,
        total
    },

    details: {
        numberOfDaysPerWeekUserDrivesToJob, //number of days per week, the user drives to job
        ageOfCarInMonths,
        credit:{
            numberOfMonthlyInstalments,
            totalPaidInInterests
        }
    },

    unitsOfMeasurement: {
        speed,              //km/h, mi/h
        distance,           //km, mi, etc.
        currency
    },

    countryCode
}
```
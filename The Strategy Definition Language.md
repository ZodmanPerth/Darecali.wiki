# The Strategy Definition Language

The Strategy Definition Language is the mechanism for defining date recurrence patterns.  

A strategy definition is a simple formatted string containing everything needed to define the way dates recur.
Care has been taken to ensure default values minimise the amount of specification required, balanced with human readibility.
This results in the additional benefits of simplifying persistence of the recurrence strategy (when required), and simplifying the creation of date streams.

The format of the Strategy Definition Language is made available in two ways:

* Calling `Factory.GetStrategyDefinitionUsage()`, where the syntax is given in the return value,
* When an invalid definition is provided to a `Factory` creation method, where the syntax is provided as part of an exception.

## Recurrence strategies

The following recurrence patterns can be specified with the Strategy Definition Language:

* Daily
 * Every _{n}_ day(s)
 * Every weekday
 * Every weekend day
* Weekly
 * Every day, every _{n}_ week(s)
 * Every _{n}_ week(s) on specified day(s)
* Monthly
 * Every _{n}_ month(s) on specified day(s)
 * Every _{frequency}_ _{day}_ of every _{n}_ month(s)
* Yearly
 * Every _{n}_ year(s) on the specified day and month
 * Every _{frequency}_ _{day}_ of every specified month, every _{n}_ years
 
## Syntax

The syntax of the language is shown below.

```
Usage:
D[n]                     - Daily  : every n day(s)
                                    where n is an integer (default is 1)
Dwd                      - Daily  : every weekday
Dwe                      - Daily  : every weekend day
W[n]                     - Weekly : every day, every n week(s)
                                    where n is an integer (default is 1)
Wdays,n                  - Weekly : every n week(s) on specified day(s)
                                    where days are bitwise flags 1-127 (Sunday = 1)
                                          n is an integer
M[day[,n]]               - Monthly: every n month(s) on specified day
                                    where day is an integer 1-31 (default is 1)
                                          n is a positive integer (default is 1)
Mfrequency,day,n         - Monthly: every frequency day of every n month(s)
                                    where frequency is 1-4 for First-Fourth
                                                    or 'L' for Last
                                          day is 1-7 for Sunday-Saturday
                                              or 'd' for day
                                              or 'wd' for weekday
                                              or 'we' for weekend day
                                          n is a positive integer
Y[month[,day[,n]]]       - Yearly : every n year(s) on the specified day and month
                                    where month is 1-12 (default is 1)
                                          day is 1-31 (default is 1)
                                          n is a positive integer (default is 1)
Yfrequency,day,month,n   - Yearly : the frequency day of specified month, every n year(s)
                                    where frequency is 1-4 for First-Fourth
                                                    or 'L' for Last
                                          day is 1-7 for Sunday-Saturday
                                              or 'd' for day
                                              or 'wd' for weekday
                                              or 'we' for weekend day
                                          month is 1-12 for January-December
                                          n is a positive integer
```

## Where to use the language

1. When calling the `Factory.CreateController()` method.  
This method contains an overload where the definition may be provided directly.

2. This method creates a concrete instance of `IRecurrenceStrategy` with the provided recurrence pattern.  
This instance can be passed into an overload of `Factory.CreateController()` method.

[Back to home](https://github.com/ZodmanPerth/Darecali/wiki)
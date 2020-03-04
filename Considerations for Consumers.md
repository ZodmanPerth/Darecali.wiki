# Considerations for consumers

There are a few things to be aware of when using Darecali.

## Start date influences first match
For the first date recurrence only, the start date specified can affect the resulting date sequence in a way that might not seem intuitive.  Darecali takes the approach of breaking dates down into periods in which matches occur, based on the recurrence strategy provided.

For example, the pattern "Recur the 1st day of every month" (strategy definition "M1") may seem obvious; if we start at January 1, 2016 we expect dates of:

>January 1, 2016  
>February 1, 2016  
>March 1, 2016  
>...  

However say we choose a start date of January 20, 2016. We receive the following dates for the same strategy definition: 

>January 20, 2016  
>February 1, 2016  
>March 1, 2016  
>...  

Notice the first date has been affected.  This is because:

* we have a monthly pattern ("M"), so available periods for matching are the course of calendar months
* we have specifed a start date part way through a month, thereby restricting the first period to dates between January 20 and 31 inclusive.

As a result, Darecali matches the first day of the specified period to be January 20, 2016.

We call this behaviour **Start date influences first match**.





## Strategies employ slippage

Unlike some date recurrence generators, there is no guarantee that there will be a match in a particular period.

For example, the pattern "Recur the 31st day of the month" (strategy definition "M31") will never return matches in months that contain less than 31 days.
If we start at January 1, 2016 we expect dates of:

>January 31, 2016  
>March 31, 2016  
>May 31, 2016  
>July 31, 2016  
>August 31, 2016  
>October 31, 2016  
>December 31, 2016  
>January 31, 2017  
>...  

Notice that the months of February, April, June, September, and November are absent.  For these monthly periods, we say the date recurrence matcher "slips" past the period.

We call this behaviour **slippage**.

[Back to home](https://github.com/ZodmanPerth/Darecali/wiki)
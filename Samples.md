# Samples

This section contains code samples to show how to use Darecali and get you started.
It is organised by recurrence type

## Recurrence Types
Daily Types  
[Every _{n}_ day(s)](#everyndays)  
[Every weekday](#everyweekday)  
[Every weekend day](#everyweekendday)  
Weekly Types  
[Every day, every _{n}_ week(s)](#everydayeverynweeks)  
[Every _{n}_ week(s) on specified day(s)](#everynweeksonspecifieddays)  
Monthly Types  
[Every _{n}_ month(s) on specified day(s)](#everynmonthsonspecifieddays)  
[Every _{frequency}_ _{day}_ of every _{n}_ month(s)](#everyfrequencydayofeverynmonths)  
Yearly Types  
[Every _{n}_ year(s) on the specified day and month](#everynyearsonthespecifieddayandmonth)  
[Every _{frequency}_ _{day}_ of every specified month, every _{n}_ years](#everyfrequencedayofeveryspecifiedmontheverynyears)  

### Terminating a sequence

todo

<a name="everyndays"/>
## Recur every _{n}_ days

This example shows a sequence that recurs every 3 days.

```
public static void RecurEvery3DaysSample()
{
    var startDate = new DateTime(2016, 06, 04);
    var controller = Factory.CreateController(startDate, "D3");
    foreach (var date in controller.Take(4))
        Console.WriteLine(date.ToShortDateString());
}
```

This yields the following results:

>4/06/2016  
>7/06/2016  
>10/06/2016    
>13/06/2016  

<a name="everyweekday"/>
## Recur every weekday

This example shows a sequence that recurs every weekday.

```
public static void RecurEveryWeekdaySample()
{
    var startDate = new DateTime(2016, 06, 08);
    var controller = Factory.CreateController(startDate, "Dwd");
    foreach (var date in controller.Take(4))
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Wednesday, 8 June 2016  
>Thursday, 9 June 2016  
>Friday, 10 June 2016  
>Monday, 13 June 2016  

<a name="everyweekendday"/>
## Recur every weekend day

This example shows a sequence that recurs every day of every weekend.

```
public static void RecurEveryWeekendDaySample()
{
    var startDate = new DateTime(2016, 06, 08);
    var controller = Factory.CreateController(startDate, "Dwe");
    foreach (var date in controller.Take(4))
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Saturday, 11 June 2016  
>Sunday, 12 June 2016  
>Saturday, 18 June 2016  
>Sunday, 19 June 2016

<a name="everydayeverynweeks"/>
## Recur every day, every _{n}_ week(s)

This example shows a sequence that recurs every day of every second week.

```
public static void RecurEveryWeekdayEverySecondWeekSample()
{
    var startDate = new DateTime(2016, 06, 06);
    var controller = Factory.CreateController(startDate, "W2");
    foreach (var date in controller.Take(10))
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Monday, 6 June 2016   
>Tuesday, 7 June 2016   
>Wednesday, 8 June 2016   
>Thursday, 9 June 2016   
>Friday, 10 June 2016   
>Saturday, 11 June 2016   
>Sunday, 12 June 2016   
>Monday, 20 June 2016   
>Tuesday, 21 June 2016   
>Wednesday, 22 June 2016   

<a name="everynweeksonspecifieddays"/>
## Recur Every _{n}_ week(s) on specified day(s)

This example shows a sequence that recurs every Monday, Wednesday and Friday of every second week.

```
public static void RecurEveryMonWedFriEverySecondWeekSample()
{
    var startDate = new DateTime(2016, 06, 06);
    var days = (int)(DayOfWeekFlags.Monday | DayOfWeekFlags.Wednesday | DayOfWeekFlags.Friday);
    var controller = Factory.CreateController(startDate, "W" + days + ",2");
    foreach (var date in controller.Take(6))
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Monday, 6 June 2016  
>Wednesday, 8 June 2016  
>Friday, 10 June 2016  
>Monday, 20 June 2016  
>Wednesday, 22 June 2016  
>Friday, 24 June 2016  

<a name="everynmonthsonspecifieddays"/>
## Recur every _{n}_ months on specified days 

This example shows a sequence that recurs on the 6th day of every four months.

```
public static void RecurThe6thOfEveryFourMonthsSample()
{
    var startDate = new DateTime(2016, 06, 06);
    var controller = Factory.CreateController(startDate, "M6,4");
    foreach (var date in controller.Take(4))
        Console.WriteLine(date.ToShortDateString());
}
```

This yields the following results:

>6/06/2016  
>6/10/2016  
>6/02/2017  
>6/06/2017  

<a name="everyfrequencydayofeverynmonths"/>
## Recur every _{frequency} {day}_ of every _{n}_ months 

This example shows a sequence that recurs the last weekday of every month 

```
public static void RecurTheLastWeekdayOfEveryMonthSample()
{
    var startDate = new DateTime(2016, 06, 06);
    var controller = Factory.CreateController(startDate, "ML,wd,1");
    foreach (var date in controller.Take(3))
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Thursday, 30 June 2016  
>Monday, 1 August 2016  
>Wednesday, 31 August 2016  

<a name="everynyearsonthespecifieddayandmonth"/>
## Recur every _{n}_ years on the specified day and month 

This example shows a sequence that recurs every 4 years on the 29th of February

```
public static void RecurEvery4YearsOnFebruary29Sample()
{
    var startDate = new DateTime(2016, 06, 06);
    var controller = Factory.CreateController(startDate, "Y2,29,4");
    foreach (var date in controller.Take(4))
        Console.WriteLine(date.ToShortDateString());
}
```

This yields the following results:

>29/02/2020  
>29/02/2024  
>29/02/2028  
>29/02/2032  

<a name="everyfrequencedayofeveryspecifiedmontheverynyears"/>
## Recur every _{frequency}_ day of every specified month, every _{n}_ years  

This example shows a sequence that recurs 

```
public static void RecurEveryFourthTuesdayOfOctoberEverySecondYearTest()
{
    var startDate = new DateTime(2016, 06, 06);
    var controller = Factory.CreateController(startDate, "Y4,3,10,2");
    foreach (var date in controller.Take(3))
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Tuesday, 25 October 2016  
>Tuesday, 23 October 2018  
>Tuesday, 27 October 2020  
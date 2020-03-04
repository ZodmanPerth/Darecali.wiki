# Samples
<a name="top"/>
This section contains code samples to show how to use Darecali to get you started and to troubleshoot the syntax.

# Table of Contents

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
[Every _{frequency}_ _{day}_ of every specified month, every _{n}_ years](#everyfrequencydayofeveryspecifiedmontheverynyears)  

## Terminating a sequence
[Terminating at a specified date](#terminateatdate)  
[Terminating after a specified number of occurrences](#terminateaftern)  
[Terminating at either an end date or a number of occurrences, whichever comes first](#terminatefirst)  

#Samples 

<a name="everyndays"/>
## Recur every _{n}_ day(s)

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

[Back to top](#top)

---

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

[Back to top](#top)

---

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

[Back to top](#top)

---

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

[Back to top](#top)

---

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

[Back to top](#top)

---

<a name="everynmonthsonspecifieddays"/>
## Recur every _{n}_ months on specified day(s) 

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

[Back to top](#top)

---

<a name="everyfrequencydayofeverynmonths"/>
## Recur every _{frequency} {day}_ of every _{n}_ month(s) 

This example shows a sequence that recurs the last weekday of every month. 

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

[Back to top](#top)

---

<a name="everynyearsonthespecifieddayandmonth"/>
## Recur every _{n}_ years on the specified day and month 

This example shows a sequence that recurs every 4 years on the 29th of February.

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

[Back to top](#top)

---

<a name="everyfrequencydayofeveryspecifiedmontheverynyears"/>
## Recur every _{frequency}_ day of every specified month, every _{n}_ years  

This example shows a sequence that recurs every 4th Tuesday of October in every second year.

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

[Back to top](#top)

---

<a name="terminateatdate"/>
## Terminate at a specified date 

This example shows a sequence that recurs every weekday and terminates on the 1st of July. 

```
public static void RecurEveryWeekdayUntilTheFirstOfJuly()
{
    var startDate = new DateTime(2016, 06, 07);
    var terminationDate = new DateTime(2016, 07, 01);
    var controller = Factory.CreateController(startDate, "Dwd", terminationDate);
    foreach (var date in controller)
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Tuesday, 7 June 2016  
>Wednesday, 8 June 2016  
>Thursday, 9 June 2016  
>Friday, 10 June 2016  
>Monday, 13 June 2016  
>Tuesday, 14 June 2016  
>Wednesday, 15 June 2016  
>Thursday, 16 June 2016  
>Friday, 17 June 2016  
>Monday, 20 June 2016  
>Tuesday, 21 June 2016  
>Wednesday, 22 June 2016  
>Thursday, 23 June 2016  
>Friday, 24 June 2016  
>Monday, 27 June 2016  
>Tuesday, 28 June 2016  
>Wednesday, 29 June 2016  
>Thursday, 30 June 2016  
>Friday, 1 July 2016  

[Back to top](#top)

---

<a name="terminateaftern"/>  
## Terminates after a specified number of occurrences

This example shows a sequence that recurs every weekday for 7 times. 

```
public static void RecurEveryWeekday7Times()
{
    var startDate = new DateTime(2016, 06, 07);
    var controller = Factory.CreateController(startDate, "Dwd", numberOfOccurrences: 7);
    foreach (var date in controller)
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Tuesday, 7 June 2016  
>Wednesday, 8 June 2016  
>Thursday, 9 June 2016  
>Friday, 10 June 2016  
>Monday, 13 June 2016  
>Tuesday, 14 June 2016  
>Wednesday, 15 June 2016  

[Back to top](#top)

---

<a name="terminatefirst"/>  
## Terminate at first control point (end date or occurrences) 

This example shows a sequence that recurs every weekday and terminates at either the 1st of July or 15 occurrences (whichever comes first).

```
public static void RecurEveryWeekdayAndTerminateAtTheFirstOfJulyOrAfter15Times()
{
    var startDate = new DateTime(2016, 06, 07);
    var terminationDate = new DateTime(2016, 07, 01);
    var controller = Factory.CreateController(startDate, "Dwd", terminationDate, 15);
    foreach (var date in controller)
        Console.WriteLine(date.ToLongDateString());
}
```

This yields the following results:

>Tuesday, 7 June 2016  
>Wednesday, 8 June 2016  
>Thursday, 9 June 2016  
>Friday, 10 June 2016  
>Monday, 13 June 2016  
>Tuesday, 14 June 2016  
>Wednesday, 15 June 2016  
>Thursday, 16 June 2016  
>Friday, 17 June 2016  
>Monday, 20 June 2016  
>Tuesday, 21 June 2016  
>Wednesday, 22 June 2016  
>Thursday, 23 June 2016  
>Friday, 24 June 2016  
>Monday, 27 June 2016  

[Back to top](#top)  
[Back to home](https://github.com/ZodmanPerth/Darecali/wiki)
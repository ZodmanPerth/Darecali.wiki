# How to use the Factory

The Darecali Factory is the implementation of a typical factory pattern. 
It creates instances of all object types you interact with when using Darecali.

## Factory.CreateController()

This method creates a `SequenceController` object, representing a stream of dates and providing enumeration over the stream.

When calling this method, you provide
* the start date of the sequence
* the recurrence strategy (either using the [Strategy Definition Language](Strategy Definition Language.md) or a concrete instance of `IRecurrenceStrategy`)  
* the termination strategy of the sequence (if required)

__Examples__
```
//An infinite sequence of consecutive days, starting today

//Using the Strategy Definition Language 
Factory.CreateController(DateTime.Today, "D");

//Using a concrete instance of IRecurrenceStrategy 
Factory.CreateController(DateTime.Today, new Darecali.Strategy.EveryNthDayStrategy(1));
```



## Factory.CreateStrategy()

This method creates a concrete instance of `IRecurrenceStrategy` which defines the recurrence pattern of a date sequence.  This is injected into a `SequenceController` at construction time as an implementation of a strategy pattern. 

Call this method with the [Strategy Definition Language](Strategy Definition Language.md) to declare the recurrence pattern you want to use.
If the definition you provide is incorrect, an exception will be thrown that includes the syntax of the [Strategy Definition Language](Strategy Definition Language.md).

Alternatively, you can call `Factory.GetStrategyDefinitionUsage()` to proactively obtain this information.

__Example__
```
//Create a concrete instance of a strategy that recurs daily
var strategy = Factory.CreateStrategy("D");
```

## Factory.GetStrategyDefinitionUsage()

This methods simply returns the sytax of the [Strategy Definition Language](Strategy Definition Language.md).
__Example__
```
//Write the syntax of the Strategy Definition Language to the console window
Console.WriteLine(Factory.GetStrategyDefinitionUsage());
```

[Back to home](https://github.com/ZodmanPerth/Darecali/wiki)
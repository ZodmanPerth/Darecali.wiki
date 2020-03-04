# The Story of Darecali

> This page describes the personal journey I had creating Darecali, and the aspirations I had founding this project.  
> &nbsp;&nbsp;&nbsp;&nbsp;-- Carl Scarlett

## How it began

At the time I decided to create this library I was writing an app which relied on events that fired either on a single day or with a frequency.
I performed what I thought was a thorough search across the web for a trustworthy .NET library that could fill this requirement.

I didn't have much luck.  I found two code bases; both of which where mature enough to evaluate using community feedback and bug fix requests.
It was clear both had unresolved issues and were no longer supported by their respective authors.
Further, the places where the code was hosted didn't facilitate support and extension by the community.

## Personal aside

Several times in the past I've had the need and desire to create a recurring date library, but never the time.
Nowadays I'm a developer with over 20 years of commercial experience, yet its only recently that I've had the opportunity to work personal side projects. 

I'm now armed with a portable computer and commute to and from work via public transport.
This provides me with 20 minute windows of offline coding opportunity where I can chip away at my own things.

While I'm frequently squashed between commuters, and occasionally unable to find a seat, it's what I've got to work with.  Progress is agonisingly slow, however the payoff is worth it.  The experience has improved my development skills in unexpected ways and I'm very happy things are working out.
 
## Darecali Aspirations

Having failed to find an appropriate solution online I concluded it was time to write one myself.
The requirements I set for myself were:

* Open source so the community can leverage, contribute, and support it
* Release on NuGet for easy availability and integration
* Employ a solid and simple architecture for maintainability; no over-engineering
* Employ modern C# syntax and features
* Emply modern logical constructs (like date streams) for easy consumption
* Employ tried and tested constructs (like enumerators) for easy consumption
* Be LINQ friendly
* Ensure all recurrence types are fully backed/exercised by appropriate tests

Using the code bases I had found as references of pitfalls to avoid,
and my own app to drive how consumption would work in a real world scenario,
I plotted a course of action and started to TDD my way to success.

## Reality bites

After developing for some time I felt I was close to finishing.
However, during a rare moment where I had an hour or so to myself at home, I reviewed what I had written.

It was _woeful_.  

The code looked as though it were written by several different developers.  
There was no coherence.  
Maintaining it was going to be a horrible chore.  
It certainly didn't live up to my expectations or capabilities.

I had discovered that coding in 20 minute windows isn't a coding experience that promotes good quality code.

## Turning it around

After evaluating the problems with coding in short bursts I adjusted how I worked and set about refactoring my way back on track.
All those tests came in very handy, though I admit I spent the majority of the time re-writing the tests than the code.

Then I caught a break.

While on a cruise vacation with my family, my youngest daughter's sleep routine was serverly affected and she required a lot of time sleeping during the day.
This provided me luxurious hours of consecutive coding to sort everything out.

By the end of the cruise I had virtually completed the first version of Darecali.

## What, no release?

I had never released anything on open-source or NuGet, and I was back to those 20 minute windows of opportunity, so it took some time to get the first release out the door.
I was really putting myself out there, so naturally I wanted to ensure everything was quality and professional.

I remember it taking a week to investigate open source licensing alone.
Setting up for NuGet also took considerable time at the pace I could work.
And of course, I didn't want to release until I was sure that it was easy to consume.

That final test took the most time; integrated Darecali into my app to ensure it worked as expected.
This resulted in refactoring and re-architecting my app, making it much cleaner and simpler.

Happily everything went to plan, I released Darecali on NuGet and moved my source code to GitHub; the home of open source.

## Conclusion

Darecali has been made with great care and attention to detail.  
I hope you enjoy using it and that it provides a valuable building block to developers for years to come.

Cheers,  
Carl.  
June 12, 2016.

![Picture of Carl Scarlett](https://secure.gravatar.com/avatar/78e9bc2dd2c2726ff6cd3891fd9dd4bc)
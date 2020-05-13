# Timeline Callback System

## Architecture

All the cues on the timeline have their data passed into a single large table dat. When the playhead is within it's active region, callbacks will occur on it. Take a "Start" callback- the timer callback's onSegmentEnter first reaches into the table and decides what type of cue it is. This passes the cue type (a string) and the table row up to the "Facade" for processing. The Time Component knowns nothing about what where this data will end up, it just passes along the information. 

### The Facade
The Facade class contains a dictionary with references to the each cue type's Callback Class. It takes the cue type and translates that to a reference to a class, then calls the appropriate method.

### Cue Callback Classes
Every cue type (Media, TCP/IP, OSC, Script, etc) all have their own classes for their callbacks. They all derive from a base class called CueCallbackBaseClass. At the time of writing this, that class simply defines a general class interface: defines what methods should be available. 

### Why have classes for each type if it's just callbacks? 
Well, we could do this with a single script, but there are a bunch of problems with that- 

1. It would create a complex if/elif/elif tree. 
2. It's harder to share code
3. More complicated

An example is if you only plan on using a Media Cue. Because of this class structure, the only thing you have to think about is the Media class. Just leave the other classes blank because they won't even be getting used unless you add that cue type. Depending on how complicated you make your system, this can make these significantly more maintainable.


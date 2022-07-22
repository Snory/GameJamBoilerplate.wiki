## What

Simple solution to raise and listen to events. 

## Why

Mostly to limit dependencies or singletons

## How

Event is scriptable object (to have a possibility to serialized the events and use the fact that there is one instance of scriptable object available to everyone) with a list of EventListeners and method to raise event.

Once the event is evoked EventListener calls UnityEvent as response to raised event. 

It is possible to past event arguments as descendant of EventArgs class. If event is evoked without argument it used EventArgs.Empty. 


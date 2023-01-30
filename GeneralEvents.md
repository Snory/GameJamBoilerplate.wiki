## What

Simple solution to raise and listen to events with param of function EventArgs.

## Why

Mostly to limit dependencies or singletons in the project.

## How

Event is scriptable object (to have a possibility to serialized the events and use the fact that there is one instance of scriptable object available to everyone) with a list of EventListeners and method to raise event.

Once the event is evoked EventListener calls UnityEvent as response to raised event. 

It is possible to past event arguments as descendant of EventArgs class. If event is evoked without argument it used EventArgs.Empty. 

### Usage

For example to raise general event "GameDataLoaded" while passing class GameData in the event, it is necessary to create:

* Scriptable object from GeneralEvents - named it GameDataLoaded
* Pass created scriptable object to the class which should raise the event
* create class GameDataEventArgs which will inherit from EventArgs
    * inside the glass get attribute/property public GameData GameData;
* While raising event pass GameDataEventArgs in the Raise method
* On class which should listen to the event create method which will take as param EventArgs 
    * then cast the param in the body of method to GameDavaEventArgs
* Add GeneralEventListener to the scene
    * add event GameDataLoaded as event to which is should listen
    * add listener and its method 




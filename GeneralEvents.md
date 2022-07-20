## What

Simple solution to raise and listen to events. Contains:

* General events
  * events without any parametr, it is just notification that something happened
* General data events
  * events which are able to sent data 

## Why

Mostly to limit dependencies or singletons

## How

* EventData
  * EventData is scriptable object (to use its serialization) and can be send as parametr of Raise function
  * EventData should be used just as template, direct modification is not recommended since it would change the data for everyone

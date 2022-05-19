# Finite state machine

## What 

The basic idea was to be able to react on changes in the world by listening to UnityEvents without a need to have every information stored in "StateMachineController". 

## Why

To raise UnityEvent with <StateEventArguments> to which stateMachine can react by TransitTo(StateEventArguments) method. 

## How

Transit takes a current state and check if a transition is possible or not. If it is possible it returns a new state to transit into.

In the Update() method of StateMachine OnUpdate() of "State" is called which futher calls an Actions to be done during the state.

Finite state machine is composed by:

1. State
2. StateAction
3. StateTransition
4. StateTransitionCondition
5. StateMachine
6. StateEventArguments
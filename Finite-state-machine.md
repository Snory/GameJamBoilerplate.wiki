# Finite state machine

## Basic idea 

The basic idea was to be able to react on changes in the world by listening to UnityEvents. I did not like the idea of having the StateMachine being huge class taking storing all the information necessary to transit between states. 


## Technical solution

Finite state machine is composed by:

1. State
2. StateAction
3. StateTransition
4. StateTransitionCondition
5. StateMachine
6. StateEventArguments
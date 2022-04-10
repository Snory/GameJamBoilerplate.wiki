# Finite state machine

## Basic idea 

The basic idea was to be able to react on changes in the world by listening to UnityEvents without a need to have every information stored in "StateMachineController". 

Therefore you can raise UnityEvent with <StateEventArguments> which the StateMachine can react to by TransitTo(StateEventArguments) method. Transit to will take current state and check if transition is possible or not. If it is possible it will return new state to transit into.

In the Update() method of StateMachine OnUpdate of state is called which futher call Actions to be done during the state.


## Technical solution

Finite state machine is composed by:

1. State
2. StateAction
3. StateTransition
4. StateTransitionCondition
5. StateMachine
6. StateEventArguments
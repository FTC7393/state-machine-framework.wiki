The Transition class stores an [[EndCondition]] and the next [[StateName|The State Interface]]. It is used in [[AbstractState]] to keep track of the transitions out of a state.

[ftc/electronvolts/statemachine/Transition.java](https://github.com/FTC7393/state-machine-framework/blob/master/src/ftc/electronvolts/statemachine/Transition.java)
```java
package ftc.electronvolts.statemachine;

/**
 * This file was made by the electronVolts, FTC team 7393
 *
 * A transition contains an end condition and an associated statename for the next state to be executed
 */
public class Transition {
    private final EndCondition endCondition;
    private final StateName nextStateName;

    /**
     * On creation, the transition must be given an end condition and the name of the next state
     *
     * @param endCondition  the end condition
     * @param nextStateName the name of the next state
     */
    public Transition(EndCondition endCondition, StateName nextStateName) {
        this.endCondition = endCondition;
        this.nextStateName = nextStateName;
    }

    public EndCondition getEndCondition() {
        return endCondition;
    }

    public StateName getNextStateName() {
        return nextStateName;
    }
}
```
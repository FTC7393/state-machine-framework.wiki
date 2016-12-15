We have established that all states need an "act" method, but what if the state needs a method that runs once before the main loop starts or a method that runs after the state ends? And what about moving from one state to the next?

AbstractState is a more complex (than [[BasicAbstractState]]) implementation of the [[State]] interface that separates the State's functionality from the transitions to other states. It separates the act() method into three methods: init(), run(), and dispose().

* The init() method is called the first time the state is run. You can reset values, turn on motors, etc.
* The run() method is called every loop after init(). You can update motor powers, display values on telemetry, etc.
* The dispose() method is called after the state is done. You can turn off motors, close files, etc.

The way AbstractState handles the transitions to other states is by using [[Transition]]s. When it is created, a list of transitions are passed in.

You can see examples of AbstractState (and [[BasicAbstractState]]) in the [[States]] factory class.

[ftc/electronvolts/statemachine/AbstractState.java](https://github.com/FTC7393/state-machine-framework/blob/master/src/ftc/electronvolts/statemachine/AbstractState.java)
```java
package ftc.electronvolts.statemachine;

import java.util.Collection;

/**
 * This file was made by the electronVolts, FTC team 7393
 *
 * AbstractState is a simple state that handles transitions.
 */
public abstract class AbstractState implements State {
    // List of possible transitions to other states
    private final Collection<Transition> transitions;

    private boolean isRunning = false;
    private final StateName stateName;

    /**
     * An abstract state must contain a list of transitions, containing end
     * conditions and their respective states.
     *
     * @param stateName the name of this state
     * @param transitions the list of transitions
     * @see Transition
     */
    public AbstractState(StateName stateName, Collection<Transition> transitions) {
        this.stateName = stateName;
        this.transitions = transitions;
    }

    /**
     * Implementation of the getName() method in the State interface
     *
     * @return the state's name for use in the builder
     */
    @Override
    public StateName getName() {
        return stateName;
    }

    /**
     * Implementation of the act() method in the State interface
     * Cycles through Transitions to run one of the next states if its
     * EndCondition has been met. Does "edge detection" on the state, running
     * init() for the first cycle, run() for subsequent cycles, and dispose()
     * for the last cycle.
     *
     * @return The name of the state to be run next cycle (returns itself if
     *         there are no state changes)
     */
    @Override
    public StateName act() {
        if (!isRunning) {
            init();
            isRunning = true;
            for (Transition t : transitions) {
                t.getEndCondition().init();
            }
        }
        for (Transition t : transitions) {
            if (t.getEndCondition().isDone()) {
                dispose();
                isRunning = false;
                return t.getNextStateName();
            }
        }
        run();
        return stateName;
    }

    /**
     * Run once when the state is initialized.
     * This can run tasks such as starting motors.
     */
    public abstract void init();

    /**
     * Run every cycle after init()
     * This can do tasks such as gyro stabilization or line following
     */
    public abstract void run();

    /**
     * Run once when the state is finished before the next state is initialized.
     * This can do any cleaning up, such as stopping any started motors.
     */
    public abstract void dispose();
}
```
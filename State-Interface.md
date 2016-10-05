## The State Interface: A simple interface for all states

```java
public interface State {
    StateName act();
}

public interface StateName {
    String name();
}
```
In Java, an interface sets requirements for the classes that implement it. The State interface says that each implementation of the State interface must have an act method which returns the name of the state to be run next call of the loop method. It can return its own name or the name of another state if the current state is done.
The StateName interface is meant to be implemented by an enum which contains the names of all the states you want to set up.
The state interface itself is used for all other states, including AbstractState.
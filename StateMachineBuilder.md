## StateMachineBuilder: Putting it all together
This is a simplified version of our StateMachineBuilder class. This class is responsible for managing the linkage of the states. It stores a map of the names of the states and the state itself. It also includes convenience methods to easily add pre-defined states to the state machine, reducing the complexity of adding states. When all the states are done being added, the build method is called, which returns a StateMachine object. That object has an act() method which performs the actions defined by the states.

```java
public class StateMachineBuilder {
   private Map<StateName, State> stateMap = new HashMap<StateName, State>();
   private final StateName firstStateName;

   public StateMachineBuilder(StateName firstStateName){
       this.firstStateName = firstStateName;
   }

   public void add(StateName stateName, State state){
       stateMap.put(stateName, state);
   }

   public StateMachine build(){
       return new StateMachine(stateMap, firstStateName);
   }

   public void addWait(StateName stateName, long durationMillis, StateName nextStateName) {
       add(stateName, States.empty(ts(EndConditions.timed(durationMillis), nextStateName)));
   }

   public void addWait(StateName stateName, MatchTimer matchTimer, long durationMillis, StateName nextStateName) {
       add(stateName, States.empty(ts(EndConditions.matchTimed(matchTimer, durationMillis), nextStateName)));
   }

   public void addServo(StateName stateName, ServoCommand servoCommand, boolean waitForDone, StateName nextStateName) {
       add(stateName, States.servoTurn(servoCommand, waitForDone, nextStateName));
   }

   public void addTelem(StateName stateName, String message, double value) {
       add(stateName, States.telemetry(message, value));
   }
}
```
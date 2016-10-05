## AbstractState: A robust framework fit for most states
```java
public abstract class AbstractState implements State {
   private final List<Transition> transitions;

   private boolean isStarted = false;

   AbstractState(List<Transition> transitions) {
       this.transitions = transitions;
   }

   abstract void init();
   abstract void run();
   abstract void dispose();

   @Override
   public StateName act() {
       if (!isStarted) {
           init();
           isStarted = true;\
           for (Transition t : transitions) {
               t.getEndCondition().init();
           }
       }
       for (Transition t : transitions) {
           if (t.getEndCondition().isDone()) {
               dispose();
               isStarted = false;
//                t.getNextStateName().act();
               return t.getNextStateName();
           }
       }
       run();
       return null;
   }
}
```

AbstractState provides us all of the methods needed for most of our states. We have established that all states need an “act” method, but what if the state needs a method that runs once before the main loop starts or a method that runs after the state ends? And what about moving from one state to the next? AbstractState solves these problems by creating an initialization method and dispose method, as well as automatically handling the transition from one state to the next when a specific end condition (or multiple end conditions) are met. 
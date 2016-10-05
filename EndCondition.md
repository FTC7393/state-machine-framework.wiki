## EndCondition: Conditional statements in a linear design
```java
public interface EndCondition {
   void init();

   boolean isDone();
}
```

This is an interface used by AbstractState. Every implementation of it must have an “init” method, where sensors or motors can be reset, and values can be initialized. It also must have an “isDone” method, where it can read the sensors, motors, etc., and report back to tell if the condition has been met.
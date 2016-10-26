EndConditions is a factory for the most commonly used [[EndCondition]] objects. Storing all of these end conditions in one place allows programmers to write and debug autonomous code quickly. These end conditions range from simple tasks such as reporting whether or not a certain amount of time has passed to more complicated tasks like reporting if a sensor has reached a certain value. See also: [[States]]

Note: most of the methods are not shown here. To see them, click the link.

[ftc/electronvolts/statemachine/EndConditions.java](https://github.com/FTC7393/state-machine-framework/blob/master/src/ftc/electronvolts/statemachine/EndConditions.java)

```java
package ftc.electronvolts.statemachine;

import java.util.List;

import ftc.electronvolts.util.InputExtractor;
import ftc.electronvolts.util.MatchTimer;

/**
 * This file was made by the electronVolts, FTC team 7393
 *
 * This is a factory class for the EndCondition interface.
 * It contains methods which return some useful end conditions that can be used not only in the
 * state machine, but also anywhere in your code.
 *
 * To write your own EndCondition factory, make a class that extends this one and add your own
 * methods. It will inherit all these methods as well, so that when you use your class, you will
 * have access to all these methods and your own in one place.
 */
public class EndConditions {
    /**
     * An end condition that finishes after a certain amount of time
     *
     * @param durationMillis the amount of time to wait before finishing
     * @return the end condition
     */
    public static EndCondition timed(final long durationMillis) {
        return new EndCondition() {
            private long endTime;

            @Override
            public void init() {
                endTime = System.currentTimeMillis() + durationMillis;
            }

            @Override
            public boolean isDone() {
                return System.currentTimeMillis() >= endTime;
            }
        };
    }

    /**
     * @param inputExtractor the input extractor
     * @param target         the target value
     * @param inclusive      whether or not the values being equal satisfies the condition
     * @return the end condition
     */
    public static EndCondition valueGreater(final InputExtractor<Double> inputExtractor, final double target, final boolean inclusive) {
        return new EndCondition() {
            @Override
            public void init() {

            }

            @Override
            public boolean isDone() {
                if (inclusive) {
                    return inputExtractor.getValue() >= target;
                } else {
                    return inputExtractor.getValue() > target;
                }
            }
        };
    }

    //...
    //The rest are not shown here
}
```
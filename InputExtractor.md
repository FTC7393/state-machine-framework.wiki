InputExtractor is an interface that can be any type. It has one method, getValue(), that returns a value of that type. It is used where an input must be passed in, but that input needs to be generic.

InputExtractor is used to get inputs for a variety of uses:
* [[Logging|Logger]]
* [[Digital edge detection|DigitalInputEdgeDetector]]
* [[Analog scaling|AnalogInputScaler]]
* Comparing inputs in [[EndConditions]]

[ftc/electronvolts/util/InputExtractor.java](https://github.com/FTC7393/state-machine-framework/blob/master/src/ftc/electronvolts/util/InputExtractor.java)
```java
package ftc.electronvolts.util;

/**
 * This file was made by the electronVolts, FTC team 7393
 *
 * This class is used to extract a static method and store it in an object
 */
public interface InputExtractor<Type> {
    /**
     * @return the value from wherever the InputExtractor got it
     */
    Type getValue();
}
```
TeamColor is an enum that represents the alliance a robot is on. It has 3 possible values: `RED`, `BLUE`, and `UNKNOWN`. To convert a string to a TeamColor, use the `TeamColor.fromString()` method. This method converts the input to capital letters. Then it searches in the string for "RED" and "BLUE". If it doesn't find either one, it then searches for "R" and "B".

[ftc/electronvolts/util/TeamColor.java](https://github.com/FTC7393/state-machine-framework/blob/master/src/ftc/electronvolts/util/TeamColor.java)
```java
package ftc.electronvolts.util;

/**
 * This file was made by the electronVolts, FTC team 7393
 *
 * This is a class that stores which team you are on.
 */
public enum TeamColor {
    RED,
    BLUE,
    UNKNOWN;
    
    public static TeamColor fromString(String s){
    	s = s.toUpperCase();
    	if (s.contains("BLUE"))	return BLUE;
    	if (s.contains("RED"))	return RED;
    	if (s.contains("B"))	return BLUE;
    	if (s.contains("R"))	return RED;
    	return UNKNOWN;
    }
}
```
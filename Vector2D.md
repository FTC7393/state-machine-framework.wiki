Vector2D | [[Vector3D]]
***
Vector2D stores a mathematical vector in 2 dimensions. You can create it from cartesian (x, y) with `new Vector2D(x, y)` or polar (r, θ) with `Vector2D.fromPolar2D(r, theta)`, where "theta" is an [[Angle]] object.

Vector2D has 4 getters:
* `double getX()`
* `double getY()`
* `double getLength()`
* [[Angle]]` getDirection()`

And a static method to compute the dot product of two Vector2D objects.
```java
public static double dotProduct(Vector2D v1, Vector2D v2)
```

[ftc/electronvolts/util/Vector2D.java](https://github.com/FTC7393/state-machine-framework/blob/master/src/ftc/electronvolts/util/Vector2D.java)
```java
package ftc.electronvolts.util;

/**
 * This file was made by the electronVolts, FTC team 7393
 * Date Created: 10/1/16
 */

public class Vector2D {
    //the 3 components of the vector
    private final double x;
    private final double y;

    /**
     * create a vector using polar coordinates
     *
     * @param magnitude the magnitude of the 2-D vector
     * @param angle     the direction of the 2-D vector
     * @return the created vector
     */
    public static Vector2D fromPolar2D(double magnitude, Angle angle) {
        double angleRads = angle.radians();
        double x = magnitude * Math.cos(angleRads);
        double y = magnitude * Math.sin(angleRads);
        return new Vector2D(x, y);
    }

    /**
     * create a vector using x and y
     *
     * @param x x component
     * @param y y component
     */
    public Vector2D(double x, double y) {
        this.x = x;
        this.y = y;
    }

    //getters
    public double getX() {
        return x;
    }

    public double getY() {
        return y;
    }

    /**
     * uses the Pythagorean theorem
     *
     * @return the length or magnitude of the vector
     */
    public double getLength() {
        return Math.sqrt(x * x + y * y);
    }

    //

    /**
     * The order does not matter for the cross product
     *
     * @param v1 one vector
     * @param v2 another vector
     * @return the dot product of the two vectors
     */
    public static double dotProduct(Vector2D v1, Vector2D v2) {
        return v1.x * v2.x + v1.y * v2.y;
    }

    public Angle getDirection() {
        return Angle.fromRadians(Math.atan2(y, x));
    }
}
```
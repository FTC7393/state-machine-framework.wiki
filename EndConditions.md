## EndConditions: Storage of multiple end conditions for easy reference
```java
public class EndConditions {

   public static EndCondition timed(final long durationMillis) {

       return new EndCondition() {
           private long startTimeMillis;
           @Override
           public void init() {
               startTimeMillis = System.currentTimeMillis();
           }

           @Override
           public boolean isDone() {
               long tm = System.currentTimeMillis() - startTimeMillis;
               Hardware.getTelem().addData("01", "timer = " + tm);

               return tm >= durationMillis;
           }
       };
   }

public static EndCondition averagedSensor(final AveragedSensor averagedSensor, final double target, final boolean greater){
   return new EndCondition() {
       @Override
       public void init() {}

       @Override
       public boolean isDone() {
           if (greater) {
               return (averagedSensor.getValue() >= target);
           } else {
               return (averagedSensor.getValue() <= target);
           }
       }
   };
}

   public static EndCondition gyroCloseTo(final GyroSensor gyro, int target, double toleranceDegrees){
       final double toleranceRadians = Math.toRadians(toleranceDegrees);
       final Vector3D targetVector = Vector3D.newFromPolarDegrees2D(1, target);
       return new EndCondition() {
           @Override
           public void init() {}

           @Override
           public boolean isDone() {
               Vector3D gyroVector = Vector3D.newFromPolarDegrees2D(1, gyro.getHeading());
               double separation = Math.abs(Vector3D.signedAngularSeparation(targetVector, gyroVector));
               return separation <= toleranceRadians;
           }
       };
   }
}
```
EndConditions is a factory for the most commonly used end conditions. Storing all of these end conditions in one place allows programmers to write and debug autonomous code quickly. These end conditions range from simple tasks such as reporting whether or not a certain amount of time (EndCondition timed) has passed to more complicated tasks like reporting if the robot is in a specified orientation (EndCondition gyroCloseTo).
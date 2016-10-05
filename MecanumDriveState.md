## An example state: MecanumDriveState
```java
public class MecanumDriveState extends AbstractState {
   private final double velocity;
   private final double direction;
   private final double orientation;
   private final MecanumControl mecanumControl;
   private final double maxAngularSpeed;

   public MecanumDriveState(List<Transition> transitions, MecanumControl mecanumControl, double velocity, double direction, double orientation, double maxAngularSpeed) {
       super(transitions);
       this.velocity = velocity;
       this.direction = direction;
       this.orientation = orientation;
       this.mecanumControl = mecanumControl;
       this.maxAngularSpeed = maxAngularSpeed;
       mecanumControl.setDriveMode(MecanumRobot.MecanumDriveMode.NORMALIZED);
   }
   public MecanumDriveState(List<Transition> transitions, MecanumControl control, double velocity, double direction, double orientation) {
       this(transitions, control, velocity, direction, orientation, MecanumControl.DEFAULT_MAX_ANGULAR_SPEED);
   }

   @Override
   void init() {
       mecanumControl.startComplexManeuver(velocity, direction, orientation, maxAngularSpeed);
   }

   @Override
   void run() {
       mecanumControl.act();
   }

   @Override
   void dispose() {
       mecanumControl.stopMotors();
   }
}
```

In this example, we use an AbstractState to control the driving of the robot. The constructor takes the list of state transitions, a MecanumControl to run the drive command, and the drive command parameters (velocity, direction, orientation, and maxAngularSpeed). Every loop, the state machine will call the “run” method, which calls MecanumControl.act(), updating the speeds of the motors based on information from the gyroscope and the specified heading (direction), velocity, and orientation.
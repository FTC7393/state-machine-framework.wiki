PIDController computes the correction on an output based on an input and 3 constants: P, I, and D. These 3 constants, along with the maximum output, are given when PIDController is created.

The main function is computeCorrection. It takes the target position (setPoint) and the measured actual position (input) as parameters. It finds the delta time (timeChange), and from that calculates the change in the integral-term (iTerm) and the change in input per time (dInput). Then it calculates output:
```
output = pGain * error + iTerm - dGain * dInput;
```
* `pGain * error` is the **P**roportional term
* `iTerm` is the **I**ntegral term that is accumulated over time
* `dGain * dInput` is the **D**erivative term that is calculated from the delta input

The `initialize()` function should be called when the controller has been inactive for a while.

[ftc/electronvolts/util/PIDController.java](https://github.com/FTC7393/state-machine-framework/blob/master/src/ftc/electronvolts/util/PIDController.java)
```java
package ftc.electronvolts.util;

/**
 * This file was made by the electronVolts, FTC team 7393
 *
 * A PID controller to use for controlling motors
 */
public class PIDController {
    private final double pGain, iGain, dGain;
    private final double maxOutput;
    private double iTerm = 0;
    private double input = 0, lastInput = 0;
    private long lastTime = -1;

    /**
     * create a new PID controller
     *
     * @param pGain     p constant
     * @param iGain     i constant
     * @param dGain     d constant
     * @param maxOutput the max value of the
     */
    public PIDController(double pGain, double iGain, double dGain, double maxOutput) {
        this.pGain = pGain;
        this.iGain = iGain;
        this.dGain = dGain;
        this.maxOutput = maxOutput;
    }

    /**
     * @param setPoint the target avlue
     * @param input    the actual value
     * @return the output of the PID
     */
    public double computeCorrection(double setPoint, double input) {
        long now = System.currentTimeMillis();
        double output = 0;
        if (lastTime == -1) {
            lastTime = now;
        } else {
            double timeChange = now - lastTime;
            if (timeChange > 0) {
                this.input = input;

                // Compute all the working error variables
                double error = setPoint - input;
                iTerm += iGain * error * timeChange;
                iTerm = Utility.mirrorLimit(iTerm, maxOutput);
                double dInput = (input - lastInput) / timeChange; //compute dInput instead of dError to avoid spikes

                //Compute PID Output
                output = pGain * error + iTerm - dGain * dInput;
                output = Utility.mirrorLimit(output, maxOutput);

                //Remember some variables for next time
                lastInput = input;
                lastTime = now;
            }
        }
        return output;
    }

    public void initialize() {
        lastInput = input;
        iTerm = 0;
    }
}
```
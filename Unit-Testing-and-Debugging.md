# FRC Java Programming Guide

## Unit Testing & Debug Logging for Beginner Robot Programmers

This guide teaches two habits that dramatically improve robot code quality:

1. **Unit test your logic** (so you can prove it works without a robot)
2. **Print / log key values** (so you can see what the robot thinks is happening)

---

# Why Do This?

## Why Unit Testing Helps (Especially in FRC)

* **Robot time is scarce.** You can test math and decision logic on your laptop in seconds instead of waiting for a robot, battery, field space, and drivers.
* **Catches regressions.** If you fix one bug and accidentally break something else, tests tell you immediately.
* **Makes refactoring safe.** You can improve code structure without fear because tests confirm behavior didn’t change.
* **Builds confidence for beginners.** Tests turn “I think it works” into “it’s proven.”

---

## Why Printing / Logging Helps

* **Robots fail silently.** Most bugs are:

  * Inputs aren’t what you think
  * Units are wrong
  * A value is saturating/clamping
* **You can debug in real conditions.** Sensors, latency, brownouts, and driver behavior are hard to simulate perfectly—logs show reality.
* **You learn faster.** Seeing live values teaches cause-and-effect (joystick → command → subsystem → motor output).

---

## Rule of Thumb

* **Unit tests** validate your *logic* (math, state machines, conversions, limits).
* **Logs** validate your *wiring + sensors + runtime behavior*.

---

# Team Workflow (Simple and Beginner-Friendly)

## Step 1: Split Code into “Pure Logic” and “Robot Hardware”

Unit testing is easiest when code does **not** depend on motors/sensors.

Create small classes with methods like:

* Joystick shaping / deadbands
* Angle wrap / clamp
* Feedforward calculations
* Setpoint limiting
* “Should we shoot?” decision logic
* State machine transitions

Then your command/subsystem calls these methods.

### ❌ Bad for Testing

Logic hidden inside `execute()` with sensor reads and motor writes mixed in.

### ✅ Good for Testing

`execute()` reads sensors → calls pure method(s) → outputs result.

---

# Setting Up Unit Tests in a WPILib Java Project (GradleRIO)

WPILib projects already use Gradle, so you add JUnit tests in the standard place:

```
src/main/java/...   → robot code  
src/test/java/...   → unit tests
```

In most WPILib Java templates, JUnit is already available. If not, add it in `build.gradle`.

## Run Tests

VS Code:

* Testing panel (beaker icon)

Terminal:

```
./gradlew test
```

Windows:

```
gradlew.bat test
```

---

# Example 1: Unit Test a Deadband + Scaling Function

Deadbands are a classic FRC bug source.

## Production Code

```java
package frc.robot.util;

public class InputUtil {
    private InputUtil() {}

    /** Applies deadband and rescales so output still reaches 1.0. */
    public static double applyDeadband(double value, double deadband) {
        if (deadband < 0 || deadband >= 1) {
            throw new IllegalArgumentException("deadband must be in [0, 1)");
        }

        double abs = Math.abs(value);
        if (abs <= deadband) return 0.0;

        // Rescale to preserve full range
        double scaled = (abs - deadband) / (1.0 - deadband);
        return Math.copySign(scaled, value);
    }
}
```

---

## Unit Test

```java
package frc.robot.util;

import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;

class InputUtilTest {

    @Test
    void deadbandZeroesSmallInputs() {
        assertEquals(0.0, InputUtil.applyDeadband(0.05, 0.1), 1e-9);
        assertEquals(0.0, InputUtil.applyDeadband(-0.1, 0.1), 1e-9);
    }

    @Test
    void deadbandRescalesOutsideBand() {
        assertEquals(0.5, InputUtil.applyDeadband(0.55, 0.1), 1e-9);
        assertEquals(-0.5, InputUtil.applyDeadband(-0.55, 0.1), 1e-9);
    }

    @Test
    void deadbandKeepsEndpoints() {
        assertEquals(1.0, InputUtil.applyDeadband(1.0, 0.1), 1e-9);
        assertEquals(-1.0, InputUtil.applyDeadband(-1.0, 0.1), 1e-9);
    }

    @Test
    void invalidDeadbandThrows() {
        assertThrows(IllegalArgumentException.class,
            () -> InputUtil.applyDeadband(0.2, 1.0));
    }
}
```

**What this prevents:**

* Sluggish drive feel
* Sign mistakes
* Off-by-one deadband logic
* Invalid parameter use

---

# Example 2: Unit Test Angle Wrap (Common Swerve Pitfall)

## Production Code

```java
package frc.robot.util;

public class AngleUtil {
    /** Wraps degrees to [-180, 180). */
    public static double wrapTo180(double deg) {
        double x = deg % 360.0;
        if (x >= 180.0) x -= 360.0;
        if (x < -180.0) x += 360.0;
        return x;
    }
}
```

---

## Unit Test

```java
package frc.robot.util;

import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.Test;

class AngleUtilTest {

    @Test
    void wrapsCorrectly() {
        assertEquals(0.0, AngleUtil.wrapTo180(0), 1e-9);
        assertEquals(10.0, AngleUtil.wrapTo180(370), 1e-9);
        assertEquals(-10.0, AngleUtil.wrapTo180(-370), 1e-9);
        assertEquals(-180.0, AngleUtil.wrapTo180(180), 1e-9);
        assertEquals(179.0, AngleUtil.wrapTo180(179), 1e-9);
    }
}
```

**What this prevents:**

* Swerve modules jumping at wrap boundaries
* Weird 360° flips

---

# Debug Printing / Logging

## Prefer These Over `System.out.println`

* `SmartDashboard.putNumber(...)`
* `DataLogManager`
* `DriverStation.reportWarning(...)`

---

## Enable Data Logging

In `Robot.java`:

```java
import edu.wpi.first.wpilibj.DataLogManager;
import edu.wpi.first.wpilibj.DriverStation;

public class Robot extends TimedRobot {
  @Override
  public void robotInit() {
    DataLogManager.start();
    DriverStation.startDataLog(DataLogManager.getLog());
  }
}
```

---

# Avoid Log Spam

## Log Only When Value Changes

```java
public class DebugUtil {
    private double last = Double.NaN;

    public void logIfChanged(String name, double value, double epsilon) {
        if (Double.isNaN(last) || Math.abs(value - last) > epsilon) {
            System.out.println(name + ": " + value);
            last = value;
        }
    }
}
```

---

## Log at a Slower Rate

```java
import edu.wpi.first.wpilibj.Timer;

public class RateLimitedLogger {
    private double nextTime = 0;

    public void logEvery(String msg, double periodSeconds) {
        double now = Timer.getFPGATimestamp();
        if (now >= nextTime) {
            System.out.println(msg);
            nextTime = now + periodSeconds;
        }
    }
}
```

---

# What to Log (Minimum Viable Debug Set)

For any closed-loop system (drive velocity, arm position, shooter RPM), log:

* **Setpoint**
* **Measurement**
* **Error = setpoint − measurement**
* **Output (voltage or percent)**
* **Mode (disabled, open-loop, closed-loop)**

Example:

```java
SmartDashboard.putNumber("Shooter/SetpointRPM", setpointRpm);
SmartDashboard.putNumber("Shooter/MeasuredRPM", getShooterRpm());
SmartDashboard.putNumber("Shooter/ErrorRPM", setpointRpm - getShooterRpm());
SmartDashboard.putNumber("Shooter/AppliedVolts", motor.getAppliedOutput() * 12.0);
```

---

# The Debug Ladder

Teach students to climb this ladder instead of guessing:

1. Write/Run unit test for the pure method.
2. Add logs around real robot inputs/outputs.
3. Compare expected vs actual (units? sign? scaling? offsets?).
4. Fix and rerun tests + verify logs.

---

# High-Payoff Things to Unit Test First

* Deadbands
* Clamp / saturate to min/max
* Unit conversions (ticks ↔ radians, meters ↔ inches, RPM ↔ rad/s)
* Angle wrap and shortest-path calculations
* “Decision” logic (when do we auto-shoot / auto-align / stop intake?)
* State machine transitions (IDLE → INTAKING → HOLDING → SHOOTING)

---

# Simple Team Rules

1. Any method with math or branching gets a unit test.
2. Any sensor → actuator path logs setpoint/measurement/error/output.
3. No permanent `println` spam. Use rate limiting or dashboard/logs.
4. If a bug is found, add a test that would have caught it.

---


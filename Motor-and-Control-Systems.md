# Motor Libraries
For programming we don't really care about the physical motor (unless if you're similuating) but more about the motor controller that's controlling the motors.
## REV
We use [REV Lib](https://docs.revrobotics.com/revlib) to control anything that's controlled by a REV motor controller. Mainly SPARKMax motor controllers.

##CTRE (Cross The Road Electronics)
We use Phoenix [5](https://v5.docs.ctr-electronics.com/en/stable/)/[6](https://v6.docs.ctr-electronics.com/en/latest/index.html) to control our CTRE motor controllers. Mainly TalonFX (built into Falcon and Krakon motors) but there are also Victor and TalonSRX for the dumb DC motors. Victor and TalonSRX uses Phoenix 5 but TalonFX uses 6.

## Make them move
There are multiple ways to make them move but we make controlled motor movment mainly through feedforward and feedback (PID) control. For more information please visit WPILIB ([FEEDFORWARD EXPLAINED](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/feedforward.html) , [FEEDBACK EXPLAINED](https://docs.wpilib.org/en/stable/docs/software/advanced-controls/controllers/pidcontroller.html)).

Motor vendors (REV and CTRE) have their own PID and FF controllers built into the motor controllers themselves and it's similar concept. For more information please navigate to the following links:

### [CTRE controllers](https://v6.docs.ctr-electronics.com/en/latest/docs/api-reference/device-specific/talonfx/closed-loop-requests.html)

### REV:

#### [feedforward controllers ](https://docs.revrobotics.com/revlib/spark/closed-loop/feed-forward-control)

#### [PID controllers](https://docs.revrobotics.com/revlib/spark/closed-loop/closed-loop-control-getting-started)
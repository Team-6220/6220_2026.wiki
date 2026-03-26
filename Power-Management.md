## Why power management
Power management is actually pretty important because it prevents something called a brown out, which gives you jerking motor movements and therefore inaccurate results for shooters, drivetrain, or arm.

Usually brown out is from the battery voltage getting too low. This could be from using the battery for a long time (very common in long-duration testing) or the battery itself is not good (the maximum capacity of the battery is low to start with so the battery doesn't last so long).

# Software Based Power Management
## Links to different motors' power management doc
TalonFX's documentation is [here](https://v6.docs.ctr-electronics.com/en/stable/docs/hardware-reference/talonfx/improving-performance-with-current-limits.html)
> Quick summary: stator limit is overall, supply current is how much motor controller draw from battery

Revlib's documentation is [here](https://docs.revrobotics.com/revlib/spark/configuring-a-spark#use-cases)

For TalonFX's you should set both the stator and the suplly limit. For REV motors, you should also set both stall limit and free limit.

NOTE: For REV motors, the stall limit should be higher than the freelimit because when the motor is stalling, it is under very very heavy load.

## How to get the best current limits
1. Smartdashboard the current when you're trying to set them
> Syntax
> Rev:
> `motor.getOutputCurrent();`
> TalonFX:
> `motor.getStatorCurrent()` and `motor.getSupplyCurrent()`
NOTE: You can also do `.getMotorVoltage()` for TalonFXs or `.getBusVoltage()` for REV motors to output the voltage, it could be useful for debugging.
2. Run the motor at under it's full load
> For example: for swerve you can make the bot go against the wall and drive into it and see the current use)
3. Set the stator/stall current limit to 5-10amps below that max load depend on the mechanism.
4. Test the current limit to make sure it have enough current to perform the task required
NOTE: If current limit set too low, motor will be very "soft" and unable to perform the task to it's fullest, if the current limit is too high, motor will draw too much power causing brown outs.

## Other resources
Check out [this](https://docs.google.com/document/d/1qXhl_oSRuYUbB9WmUvxAIOXXm7uJ_A5L83a_QmzG70M/edit?usp=sharing) article on more information (mostly redundent but good AI summary)
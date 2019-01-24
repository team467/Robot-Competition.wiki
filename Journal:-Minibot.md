# Sat, Jan 19, 2019
Code was deployed to minibot.
Progress was delayed by a wiring problem and by an incorrect gearbox being installed.
The code appeared to basically work, albeit with the above problems, but much more testing is needed.

# Mon, Jan 21, 2019
Adis16448 problem was fixed(By completely changing the class) so the minibot can now see the adis. 
Minibot controls were fixed, and robot now drives at a blazing full speed.
The Gyro turn was continuously turning and setSetPoint(); seems to change the velocity
Next time: we need to fix the setsetpoint(); and see if the talon can take an external pid source

#Wednesday, Jan 23, 2019
The robot now drives and turns to the correct angle.
Friday, Jan 25, 2019 goal is to make the minibot code able to be pulled into master and integrate it with Friedman's network table code.
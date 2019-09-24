

# Implementation thoughts:  joystick driver
On boot, we want to auto-detect any connected gamepads.  Build a list of them.  

On game start, we want to register a selected gamepad.  Wait for any button press, then do the registration handshake.  Maybe reserve a button for this?  Need one client per gamepad.

Then, only send commands for *registered* gamepads.  Does that mean each gamepad has two states?  Registration and "play"...which lends to an OOP design.  Gamepad object?

Hmmm...each gamepad has it's own "read_loop".  Does that mean we want one "process/thread" per gamepad?
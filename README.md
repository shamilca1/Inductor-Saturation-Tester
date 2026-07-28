# Inductor-Saturation-Tester
Inductor Saturation Tester built around the UC3843 PWM Controller IC.

The tester leverages one of the key features of the UC3843's peak current mode control architecture. By utilizing the current sense input, the controller automatically terminates the PWM pulse once the preset peak current threshold is reached. This behavior was exploited to accurately characterize the saturation current of inductors, providing a simple and effective testing method.

The circuit incorporates an adjustable current-limiting mechanism, and has provisions to extend the input capacitance for wide testing range.

The PCB file of the project is attached here in this.

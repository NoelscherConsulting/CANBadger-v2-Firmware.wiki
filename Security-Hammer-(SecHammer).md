# Security Hammer
This is an attack that is performed on the Security Access SID (0x27) state machine, and that for the first time, enables entropy and randomness analysis on the seeds provided by an ECU.

This method has been tested on several systems using different protocols and we have found that from 48 different systems that we tested, 45 were vulnerable, including devices from 2018.

In theory, this is how Security Access works:

* Tester requests a seed for a specific Security Access level.
* Server generates a random seed and sends it to the tester. It also calculates and stores the correct reply.
* Tester applies the secret algorithm and key to the seed, and sends back the reply.
* Server compares the received result with the calculated one. 
* If reply matches, tester is granted the Security Access. If it doesn't, a counter for failed attempts is increased. If this counter reaches a specific number of failed attempts (usually 3) the Server will enter a lockdown state for an ammount of time (typically 10 minutes) where no further Security Access challenges can be performed. This mechanism prevents an attacker from bruteforcing.

The above makes sense, but what happens when the coders take the above literally?

Since the lockdown state is only entered when a specific number of wrong attempts has been made, this would imply that if such number has not yet been reached, you should still provide a seed, right?

Let's see how this works:

* Step 1: Tester requests a seed for a specific Security Access level.
* Step 2: Server generates a random seed and sends it to the tester. It also calculates and stores the correct reply.
* Step 3: Repeat Step 1

Since no wrong authentication attempts are registered as the tester never replied to the challenge, new Seeds are being generated and provided (if the device is vulnerable).

This allows to, depending on the protocol and speed, obtaining a high amount of seeds relatively fast. In our benchmarks, we have an average of 35 seeds per second on UDS, 15 seeds per second on KWP2K using TP2.0 and 32 seeds per second on KWP2K over CAN.

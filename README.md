# Smart Thermostat Prototype

## Project Summary

This project is a working prototype of a smart thermostat built on a Raspberry Pi.
It was the culminating artifact for designing and building a small embedded system
around real hardware. The problem it solves is the core job of any thermostat:
read the ambient temperature, compare it against a user-selected setpoint, and drive
heating or cooling indicators accordingly — while giving the user a clear interface
and reporting status back to a central server.

The thermostat manages three states — **off**, **heat**, and **cool** — using a
formal state machine. The current state is shown on a pair of LEDs: in *heat* the
red LED pulses while the room is below the setpoint and holds solid once the target
is reached; in *cool* the blue LED pulses while the room is above the setpoint and
holds solid once it is reached; in *off* both LEDs are dark. Three buttons let the
user cycle the state and raise or lower the setpoint by one degree. A 16x2 LCD shows
the date and time on the top line and alternates the bottom line between the current
temperature and the active state with its setpoint. Every 30 seconds the device
writes a comma-delimited status string (state, current temperature, setpoint) to a
temperature server over the UART serial port.

The repository contains:

- **`Thermostat.py`** — the full thermostat implementation.
- **`Thermostat_StateMachine.pdf`** — the state machine diagram (off / heat / cool and the transitions between them).
- **`Thermostat_Architecture_Report.docx`** — the architecture report comparing hardware/microcontroller platforms.

## What I Did Particularly Well

The strongest part of this project is the separation of concerns. The state machine
(`TemperatureMachine`) owns the thermostat logic and the LED behavior, while a
dedicated `ManagedDisplay` class encapsulates everything about the LCD wiring and
output. Each state has clear `on_enter`/`on_exit` actions, so adding behavior to a
state never means hunting through unrelated code. I also handled concurrency
deliberately: the display runs on its own thread, and because the I2C bus is shared
and not thread-safe, every sensor read is serialized through a lock so the display
thread and the button callbacks can't corrupt each other's reads.

## Where I Could Improve

The biggest opportunity is making the device more robust and configurable. Right now
several values are hard-coded — the default setpoint, the GPIO pin numbers, the serial
port, and the 30-second reporting interval — which would be cleaner pulled into a
configuration file or constants block. I could also add unit tests around the state
transitions and the Fahrenheit conversion by abstracting the hardware behind
interfaces, so the logic could be verified without a physical board. Finally, the
display timing uses counter variables that work but would read more clearly as
time-based scheduling.

## Tools and Resources Added to My Support Network

- The **`python-statemachine`** library, which made the state logic declarative and easy to reason about.
- The **Adafruit CircuitPython ecosystem** (`adafruit_ahtx0`, `adafruit_character_lcd`) and **`gpiozero`**, which I now know how to use for sensors, displays, buttons, and PWM LEDs.
- The Adafruit and Raspberry Pi documentation and the `pyserial` docs for UART communication.

## Transferable Skills

Several skills carry directly into future work. Modeling behavior as an explicit
state machine is a pattern that applies far beyond thermostats — any system with
distinct modes benefits from it. Reading hardware datasheets and mapping physical
wiring to code, working with serial/UART communication, and handling concurrency
safely with threads and locks are all broadly useful. Most transferable of all is
the architectural habit of evaluating trade-offs (cost, power, peripherals, ecosystem)
before committing to a platform, which is the heart of the architecture report.

## Maintainable, Readable, and Adaptable

I kept the code maintainable by organizing it into focused classes with single
responsibilities and by giving every method a clear, documented purpose. Readability
comes from consistent naming, generous comments that explain *why* (not just *what*),
and a documented change history at the top of the file. The design is adaptable
because the display is fully isolated in its own class, new states or transitions can
be added to the state machine without touching the display or serial code, and the
hardware-facing pieces are grouped together so they can be re-pinned or swapped with
minimal changes. A `DEBUG` flag lets me toggle diagnostic output without editing logic,
and the resilience touches — reusing the last good temperature on a transient I2C
error and a clean shutdown on `Ctrl-C` — keep the prototype dependable while it evolves.

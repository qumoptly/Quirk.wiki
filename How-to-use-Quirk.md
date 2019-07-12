Quirk is a drag-and-drop quantum circuit simulator, great for manipulating and exploring small quantum circuits.
Quirk's visual style gives a reasonably intuitive feel of what is happening, state displays update in real time as you change the circuit, and the general experience is fast and interactive.

Using Quirk mostly amounts to dragging gates from the toolboxes, dropping those gates into the circuit, and looking at the state displays inside and to the right of the circuit. A live version of Quirk is available at [algassert.com/quirk](http://algassert.com/quirk), but you can also get the code from [github.com/Strilanc/Quirk](https://github.com/Strilanc/Quirk) and build your own version.


Quirk is free an open source software. The source code is available under a permissive apache license that allows anyone to make and distribute their own modified versions.
For example, someone wanted to simplify Quirk in order to teach high school students, so they forked ["Quirky"](https://github.com/amsqi/Quirky) out of Quirk.
And that's just fantastic.


# The Main Menu

When you open Quirk with an empty circuit, the following overlay is shown:

![quirk main menu](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_menu.png)

This is Quirk's main menu.
It provides links to a tutorial video, the source code, and this manual.
It also includes several example circuits that demonstrate common quantum algorithms, experiments, and circuits.

You can dismiss this overlay by clicking "Edit Circuit", pressing the Escape key, or clicking anywhere outside of the overlay.

# The Circuit Editing Area

Almost all the time you spend in Quirk will be spent staring at the circuit editing area:

![Quirk circuit editing area](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_circuit-editing-area.png)

Along the top and bottom are the toolboxes, which contain a variety of quantum gates.
The middle area is showing the circuit.
Each of the long horizontal lines through this area represents a qubit, and objects placed on these lines represent operations to apply to the qubits, working from left to right.
In the very center of the circuit area there are several state displays showing final state of the quantum system.

# Basic Circuit Editing

Quirk tries to make it easy to edit circuits.
Here are the basic available actions:

- **Saving a Circuit**
    Bookmark the page.
    As you edit the circuit, Quirk actively rewrites the URL in the address bar so that it points at the current circuit.
    You can also save the circuit by using the Export button above the circuit editing area.
    You can export an escaped link, an offline copy of Quirk defaulting to the current circuit, a JSON representation of the current circuit, or a JSON representation of the entire simulator output.
- **Gate Dragging**
    Gates can be added to the circuit by dragging them out of the toolbox and into the circuit.
    Gates can be removed from the circuit by dragging them outside of the circuit area.
- **Adding a Qubit**
    Whenever you are dragging a gate, an extra qubit line will appear at the bottom of the circuit.
    If you drop the gate on this new qubit line, it will become permanently added.
    To add more qubits, keep picking up a gate and dropping it on the new qubit line that appears.
    To reduce the number of qubits, remove all gates from the bottom-most qubit line.
    The maximum number of qubits is 16.
- **Gate Duplicating**
    You can make a copy of a gate in the circuit by holding *shift* before dragging the gate.
- **Gate Deleting**
    You can remove a gate by dragging it out of the circuit, but you can also simply middle-click the gate (which is faster).
- **Column Dragging**
    You can drag entire columns of gates by holding the *control* key before dragging a gate in that column.
- **Column Duplicating**
    You can duplicate entire columns of gates by holding both the *shift* key and the *control* key before dragging a gate in that column.
- **Row Dragging**
    You can drag entire rows of gates by holding the *control* key and then dragging the initial state indicator at the left of a qubit's wire.
- **Change Initial State**
    You can change the initial state of a qubit by clicking on the initial state indicator at the left of the qubit's wire. This will cycle through the six available states: |0⟩, |1⟩, |+⟩, |-⟩, |i⟩, and |-i⟩.
- **Gate Resizing**
    Some gates, such as the arithmetic gates and the QFT gate, are resizable.
    When these gates are in the circuit area there is a "resize" tab at their bottom.
    You can see this tab when hovering over the gate and when dragging the gate.
    Dragging the resize tab up and down will modify the number of qubits the gate applies to.
- **Undo / Redo**
    Edits you have made to the circuit can be reverted by hitting the "Undo" button above the editing area, or by hitting Control+Z.
    If you undo too many times, you can redo edits by hitting the "Redo" button, or by hitting Control+Shift+Z or by hitting Control+Y.
- **Making Controlled Gates**
    In Quirk, controlled gates are made up of two parts: the control part and the gate part.
    To make a controlled gate, you just need a control to be in the same column as that gate.
    The basic "qubit must be on" control is in the leftmost group of the top toolbox.


# Displays

A *display* is an object that you place into a circuit in order to view information about the quantum state at particular places and times.
In the real world, it isn't possible to directly access the quantum state of a physical system in this way.
But Quirk is a simulator, so it doesn't have to play by those rules.

For example, here is a circuit using (from left to right) Bloch sphere displays, an amplitude display, a chance display, and a density matrix display:

![Displays](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_various-displays.png)

A big part of using Quirk effectively amounts to putting the right kind of display in the right place.
In fact, it's often beneficial to perform additional quantum gates purely to make the information shown in the displays more useful.

Here are the four important kinds of displays.

- **Chance Display**

    ![chance display](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_chance-display.png)

    This resizable display shows the probability of computational basis states.
    To be more concrete, if you were planning to measure the qubits covered by a chance display in the computation basis (the Z basis), then the chance display shows the probability of each possible measurement result.

    You can view the exact probability of a state by hovering your cursor over the chance display.
    Visually, the length of each dark green bar is proportional to the probability of one of the states.
    Also, because the relevant probabilities get very small in larger systems and the dark green bar gets too small to see, larger chance displays include a logarithmic indicator (the thin gray line).

- **Bloch Sphere Display**

    ![bloch sphere display](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_bloch-display.png)

    This display shows the [Bloch vector representation](https://en.wikipedia.org/wiki/Bloch_sphere) of a single qubit's state.
    You can view the exact coordinates by hovering over the display, or just look at the pseudo-3d indicator to get a sense of where it is.

- **Amplitude Display**

    The amplitude display is like the chance display, except it shows amplitudes instead of probabilities.
    It tells you the quantum amplitude of each computation basis state of the qubits covered by the display.

    ![amplitude display](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_amp-display.png)

    Each square section in an amplitude display represents one of the amplitudes.
    The radius of the light blue circle is the amplitude's magnitude, and the angle of the black line indicator is the amplitude's phase.
    The height of the dark blue filling is the squared magnitude of the amplitude; its probability.
    Because the global phase of a subsystem is not well defined, Quirk will arbitrary pick one of the amplitudes to use as a phase reference.
    This is indicated by the red "fixed" text on one of the phase indicators.
    Finally, because amplitudes are often very small, there is a light grey circle whose radius is proportional to the logarithm of the magnitude of the amplitude.

    When the qubits covered by the display are entangled with qubits not covered by the display, the amplitude display is not able to show phase information (because there is no well defined phase information in this situation).
    When this occurs, the amplitude display will show red warning text ("incoherent") and not show any phase indicator lines.

    For convenience reasons, Quirk will still show phase information in amplitude displays that are covering measured qubits.
    The information is always equivalent to what the state would have been [if the measurements were deferred](https://en.wikipedia.org/wiki/Deferred_Measurement_Principle).

- **Density Matrix Display**

    The density matrix display is like the amplitude display, except it shows the components of the density matrix of covered qubits instead of the components of the superposition.

    ![density matrix display](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_density-display.png)

    The advantage of the density matrix display over the amplitude display is that it works even if there is entanglement between the covered qubits and other qubits.
    The downside is that it contains significantly more information; it's harder to read.
    As with the amplitude display, the density matrix display shows complex numbers using circles with phase indicators.

There is also a sample display, which shows samples from the probability distribution shown by the chance display.

## Conditioning Displays

An important aspect of using displays effectively is *conditioning* them on other qubits.
For example, suppose you are making a magic state distillation circuit and want to verify that the output is correct *if there are no errors detected*.
You can achieve this goal by placing a display over the output, and placing controls on the error-indicating qubits in the same column.

For example, in the following circuit, we want a T state to be produced on the first qubit when the second and third qubits are off.
If we just put an amplitude display on the first qubit, we aren't able to tell what's going on.
But if we condition on the other two qubits being off, we can see the state we care about.

![control displays example](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_controlled-display.png)

We can also use controlled displays to get insight into entangled states, by seeing how one qubit's state depends on another along various axes:

![epr conditioning](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_controlled-epr-display.png)


# Measurement and Detectors

Quirk has a Measurement Gate, but it also has "detectors".
Although these two things represent the same concept, they have significantly different behavior.

Consider the question: if a qubit is in the |+⟩ and you measure it, what is the new state of the qubit?
The answer to this question depends on whether or not you condition on the measurement result.
If you don't condition on the measurement result, the state of the qubit is described by a 2x2 maximally mixed density matrix.
If you do condition on the result, then half of the time the post-measurement state will be |0⟩ and the other half of the time it will be |1⟩.

![measurement types](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_measurement-types.png)

When you are attempting to explore all the possible outcomes in a structured way, the first type of measurement is more useful.
The simulation will explore all of the measurement results, and then you can use controlled displays to look at the individual cases at your leisure.
The downside of this approach is that the number of measurements you can do is limited, because the simulation cost becomes unreasonable.
Quirk limits the number of measurements of this type by not allowing measured qubits to be unmeasured.

For users who prefer the other type of measurement, Quirk has Detectors in its toolbox.
Detectors perform a collapsing measurement, and show a *CLICK* (or not) depending on the result.
Detectors are more flexible than the normal Measurement Gate (e.g. you can control them, you can use lots and lots of them, and they don't lock down a qubit into a bit).
The downside of using Detectors is that they force the circuit to constantly be re-simulated and also Quirk doesn't have a mechanism to accumulate statistics over time.
If you want to know information such as "how often is this state correct when the measurement result is ON", you have to use the Measurement Gate and a controlled display instead.

# Advanced Techniques

## View the unitary matrix of a circuit via the state channel duality

Quirk happens to lay out amplitude displays in a grid, instead of a long thin column.
A happy coincidence of this layout is that, when applying an operation to one half of a set of EPR pairs, the state display shows the matrix of the operation.
(Or rather, amplitudes that are proportional to the entries of the matrix.)

For example, note how the output display of this circuit is showing the matrix of a Fourier transform:

![qft matrix](https://github.com/Strilanc/Quirk/blob/master/doc/MANUAL_state-channel-duality.png)
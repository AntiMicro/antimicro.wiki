When creating profiles that go beyond simple keyboard key and mouse direction mapping, the use of more advanced slot assignments will be needed. Use of the more advanced slot types allows for macros to be created which can be used for many actions such as a Tap or Hold assignment. This page will attempt to explain the behavior of the more advanced slot types.

### Pause

Release any active slots and insert a timed pause between slots. This can be useful for creating certain actions that need to have a certain time elapsed before it will occur. One simple example would be a left mouse button double click.

    Mouse LB -> Pause 0.25 -> Mouse LB

Any slots placed before the Pause slot will remain active for the currently specified key press time before the slots are actually released. Check out the **Press Time** section for more details.

Note: A **Pause** of 0.00 can be used to force a release of any active slots without inserting a pause in between slots.

### Release

Create a zone of slots that will be activated on a button release. One major use for this kind of slot type is for a Tap or Hold assignment. When multiple release zones are assigned, the times of different slots will be added together to create different timed zones.

In the following example, if a button is held between 0.01 seconds and 0.50 seconds before being released, the R key would be pressed. If a button was held longer than 0.50 seconds before being release then the F key would be pressed.

    Release 0.01 -> R -> Release 0.49 -> F

Any slots activated due to a release slot will remain active for the length of the currently assigned key press time. Please see the **Press Time** section for more information about specifying different press time intervals.

### Hold

### Cycle

### Distance

### Delay

### Press Time

### Mouse Mod
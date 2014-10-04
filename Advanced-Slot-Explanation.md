When creating profiles that go beyond simple keyboard key and mouse direction mapping, the use of more advanced slot assignments will be needed. Use of the more advanced slot types allows for macros to be created which can be used for many actions such as a Tap or Hold assignment. This page will attempt to explain the behavior of the more advanced slot types.

### Pause

Release any active slots and insert a timed pause between slots. This can be useful for certain actions that need to have a certain time elapsed before it will occur. One simple example would be a mouse button double click.

    Mouse LB -> Pause 0.25 -> Mouse LB

Any slots placed before the Pause slot will remain active for the currently specified key press time before the slots are actually released. Check out Press Time for more details.

Note: A **Pause** of 0.00 can be used to force a release of any active slots without inserting a pause in between slots.

### Release

### Hold

### Cycle

### Distance

### Delay

### Press Time

### Mouse Mod
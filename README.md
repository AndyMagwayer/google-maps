# google-maps

Source: [entry page](index.htm).

## Clean up the window resize listener when removing an embedded map

In [index.js](index.js), `initialize()` registers a window resize callback that captures the current `map` object; it does not store the listener handle or remove it. In a future component that mounts and unmounts this example, retain that handle and remove it during teardown. Test with a configured map by mounting, removing, and mounting again, then resize the window once: only the current instance should react. A static single-page preview does not expose this lifecycle issue.

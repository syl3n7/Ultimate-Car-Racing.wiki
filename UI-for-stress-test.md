## UI Prefab

You'll also need a UI panel for the stress test. Create a canvas with a panel containing:
- Slider for bot count
- TextMeshProUGUI label for showing the number of bots
- Start/Stop buttons
- Status text field
- Metrics text display

Make sure to assign these in the Inspector when attaching the ServerStressTest component to your UI canvas.

## Usage

1. Add the UI panel to your game scene but only in development/editor builds
2. Press Ctrl+F12 to toggle the stress test panel
3. Adjust the bot count with the slider
4. Press Start to begin testing with virtual bots
5. The metrics panel will show performance statistics
6. Press Stop to end the test

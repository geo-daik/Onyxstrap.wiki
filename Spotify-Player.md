# Spotify Player

The Spotify player is an in-game overlay: your current track floats over Roblox with skip controls, so you never alt-tab to change songs.

## Using it

1. Turn it on in **Settings → Integrations → Spotify player** (on by default).
2. Launch a game through Onyxstrap.
3. Press the overlay shortcut while the game is focused to show or hide the player — **Right Shift** by default, and you can rebind it in Settings → Integrations (click the shortcut, press any key or combo; the Discord bind Ctrl+Alt+S stays reserved).
4. Drag it anywhere on screen. Use the controls to skip tracks; it follows your Spotify playback live. Shortcut changes apply to your running game within a second.

Track detection uses the Windows media session APIs directly (no Spotify login inside Onyxstrap), so it also works with other media apps' sessions.

## Notes

- Requires the **Spotify desktop app** to be running; the overlay hides itself automatically when nothing is playing.
- The overlay is scoped to the game it was launched with and closes when the session ends.
- Track reading happens on a throttled schedule - it never stutters the game.

## Discord Rich Presence

While playing, the current track can also appear in your Discord status ("Listening to ..."). Toggle it in **Settings → Integrations**, or flip it live in-game with **Ctrl+Alt+S**.

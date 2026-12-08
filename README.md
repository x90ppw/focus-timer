# Focus Timer

A single-file Pomodoro-style focus timer. No build step, no dependencies — just open `index.html` in a browser.

## Features

- Focus / short break / long break modes (25 / 5 / 15 minutes by default)
- Automatic mode switching: after every 4 focus sessions, the break becomes a long break
- Adjustable durations, saved in `localStorage`
- Progress bar, session counter, and a chime (WebAudio) when a session ends
- Live countdown in the browser tab title

## Usage

Open `index.html` in any modern browser, pick a mode, and press **Start**.

- **Start / Pause** toggles the countdown.
- **Reset** restores the current mode to its full duration.
- Change the minute values at the bottom to customize session lengths; they persist across reloads.

## License

MIT

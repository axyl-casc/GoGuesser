# GoGuesser

This is a small Node.js app for playing through Go problems with real-time voting and chat.

## Quick Check

```bash
npm install
npm test
npm start
```

`npm test` runs the test suite. `npm start` serves the demo at `http://localhost:3000`; open it and choose a username. Set `SESSION_SECRET` in the environment for production; the default is only suitable for local use.

Messages in the chat are rate limited to **one per second** per user. Each message can contain at most **256 characters**.

Vote counts are broadcast every 100 ms so the A/B/C buttons update
continuously without needing to press an update button.

## Voting (A,B,C order may change)

Each problem lets you choose between answers **A**, **B** and **C**:

- **A** – the move recommended by AI as the best play.
- **B** – a stronger move, though not the top AI choice.
- **C** – a mistake or clearly suboptimal move.

Click a button to vote. You can change your vote while the timer is running.

## SGF Puzzles

Problem files are loaded from the current month's numbered folder inside `sgf`, using the server's local date: `sgf/1` for January through `sgf/12` for December. Add `.sgf` files to the corresponding month folder to use your own puzzles. Sabaki has been the least buggy SGF editor in our experience.

The app shuffles that month's files and uses each one once before repeating. Each round has a 30-second play timer followed by a 15-second answer reveal before the next puzzle is selected. When the month changes, the next selection uses the new month's folder. If that folder is missing or empty, no new puzzle is selected.

Each round also picks a random board orientation (0°, 90°, 180°, or 270°). Stones, setup positions, and A/B/C labels rotate together before the problem is displayed. Everyone shares the same orientation for that round, including players who join or reconnect partway through. The answer and scoring stay the same.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Third-party Licenses

The in-browser Go board comes from [WGo.js](http://wgo.waltheri.net/) and is
released under the MIT license.

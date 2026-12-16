# Running the app

Start the game locally, drive it as a Player would, and control the time, the Price source and the store.
Read the routes from the code: the game's from the router in `crates/web`, the test controls' from `crates/test-controls`.

## Launch

`PORT=<port> DATABASE_PATH=<file> mise run launch` builds the SPA and `server` with the test controls and starts it on an empty SQLite file, migrations included.
It never exits, so start it in the background.

- **Ready signal:** the server logs `listening on <address>`; `GET /health` then answers 200.
- **Right build:** `curl -s localhost:<port>/health` reports `"testControls": true`, and its `build` equals `git rev-parse HEAD` of the launched tree.
- **Two instances side by side:** give each its own `PORT` and `DATABASE_PATH`; `PORT=0` picks a free port, read from the log line.
- **Teardown:** stop the process by its PID, then delete the database file.

## Drive

- **HTTP API:** `curl` with a cookie jar (`-c jar -b jar`).
  The first request issues the identity cookie; every later request of the same Player sends the same jar, and a new Player is a new jar.
- **SSE stream:** `curl -N -b jar` on the stream route; the first event is the snapshot.
- **Web UI:** a Playwright browser session against `http://localhost:<port>/`, finding elements by role and accessible name.

## Control

Time, price and the store change only through the five `test-controls` commands:

1. Send a price.
2. Lose the connection to the Price source, or restore it.
3. Advance the clock.
4. Set the clock to a time.
5. Make the store fail: nothing, every save of resolutions, or every read and write.

The server starts with the Price source disconnected, so the price is Price delayed and there is no price.
A sent price alone does not lift Price delayed: restore the connection first, `POST /test-controls/connection` with `{"connected": true}`, then send the price.

The clock stands still until a command moves it, and a Guess resolves only on a received price.

## Observe

Read Score, Outcome and the Open guess through the HTTP API and the SSE stream, never from the SQLite file.

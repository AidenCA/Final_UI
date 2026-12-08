# Zombie Simulation Browser Setup

## New files

Create both files in the project root, beside `main.py`.

### `browser_setup.py`

```python
"""Serve the setup form and the latest HTML player on this computer."""

from __future__ import annotations

import json
import secrets
import threading
import traceback
import webbrowser
from http import HTTPStatus
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from urllib.parse import parse_qs

from config import simulation_config as cfg

SETUP_TEMPLATE = Path(__file__).with_name("setup.html")


class BrowserRunError(RuntimeError):
    """An error message suitable for showing on the setup page."""


def parse_settings(
    humans: str, zombies: str, max_battles: str, seed: str
) -> tuple[int, int, int | None, int | None]:
    def whole_number(raw: str, label: str) -> int:
        try:
            return int(raw)
        except ValueError:
            raise ValueError(f"{label} must be a whole number.") from None

    human_count = whole_number(humans, "Starting humans")
    zombie_count = whole_number(zombies, "Starting zombies")
    if human_count < 1 or zombie_count < 1:
        raise ValueError("Enter at least one human and one zombie.")
    if human_count + zombie_count > cfg.MAX_AGENTS:
        raise ValueError(f"The total cannot exceed {cfg.MAX_AGENTS:,} agents.")

    rounds = whole_number(max_battles, "Max battles") if max_battles.strip() else None
    if rounds is not None and not 1 <= rounds <= cfg.MAX_ROUNDS:
        raise ValueError(f"Max battles must be between 1 and {cfg.MAX_ROUNDS:,}.")
    random_seed = whole_number(seed, "Random seed") if seed.strip() else None
    return human_count, zombie_count, rounds, random_seed


def setup_page() -> bytes:
    return (
        SETUP_TEMPLATE.read_text(encoding="utf-8")
        .replace("__DEFAULT_ROUNDS__", f"{cfg.MAX_ROUNDS:,}")
        .replace("__AGENT_LIMIT__", f"{cfg.MAX_AGENTS:,}")
        .replace("__AGENT_LIMIT_NUMBER__", str(cfg.MAX_AGENTS))
        .encode("utf-8")
    )


def make_handler(run_simulation, session_path: str, page: bytes):
    player_path = session_path + "player"
    run_path = session_path + "run"
    run_lock = threading.Lock()
    latest_player: Path | None = None

    class SetupHandler(BaseHTTPRequestHandler):
        def log_message(self, _format, *_args):
            # The startup message already gives the local URL.
            pass

        def _local_host(self) -> bool:
            return self.headers.get("Host") == f"127.0.0.1:{self.server.server_port}"

        def _send(self, status: HTTPStatus, body: bytes, content_type: str) -> None:
            self.send_response(status)
            self.send_header("Content-Type", content_type)
            self.send_header("Content-Length", str(len(body)))
            self.send_header("Cache-Control", "no-store")
            self.send_header("Referrer-Policy", "no-referrer")
            self.send_header("X-Content-Type-Options", "nosniff")
            self.end_headers()
            self.wfile.write(body)

        def _json(self, status: HTTPStatus, **values: str) -> None:
            self._send(status, json.dumps(values).encode("utf-8"), "application/json")

        def do_GET(self) -> None:
            if not self._local_host():
                self.send_error(HTTPStatus.FORBIDDEN)
                return
            if self.path in (session_path, session_path + "?player=unavailable"):
                self._send(HTTPStatus.OK, page, "text/html; charset=utf-8")
                return
            player = latest_player
            if self.path == player_path:
                if player is not None:
                    try:
                        contents = player.read_bytes()
                    except OSError:
                        pass
                    else:
                        self._send(HTTPStatus.OK, contents, "text/html; charset=utf-8")
                        return
                self.send_response(HTTPStatus.SEE_OTHER)
                self.send_header("Location", session_path + "?player=unavailable")
                self.send_header("Content-Length", "0")
                self.end_headers()
                return
            self.send_error(HTTPStatus.NOT_FOUND)

        def do_POST(self) -> None:
            nonlocal latest_player
            origin = self.headers.get("Origin")
            if not self._local_host() or origin not in (None, f"http://{self.headers['Host']}"):
                self.send_error(HTTPStatus.FORBIDDEN)
                return
            if self.path != run_path:
                self.send_error(HTTPStatus.NOT_FOUND)
                return
            try:
                size = int(self.headers.get("Content-Length", "0"))
                if not 0 < size <= 4096:
                    raise ValueError("Invalid setup request.")
                form = parse_qs(self.rfile.read(size).decode("utf-8"), max_num_fields=4)
                settings = parse_settings(
                    *(form.get(name, [""])[0] for name in ("humans", "zombies", "max_battles", "seed"))
                )
            except ValueError as exc:
                self._json(HTTPStatus.BAD_REQUEST, error=str(exc))
                return

            if not run_lock.acquire(blocking=False):
                self._json(HTTPStatus.CONFLICT, error="A simulation is already running.")
                return
            try:
                latest_player = run_simulation(settings)
            except BrowserRunError as exc:
                self._json(HTTPStatus.INTERNAL_SERVER_ERROR, error=str(exc))
            except Exception:
                traceback.print_exc()
                self._json(
                    HTTPStatus.INTERNAL_SERVER_ERROR,
                    error="The simulation stopped. Check the launch window for details.",
                )
            else:
                self._json(HTTPStatus.OK, player=player_path)
            finally:
                run_lock.release()

    return SetupHandler


def serve_setup(run_simulation) -> None:
    session_path = f"/{secrets.token_urlsafe(24)}/"
    handler = make_handler(run_simulation, session_path, setup_page())
    with ThreadingHTTPServer(("127.0.0.1", 0), handler) as server:
        url = f"http://127.0.0.1:{server.server_port}{session_path}"
        print(f"Setup page: {url}", flush=True)
        print("Leave this window open while using the simulation.", flush=True)
        try:
            webbrowser.open(url)
        except (OSError, webbrowser.Error):
            pass  # The printed URL can also be opened manually.
        try:
            server.serve_forever()
        except KeyboardInterrupt:
            pass
```

### `setup.html`

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Zombie Simulation · Setup</title>
<style>
  :root {
    color-scheme: dark;
    font-family: system-ui, sans-serif;
    background: #101319;
    color: #edf0f6;
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    display: grid;
    place-items: center;
    padding: 32px 16px;
    background: radial-gradient(ellipse at 50% 0%, #252340, transparent 55%);
  }
  main { width: min(100%, 600px); }
  h1 {
    margin: 0 0 9px;
    font-size: clamp(2rem, 6vw, 3rem);
    line-height: 1.06;
    letter-spacing: -.045em;
  }
  header { margin-bottom: 26px; }
  header p, .hint { color: #b7bfce; margin: 0; }
  form {
    background: #191e29;
    border: 1px solid #394154;
    border-radius: 20px;
    padding: clamp(18px, 5vw, 30px);
    box-shadow: 0 18px 48px #0004;
  }
  .limits {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px 16px;
    margin: 0 0 24px;
    padding: 16px;
    background: #11151e;
    border-radius: 12px;
  }
  .limits h2 { grid-column: 1 / -1; margin: 0; font-size: 1rem; }
  .limits p { margin: 0; color: #b7bfce; font-size: .875rem; line-height: 1.5; }
  .limits strong { display: block; color: #edf0f6; font-size: 1rem; }
  .fields { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 22px 16px; }
  label { display: block; font-weight: 650; margin-bottom: 8px; }
  .humans { color: #a8cbff; }
  .zombies { color: #a6efc7; }
  input {
    width: 100%;
    color: #edf0f6;
    background: #11151e;
    border: 1px solid #535f75;
    border-radius: 9px;
    font: inherit;
    padding: 11px 12px;
  }
  input::placeholder { color: #a2adc1; }
  .hint { font-size: .85rem; margin-top: 8px; }
  output { display: block; color: #b7bfce; margin-top: 18px; font-variant-numeric: tabular-nums; }
  output[data-over-limit="true"] { color: #ffb5b5; }
  button {
    min-height: 46px;
    width: 100%;
    margin-top: 26px;
    border: 0;
    border-radius: 9px;
    background: #a6efc7;
    color: #111e17;
    font: inherit;
    font-weight: 750;
    cursor: pointer;
  }
  button:disabled { opacity: .65; cursor: wait; }
  :focus-visible { outline: 3px solid #c7bdff; outline-offset: 3px; }
  #status { margin: 12px 0 0; color: #cad1df; }
  #error {
    margin-top: 12px;
    padding: 12px 14px;
    border: 1px solid #b86c76;
    border-radius: 9px;
    background: #3b242c;
    color: #ffd4d7;
    line-height: 1.45;
  }
  @media (max-width: 420px) { .fields, .limits { grid-template-columns: 1fr; } }
</style>
</head>
<body>
<main>
  <header>
    <h1>Zombie Simulation</h1>
    <p>Set up a run. The visual simulation opens in this tab when it finishes.</p>
  </header>
  <form id="setup" method="post" action="run" novalidate>
    <section class="limits" aria-labelledby="limits-title">
      <h2 id="limits-title">Run limits</h2>
      <p id="agent-limit"><strong>Up to __AGENT_LIMIT__ agents</strong>Humans and zombies combined. Start with at least one on each side.</p>
      <p id="battle-limit"><strong>1 to __DEFAULT_ROUNDS__ battles</strong>Each battle is one round. Leave blank to use the maximum.</p>
    </section>
    <div class="fields">
      <div>
        <label class="humans" for="humans">Starting humans</label>
        <input id="humans" name="humans" inputmode="numeric" value="40" aria-describedby="agent-limit" required>
      </div>
      <div>
        <label class="zombies" for="zombies">Starting zombies</label>
        <input id="zombies" name="zombies" inputmode="numeric" value="40" aria-describedby="agent-limit" required>
      </div>
      <div>
        <label for="max-battles">Max battles</label>
        <input id="max-battles" name="max_battles" inputmode="numeric"
               placeholder="__DEFAULT_ROUNDS__" aria-describedby="battle-limit">
      </div>
      <div>
        <label for="seed">Random seed</label>
        <input id="seed" name="seed" placeholder="Optional"
               aria-describedby="seed-hint">
        <p class="hint" id="seed-hint">Reuse a seed to repeat a run.</p>
      </div>
    </div>
    <output id="agent-total" for="humans zombies" data-limit="__AGENT_LIMIT_NUMBER__">
      80 / __AGENT_LIMIT__ agents
    </output>
    <button type="submit">Start simulation</button>
    <p id="status" role="status" hidden></p>
    <div id="error" role="alert" hidden></div>
  </form>
</main>
<script>
const form = document.querySelector("#setup");
const button = form.querySelector("button");
const status = document.querySelector("#status");
const error = document.querySelector("#error");
const total = document.querySelector("#agent-total");
const agentLimit = Number(total.dataset.limit);
const formatNumber = new Intl.NumberFormat();

function updateTotal() {
  const counts = ["humans", "zombies"].map((name) => {
    const value = form.elements[name].value.trim();
    return /^[0-9]+$/.test(value) ? Number(value) : NaN;
  });
  const sum = counts[0] + counts[1];
  const count = Number.isSafeInteger(sum) ? formatNumber.format(sum) : "—";
  total.dataset.overLimit = String(sum > agentLimit);
  total.textContent = count + " / " + formatNumber.format(agentLimit) + " agents";
}

function showError(message) {
  error.hidden = false;
  error.textContent = message;
}

form.elements.humans.addEventListener("input", updateTotal);
form.elements.zombies.addEventListener("input", updateTotal);
updateTotal();

if (new URLSearchParams(window.location.search).get("player") === "unavailable") {
  showError("The visual simulation could not be opened. Start another run to create it again.");
}

window.addEventListener("pageshow", (event) => {
  if (event.persisted) {
    button.disabled = false;
    status.hidden = true;
    updateTotal();
  }
});

form.addEventListener("submit", async (event) => {
  event.preventDefault();
  button.disabled = true;
  error.hidden = true;
  status.hidden = false;
  status.textContent = "Running the simulation…";

  try {
    const response = await fetch(form.action, {
      method: "POST",
      body: new URLSearchParams(new FormData(form)),
    });
    const result = await response.json();
    if (response.ok && result.player) {
      window.location.assign(result.player);
      return;
    }
    showError(result.error || "The simulation could not start.");
  } catch {
    showError("Could not reach the launcher. Check that its window is still open.");
  }
  status.hidden = true;
  button.disabled = false;
});
</script>
</body>
</html>
```

## Changes to existing files

Each code block replaces only the indicated lines in the original team checkout. The edits for each file are listed from bottom to top so earlier line numbers still match after you paste. If your line numbers differ, match the surrounding code instead.

### `main.py`

Open the browser by default and pass its settings and errors to and from the existing simulation. Use `--gui` for the desktop GUI or `--menu` for the terminal menu.

Replace original lines **644–648** with this block.

```python
    try_bootstrap(config)

    if args.gui:
        try:
            import gui
```

Replace original lines **617–622** with this block.

```python
# Main loop
# --------------------------------------------------------------------------- #
def open_browser_setup(startup_args: argparse.Namespace) -> int:
    def run_from_browser(settings) -> Path:
        args = argparse.Namespace(**vars(startup_args))
        args.run, args.mode, args.headless = True, "html", False
        args.humans, args.zombies, args.max_rounds, args.seed = settings
        players = []
        try:
            config_path = ensure_config_file()
            config = load_db_config()
        except OSError as exc:
            raise BrowserRunError("Could not read the PostgreSQL settings.") from exc
        try:
            ok = handle_simulation(config, args, on_player_ready=players.append)
        except psycopg.Error as exc:
            if (
                exc.sqlstate in {"28000", "28P01"}
                or "password authentication failed" in str(exc).lower()
            ):
                raise BrowserRunError(
                    f"PostgreSQL rejected the login. Check the username and password in {config_path}."
                ) from exc
            if exc.sqlstate == "42501":
                raise BrowserRunError(
                    "The PostgreSQL account needs permission to use the simulation database."
                ) from exc
            raise BrowserRunError(
                f"PostgreSQL could not complete the run. Check that it is running and review {config_path}."
            ) from exc
        except VisualSaveError as exc:
            raise BrowserRunError(f"Could not save the visual simulation. {exc}") from exc
        except OSError as exc:
            raise BrowserRunError(
                f"The simulation stopped before opening the player. {exc.strerror or str(exc)}"
            ) from exc
        if not ok:
            raise BrowserRunError("Could not start the simulation. Review the settings and retry.")
        if not players:
            raise BrowserRunError("This run did not produce a visual simulation.")
        return players[0]

    try:
        serve_setup(run_from_browser)
    except OSError as exc:
        print(f"Could not start browser setup: {exc}")
        return 1
    return 0


def main(argv: list[str] | None = None) -> int:
    args = build_arg_parser().parse_args(argv)
    if not (args.run or args.menu or args.gui):
        return open_browser_setup(args)
    ensure_config_file()
    print_banner()
```

Replace original lines **601–608** with this block.

```python
            if html_visualizer.frames:
                print(f"HTML visualisation: {html_visualizer.path}")
                player_path = html_visualizer.path.resolve()
                if on_player_ready is not None:
                    on_player_ready(player_path)
                else:
                    try:
                        webbrowser.open(player_path.as_uri())
                    except Exception:
                        print("Open the file manually in a browser to watch the run.")
            else:
                print("No HTML player: the run produced no frames.")
```

Replace original lines **577–580** with this block.

```python
            map_bounds=map_bounds,
            max_sectors=run_max_sectors,
            max_rounds=max_rounds,
        )
        # Let worker start-up overlap with the insert instead of delaying the
```

Replace original lines **512–519** with this block.

```python
        if not db.try_run_lock():
            print()
            if browser_run:
                raise BrowserRunError("Another simulation is using the database. Try again after it finishes.")
            print("Another simulation is already using this database.")
            print("Stop it before starting a new run.")
            return False
        if browser_run:
            _, missing = check_database(config, raise_errors=True)
            if missing:
                raise BrowserRunError("The database tables are incomplete. Check the simulation's PostgreSQL setup.")
        elif not try_bootstrap(config):
            return False
        # The prompt ran before the lock, so another process may have changed
```

Replace original lines **473–476** with this block.

```python
    event_shards = args.event_shards if args is not None else None
    accel = getattr(args, "accel", None)
    max_rounds = getattr(args, "max_rounds", None)
    map_bounds = map_bounds_for(total)
    run_max_sectors = max_sectors_for(total)
```

Replace original lines **434–437** with this block.

```python
        )
    total = humans + zombies
    if total > cfg.MAX_AGENTS and browser_run:
        raise BrowserRunError(f"The run needs {total:,} agents, including champions. The limit is {cfg.MAX_AGENTS:,}.")
    if total == 0:
        print("Nothing to simulate - at least one agent is required.")
```

Replace original lines **371–378** with this block.

```python
    report_cb=None,
    champion_counts: dict[str, int] | None = None,
    *,
    on_player_ready=None,
) -> bool:
    # The database must exist before DBManager.connect(); the rest of the DDL
    # runs after the run lock is held so a second starter cannot race it.
    browser_run = on_player_ready is not None
    if browser_run:
        ensure_database(config, raise_errors=True)
    elif not ensure_database(config):
        return False
```

Replace original lines **213–216** with this block.

```python
        return True, schema.bootstrap(config)
    except psycopg.Error as exc:
        if raise_errors:
            raise
        _print_db_error(exc)
        return False, None
```

Replace original lines **204–208** with this block.

```python


def check_database(config: dict, *, raise_errors: bool = False) -> tuple[bool, str | None]:
    """Test a login: ``(connection works, missing-schema message)``.
```

Replace original lines **194–202** with this block.

```python


def ensure_database(config: dict, *, raise_errors: bool = False) -> bool:
    """Create the configured database if needed; print a friendly error."""
    try:
        schema.ensure_database(config)
    except psycopg.Error as exc:
        if raise_errors:
            raise
        _print_db_error(exc)
        return False
```

Replace original lines **43–58** with this block.

```python
        prog="main.py",
        description="Zombie simulation (Python + PostgreSQL).",
        epilog="Run without arguments for browser setup; --gui for the desktop GUI.",
    )
    entry_point = parser.add_mutually_exclusive_group()
    entry_point.add_argument(
        "--run",
        action="store_true",
        help="start a simulation immediately instead of showing the GUI",
    )
    entry_point.add_argument(
        "--menu",
        action="store_true",
        help="show the terminal menu instead of the GUI",
    )
    entry_point.add_argument("--gui", action="store_true", help="open the desktop GUI")
    parser.add_argument("--humans", type=int, default=40,
                        help="humans to spawn (--run)")
```

Replace original lines **31–35** with this block.

```python
from src.spawner import generate_spawns, promote_champions
from utils.sectoring import map_bounds_for, max_sectors_for
from vis.html_vis import HtmlVisualizer, VisualSaveError

PROJECT_ROOT = Path(__file__).resolve().parent
```

Replace original lines **16–19** with this block.

```python
import psycopg

from browser_setup import BrowserRunError, serve_setup

from config.db_config import (
    CONFIG_PATH,
```

### `config/simulation_config.py`

Calculate the tick budget from the selected round limit.

Replace original lines **118–125** with this block.

```python
# Derived so raising MAX_ROUNDS also raises the tick budget. A round advances
# world time by at most min(SECTOR_REFRESH_TICKS, MAX_ITERATIONS_PER_SECTOR).
def _tick_budget(refresh_ticks: int, *, max_rounds: int | None = None) -> int:
    """Whole-run tick cap; a zero refresh still advances one tick per round."""
    visit_ticks = max(1, min(refresh_ticks, MAX_ITERATIONS_PER_SECTOR))
    rounds = MAX_ROUNDS if max_rounds is None else max_rounds
    return rounds * visit_ticks
```

Replace original lines **3–6** with this block.

```python
Everything here can be edited without touching the simulation code.
"""

from __future__ import annotations

# --------------------------------------------------------------------------- #
```

### `src/simulation.py`

Apply the selected limit to the run and fall back to one worker if the parallel pool fails before a round starts.

Replace original lines **544–551** with this block.

```python
        return self._backend_used

    def _disable_pool(self, exc: BaseException, *, during_startup: bool = False) -> None:
        action = "continuing single-threaded" if during_startup else "stopping this run"
        print(
            f"  [parallel] worker pool failed "
            f"({type(exc).__name__}: {exc}); {action}"
        )
        if self._pool is not None:
```

Replace original lines **442–446** with this block.

```python
        self._decide_parallel(sector_count)
        if self._pool is not None:
            try:
                self._pool.warm(self.db.config)
            except POOL_FAILURES as exc:
                self._disable_pool(exc, during_startup=True)

    def close(self) -> None:
```

Replace original lines **342–350** with this block.

```python
                        break
            else:
                if self.requested_max_rounds is not None and round_index >= max_rounds:
                    stop_reason = "round limit"
                elif world_ticks >= max_total_ticks:
                    stop_reason = "tick budget"
            completed = True
        finally:
```

Replace original lines **229–233** with this block.

```python

        try:
            if self._pool is not None:
                try:
                    self._pool.finish_warm()
                except POOL_FAILURES as exc:
                    self._disable_pool(exc, during_startup=True)
            while round_index < max_rounds and world_ticks < max_total_ticks:
                if self._cached_rows is not None:
                    rows = self._cached_rows
```

Replace original lines **223–226** with this block.

```python
        world_ticks = 0
        round_index = 0
        max_rounds = cfg.MAX_ROUNDS
        max_total_ticks = cfg.MAX_TOTAL_TICKS
        if self.requested_max_rounds is not None:
            max_rounds = self.requested_max_rounds
            max_total_ticks = cfg._tick_budget(
                cfg.SECTOR_REFRESH_TICKS, max_rounds=max_rounds
            )
        stop_reason = "round limit"
        initial_counts: tuple[int, int] | None = None
```

Replace original lines **181–184** with this block.

```python
        self.map_bounds = map_bounds
        self.max_sectors = max_sectors
        self.requested_max_rounds = max_rounds

        # ``None`` means "use the config / auto-detect".
```

Replace original lines **173–177** with this block.

```python
        map_bounds: tuple[float, float, float, float] | None = None,
        max_sectors: int | None = None,
        max_rounds: int | None = None,
    ):
        if max_rounds is not None and max_rounds < 1:
            raise ValueError("Max battles must be at least 1.")
        self.db = db
        self.rng = rng or random.Random()
```

### `runtime/sector_pool.py`

Let the simulation finish warming up workers before submitting a round.

Replace original lines **99–103** with this block.

```python
        if self._pool is None:
            raise RuntimeError("SectorPool.map() called on an inactive pool")
        self.finish_warm()
        return list(self._pool.map(simulate_sector_task, tasks))
```

Replace original lines **85–89** with this block.

```python
            self._warm.append(self._pool.submit(warm_worker, db_config))

    def finish_warm(self) -> None:
        """Wait for the warm-up tasks; propagate only pool-level failures."""
        futures, self._warm = self._warm, []
```

### `vis/html_vis.py`

Report a save error only when writing the player fails.

Replace original lines **679–684** with this block.

```python
            .replace("__FRAMES__", json.dumps(self.frames, separators=(",", ":")))
        )
        try:
            self.path.parent.mkdir(parents=True, exist_ok=True)
            self.path.write_text(html, encoding="utf-8")
        except OSError as exc:
            raise VisualSaveError(f"{self.path.name}: {exc.strerror or str(exc)}") from exc
        # Write first, then prune: a failed write must not leave zero players.
        # An aborted run passes prune=False so the last complete player stays.
```

Replace original lines **589–592** with this block.

```python


class VisualSaveError(OSError):
    """The HTML player could not be written."""


class HtmlVisualizer:
    """Collects frames and writes a standalone HTML player at the end."""
```

### `tests/test_main.py`

Keep the desktop GUI test pointed at the new `--gui` flag.

Replace original lines **162–166** with this block.

```python
                patch.object(gui, "run_gui", return_value=7)
            )
            self.assertEqual(main.main(["--gui"]), 7)

        run_gui.assert_called_once()
```

Replace original lines **151–155** with this block.

```python
        exit_mock.assert_called_once()

    def test_gui_flag_hands_over_to_the_desktop_gui(self):
        import gui
```

### `README.md`

Document the browser default and available launch flags.

Replace original lines **766–770** with this block.

```markdown
| Flag | Meaning |
| --- | --- |
| `--menu` | open the terminal menu |
| `--gui` | open the desktop GUI |
| `--run` | skip the GUI/menu, start immediately |
| `--humans`, `--zombies`, `--seed` | population and seed for `--run` |
```

Replace original lines **753–757** with this block.

```markdown
### Command line

Browser setup is the default. The same run can
be started directly — handy for benchmarks and for reproducing a run:
```

Replace original lines **79–89** with this block.

```markdown
## Using it

Running `python main.py` opens the browser setup page. Enter the starting
counts, the optional seed, and a battle limit from 1 to 400. The page shows
the combined agent limit and any run errors. The visual player opens in
the same tab.

Use `python main.py --gui` to open the desktop GUI. Its form has the same inputs and defaults as the terminal menu, grouped into
**Previous run**, **Population** and **Output** sections: humans (40), zombies
(40), HTML or headless, an optional seed, and a checkbox to carry the previous
```

## Run it

From the project root, use the same Python environment and database configuration you use for the simulator.

```bash
python3 main.py
```

The setup should open in your browser. Enter the human and zombie counts and click **Start simulation**. The player loads in the same tab.

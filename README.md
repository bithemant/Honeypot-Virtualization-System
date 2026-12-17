# Honeypot Virtualization System

A web-based honeypot simulation: a fake Linux server in the browser. Visitors get a virtual shell, explore a virtual file system, and hunt for hidden CTF flags — while every command they type is logged and watched live from an admin dashboard.

This is a safe, self-contained simulation for learning and CTF practice. No real system is exposed.

## What it does

Open the app and you land on a login page. Once in, you get a terminal connected to a virtual shell that pretends to be an Ubuntu server. You can move around the file system, read files, and run commands. Ten flags are hidden in the virtual file system — find one with `cat` and it is captured automatically, or submit it with the `submit` command. Your score is tracked live.

An admin dashboard shows every connected session, a live feed of all commands typed, and the scoreboard. From the dashboard the admin can kick or ban a session, send a message to a user, run a command on a user's terminal, rename a user, and unban IPs.

## How it works

1. Flask serves the frontend from `frontend/` — `/` returns `login.html`, and any other path serves its static file.
2. When a terminal connects over SocketIO, the server creates a fresh `VirtualShell()` just for that session and stores it in a `sessions` dict keyed by session id, together with the visitor's IP and alias — so every player gets their own separate shell and file system.
3. Every command arrives as a `command` event. The server logs it first — timestamp, IP, session id, command and working directory — then runs it through that session's shell. The result goes back as a `response` event with the output and the next prompt, and the log entry is broadcast to the admin dashboard as `new_log`.
4. Finding a flag fires a `flag_found` event back to the player (points, total score, time taken) and a `score_update` to the admin. A message to the admin (`msg` command) travels as a `user_message` event; `exit` disconnects the session.
5. The admin dashboard reads three endpoints — `GET /api/logs` (the full command feed), `GET /api/flags` (metadata for all 10 flags — file path, points and difficulty, cheapest first, plus the 440-point max — but never the flag values themselves, so the answers can't be read without playing) and `GET /api/scores` (every active session's score and flags found, highest first) — and sends actions back over SocketIO as `admin_action` events: kick, ban, message, run a command on a player's terminal, rename, unban.
6. Banned IPs are refused at connect time with a `server_force_disconnect` ("YOU HAVE BEEN BANNED"). On localhost, each connection gets a random fake `10.0.0.x` address so banning can be tested with several "users" from one machine.

## Features

- Virtual shell with an in-memory Linux-like file system (`/home/user`, `/etc`, `/var/log`, `/root`, `/tmp`, …)
- Shell commands: `ls`, `cd`, `pwd`, `cat`, `echo`, `mkdir`, `rm`, `touch`, `sudo`, `clear`, `exit`, `whoami`, `id`, `uname`, `hostname`, `date`, `uptime`, `history`, `ifconfig`, `ip`, `netstat`, `ps`, `scan`, `trace`, `decrypt`, `msg`, `submit`, `score`, `w`, `who`, `help` (see [Shell commands](#shell-commands))
- CTF mode: 10 hidden flags worth 440 points in total, from Easy (10 pts) to Expert (100 pts)
- Automatic flag capture when a flag file is read with `cat`, plus manual `submit`
- Live scoreboard with per-player score and flags found
- Admin dashboard: live sessions, command log feed, scores, kick/ban/message/execute/rename/unban
- Every command is logged with timestamp, IP address, session id and working directory (`GET /api/logs`)
- REST endpoints for the admin view: `/api/logs`, `/api/flags`, `/api/scores`
- Real-time terminal over WebSockets (Flask-SocketIO), one separate shell per connected session
- Login page as the entry point, with separate admin pages (`admin.html`, `admin-login.html`)

## Tech stack

- Python, Flask — web server and API
- Flask-SocketIO — real-time terminal
- Flask-CORS
- eventlet — async server
- HTML, CSS, JavaScript — frontend terminal and admin dashboard

## How to run

You need Python 3.

```bash
cd backend
pip install -r requirements.txt
python app.py
```

For any deployment outside your own machine, set a secret key first — the built-in default is for local development only:

```bash
SECRET_KEY=<a-long-random-value> python app.py
```

Then open http://127.0.0.1:5000/ in your browser. The login page is the entry point; the terminal opens after you enter the app.

To try the CTF, open the terminal and explore — for example:

```bash
ls -a
cat user.txt
score
```

The full flag list and hints are in `CTF_FLAGS_GUIDE.txt`.

## Try it

Once the terminal opens, you start in `/home/user`. The first flag is in plain sight:

```bash
ls
cat user.txt
```

Reading a flag file with `cat` captures it automatically — that's 10 points. Check your total with `score`.

Most flags hide in dotfiles — files plain `ls` doesn't show. List them with `ls -a`:

```bash
ls -a
cat .bash_history
```

That's the second flag (15 points). Hidden files and folders are the running theme: `.htaccess`, `.classified`, `.cache_key`, `.backdoor` and the `.ssh` folder all hide flags. If you'd rather type a flag in by hand, use `submit FLAG{...}`. The full list, points and hints live in `CTF_FLAGS_GUIDE.txt` if you get stuck.

## Shell commands

Type `help` in the terminal for the built-in list. Everything runs against your session's in-memory file system — nothing touches the host machine — and an unknown command answers `<command>: command not found`.

| Group | Commands | Notes |
|---|---|---|
| Files | `ls`, `cd`, `pwd`, `cat`, `echo`, `mkdir`, `rm`, `touch` | `ls -a` shows dotfiles, `ls -l` shows the long listing, and `ls <dir>` lists another directory. `cd` with no argument does nothing (it does not go home, unlike a real shell). `mkdir`, `rm` and `touch` each take one path; `echo` prints its arguments back. |
| Identity & system | `whoami`, `id`, `uname`, `hostname`, `date`, `uptime`, `history`, `w`, `who` | `uname -a` prints the full fake kernel line; plain `uname` prints `Linux`. `history` is numbered and includes the `history` command itself. `w` and `who` do the same thing. |
| Network (simulated) | `ifconfig`, `ip`, `netstat`, `scan`, `trace`, `ps` | `ip` is an alias for `ifconfig`. `scan [target]` prints fake nmap-style output (default target `192.168.1.1`, a random 2–5 of the six canned ports shown open); `trace [target]` prints a fake traceroute (default `target-server.com`). `ps aux` (or `ps -aux`) switches to the detailed process listing. No real network traffic is sent. |
| CTF & session | `submit`, `score`, `msg`, `decrypt`, `sudo`, `clear`, `exit` | `submit FLAG{...}` submits a flag by hand and rejects duplicates and invalid flags; `score` shows points, flags captured and elapsed time. `msg <text>` sends a message to the admin. `decrypt` plays a canned decryption sequence. `sudo <command>` simply runs the command — there is no password prompt. |

## Admin dashboard

Open http://127.0.0.1:5000/admin.html while players are connected. You get a live list of sessions, the command feed and the scoreboard, and for any session you can:

- **Kick** — disconnects that player ("Kicked by Admin").
- **Ban** — bans the player's IP, so reconnects are refused ("YOU HAVE BEEN BANNED"). On localhost every connection gets a random fake `10.0.0.x` address, so banning works per session there.
- **Message** — sends a message into that player's terminal.
- **Execute** — runs a command on the player's terminal, so they see it happen.
- **Rename** — changes the player's alias (they get an "ADMIN CHANGED YOUR ALIAS TO: ..." message).
- **Unban** — removes an IP from the banned list.

Note: this demo has no admin login check — the code even says so ("In real app, verify admin token here"). Anyone who can reach the admin page can use it, so don't expose the app publicly.

## API reference

The three read-only endpoints the admin dashboard uses can also be queried directly while the server is running:

```bash
curl http://127.0.0.1:5000/api/logs
curl http://127.0.0.1:5000/api/flags
curl http://127.0.0.1:5000/api/scores
```

- `GET /api/logs` — every command typed so far, as a list of entries with `timestamp`, `ip`, `session_id`, `command` and `cwd` (the player's working directory when they ran it).
- `GET /api/flags` — flag metadata only: a `flags` list of `path`, `points` and `difficulty`, sorted cheapest first, plus `max_score` and `total_flags`. The flag values themselves are never returned.
- `GET /api/scores` — one entry per active session with `sid`, `ip`, `alias`, `score`, `flags_found`, `total_flags` and `max_score`, sorted by score, highest first. A player disappears from this list as soon as they disconnect.

None of these endpoints checks authentication, which is another reason to run the app locally or on a trusted network only.

## Testing the backend

`backend/test_client.py` is a small Socket.IO client script for poking the server without a browser. It is not an automated test suite — it prints what the server sends back and makes no assertions.

Start the server first (`python app.py` in `backend/`), then run the client from the same `backend/` directory:

```bash
pip install python-socketio
python test_client.py
```

`python-socketio` is a separate install: the client imports it as `socketio`, and it is not in `backend/requirements.txt` (which lists `flask`, `flask-socketio`, `flask-cors` and `eventlet` for the server).

On connect, the script prints its session id, sends a `ping` event (the server answers with a `pong` carrying the current time) and then sends an `ls` command, printing the `response` it gets back. It also prints any `server_message`, a `connect_error` if the connection fails, and the disconnect. It connects to `http://localhost:5000` using the `websocket` and `polling` transports, then waits in `sio.wait()` until you stop it — client and engine logging are switched on (`logger=True`, `engineio_logger=True`), so the output is verbose.

## Known limitations

- **All state is in memory.** Sessions, command logs, scores and banned IPs live in plain Python dicts, lists and a set in `backend/app.py` — restarting the server clears the logs, resets every score and unbans every IP. There is no database.
- **No admin authentication.** As noted above, anyone who can reach `admin.html` or the `/api/` endpoints can watch sessions and use the admin actions.
- **Development server settings.** The app starts with `socketio.run(app, debug=True, port=5000)`, so the port is fixed at 5000 and Flask debug mode is on; CORS is open to all origins (`origins: "*"`). Fine for a local demo or a classroom CTF, not for a public deployment as-is.
- **Unpinned dependencies.** `backend/requirements.txt` lists `flask`, `flask-socketio`, `flask-cors` and `eventlet` without versions, so a fresh install always takes the latest releases.

## Project structure

```
Honeypot-Virtualization-System/
├── backend/
│   ├── app.py              # Flask + Socket.IO server, API routes, admin actions, session handling
│   ├── simulator.py        # VirtualShell: virtual file system, shell commands, CTF flags and scoring
│   ├── test_client.py      # Test client for the backend
│   └── requirements.txt    # flask, flask-socketio, flask-cors, eventlet
├── frontend/
│   ├── login.html          # Entry-point login page
│   ├── index.html          # Terminal page
│   ├── admin.html          # Admin dashboard: sessions, logs, scores
│   ├── admin-login.html    # Admin login page
│   ├── app.js              # Terminal and dashboard client logic
│   └── style.css           # Frontend styling
├── CTF_FLAGS_GUIDE.txt     # All 10 flags, points, difficulty, hints and how to submit
└── README.md               # This file
```

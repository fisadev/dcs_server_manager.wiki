# DSM Docs

1. [Intro](#intro)
2. [Installation](#installation)
2. [Usage](#usage)
3. [Remote access and security](#remote-access-and-security)
4. [Configuration](#configuration)
5. [Logs](#logs)
6. [DCS Hook](#dcs-hook)
7. [Running from sources](#running-from-sources)
8. [Compiling the .exe](#compiling-the-exe)
9. [The inner workings of DSM](#the-inner-workings-of-dsm)

# Intro

DSM (DCS Server Manager) is a super easy to use DCS and SRS server manager: simpler web UI, easily 
change missions, restart, monitor status, download tracks, etc.

It can even run in the background and automatically restart your DCS and SRS servers when they 
crash.

And the best part: it's just a single exe that you download and run. Easiest possible setup.

![readme_screenshot](https://github.com/user-attachments/assets/f6f45b4d-7f0e-4169-90e7-df1399376bcd)

The main features are:

- **Start/stop/restart/pause/unpause DCS and SRS** servers from the UI.
- **Check the current status** of the servers, plus CPU and RAM usage, mission and connected players.
- **Edit and apply DCS and SRS server configs** (change passwords, missions, etc).
- **Automatic health checks**: ensure the servers are always up, auto-restart them when they 
  crash.
- **Automatic daily reboots** of the DCS server, for missions that require it.
- **Manage misison, track and tacview files**: list them, download them, upload new 
  missions, delete old tracks, etc.
- **Historic logs** of your servers health and stats. See how the CPU, RAM, players, etc evolve 
  over time.

Plus a few other goodies.

# Installation

Just download the latest [released dsm.exe](https://github.com/fisadev/dcs_server_manager/releases)
and run it in your server. That's it!

If you prefer, you can also clone and run the source code instead.

It's also useful to add a Windows scheduled task to automatically start DSM when Windows boots.

# Usage

Once it's running, use your favorite browser to access the URL displayed in the console (
[http://localhost:9999](http://localhost:9999) by default), and configure the rest of DSM from the web UI itself.

The two config sections that you 100% should set up first are the DCS server and SRS server 
settings (including the DCS Hook), so DSM can let you administer them.

![initial_settings](https://github.com/user-attachments/assets/26e82c6c-460b-4382-a113-66ad427895c6)

Every setting has a helpful tooltip if you have any doubts.

# Remote access and security

### From other computers in your local network

You can also access DSM from other computers in your local network. 
For instance, you might run the server in a desktop pc and log into DSM from your personal laptop.
To do that you will probably need to add a firewall rule in the server to allow incoming 
connections to the 9999 port (or whatever port you configured).

On Windows that can be done with the following PowerShell command:

```powershell
New-NetFirewallRule -DisplayName "DSM" -Direction Inbound -LocalPort 9999 -Protocol TCP -Action Allow
```

If you plan to do that, it's recommended to set up a password in the global settings section:

![password_set](https://github.com/user-attachments/assets/5ac7d024-41c7-489e-8e70-3ad48ca708b0)

### From the outside world

DSM is not designed to be exposed to the outside world by itself!
The UI can be protected with a password, but it still doesn't encrypt the connection, so it's not 
safe for public exposure to the internet.

If you still need to do it (can be pretty handy), then there are two safe options to consider 
depending on your technical knowledge:

- You can use a VPN, this is the easiest option but usually means paying for some VPN service.
- Or if you are comfortable with server management, you can set up a reverse proxy with SSL, like 
  Nginx. This is more complex but allows you to use your own domain name and SSL certs.

So if you aren't doing any of those two things, we strongly recommend you do not forward ports in
your router to expose DSM to the outside world by itself.

In the future we plan to add SSL encryption with self-signed certificates, but that's a work in 
progress blocked by some internal complications.

# Configuration

The config is stored and read from a single json file, by default named `dsm.config` and stored in 
the same folder than the exe.
But it's also possible to specify a different config file by using the `--config-path` parameter.

The config file contains all the settings that you can configure in the different sections of the
web UI: DCS, SRS, and Server Manager.

# DCS Hook

The only easy way to pause/unpause DCS running missions, and to get the current mission and players 
list of a DCS server, is by adding a hook that shares that info with DSM.

A hook in DCS is a Lua script that runns inside the game server.
Hooks are stored in `[Saved Games]\[DCS.your_server]\Scripts\Hooks`, and run along your missions when the DCS server is alive.

DSM's hook is very simple (a template can be seen in `templates/dsm_hook.lua` if you are curious). 
It just sends the mission name and players list to DSM once every few seconds, and asks DSM if it should 
pause or unpause the mission.

This is simple, fast, and very resilient.
If DSM dies and reboots, or if DCS dies and reboots, a few seconds later the info will be up to 
date.
And it has practically no performance impact in the DCS server itself.

Still, just in case, this is optional.
If you don't install the hook, DSM simply won't be able to pause/unpause the DCS server, and won't have 
mission and players info to display.
All the other features will keep working just fine.

The installation is super simple, via the web UI itself (remember to trigger a restart of the DCS Server afterwards, so DCS loads the hook on boot):

![hook_install](https://github.com/user-attachments/assets/d402c105-6343-42f4-b03b-3c5df5b98871)

When you update to newer versions of DSM, DSM itself will remind you to update the hook as well.

# Logs

The logs are saved in a single file, by default `dsm.log` in the same folder than the config.
But this can be changed in the configuration, and even be disabled completely.

![logs](https://github.com/user-attachments/assets/7918dd61-5a5d-44d2-8ff6-48020d0e991c)

Logs are useful because they show you two main things:
- Stats about your server over time: CPU, RAM, players, etc.
- When important events happened: restarts, crashes, etc.

# Running from sources

If you don't trust the distributed exe (very reasonable) but you have some technical skills, or if
you would like to contribute to the project, you can clone the source code and run it yourself.

This project is developed with Python 3.
All dependencies and execution in development mode are handled with UV, making things very simple.

The following steps assume you are familiar with running things from a terminal app:

1. Install Python 3: on Windows use the [official installers](https://www.python.org/downloads/windows), 
   on Linux use your package manager (if not already installed).
2. [Install UV](https://docs.astral.sh/uv/getting-started/installation/).
3. Install Git: on Windows use the [official installer](https://git-scm.com/download/win), on Linux 
  use your package manager (if not already installed).
4. Clone this repo and cd into it:
```bash
git clone https://github.com/fisadev/dcs_server_manager.git
cd dcs_server_manager
```
5. Install the dependencies:
```bash
uv sync
```
6. Run the server:
```bash
uv run python run.py
```

You can also run it in debug mode, which will automatically reload the server when you change any 
code and also print a lot more debug info:
```bash
uv run env DEBUG=1 python run.py
```

# Compiling the exe

To compile the exe you will need a Windows installation with a Bash shell (for instance, installed with Git for Windows). 
After cloning the repo and installing the dependencies, you can do it by running this command:

```bash
bash compile_exe.sh
```

The new `dsm.exe` compiled executable will be in the `dist` folder.

# The inner workings of DSM

> warning: developer oriented docs from this point onwards

In short, DSM is a simple web app with some background jobs, and some custom made libraries to 
interact with DCS and SRS. 

![image](https://github.com/user-attachments/assets/6757936d-4226-47be-82af-3636f2686bec)

There's a **VERY** conscious effort to keep the code as clean and simple as possible.
No abstraction or design pattern is justified unless it really makes things simpler.

### The web app

This is a single page web app with a single HTML home page served by the backend (`templates/home.html`), 
everything else is done via AJAX requests fired from the frontend that update the DOM.

It has almost no JavaScript at all.
No JS frameworks either.
The last time I counted, it had the grand total of 10 lines of JavaScript.

Instead it uses [HTMX](https://htmx.org/): a very simple and powerful library to build interactive web apps 
in a declarative way, using HTML attributes to define the behavior of the app, relying heavily 
on server-side rendering.

For instance, a button that sends an ajax request to start the DCS server and shows the result in a div can be done with just a single line in the frontend:

```html
<button hx-post="/dcs/start" hx-target="#dcs-status">Start</button>
```

That's it! The front will automatically do an AJAX request to `/dcs/start` on click, 
the endpoint returns some HTML with the result of the action, and HTMX puts that result 
inside the specified `#dcs-status` div.
Look ma, no JavaScript!

Form submissions, file uploads, server actions, retrieving status and logs, etc, all done this way.

HTMX made the code so, so much easier to read and maintain, and the web app so much faster compared 
to using "big frameworks" :)

### The backend of the web app

The backend is written in Python, using the very minimalist [Flask](https://flask.palletsprojects.com/en/stable/) 
framework. 
It all lives in `dsm/web.py`.

The `dsm/web.py:launch()` function starts the server, and the rest of the code is just a bunch of 
endpoints that are called from the front.

The only complex bits are error handling and a couple of big endpoints that do different things 
depending on GET/POST/arguments received (for instance, file managing endpoints or the config forms
endpoints).

The rest are very short functions that just call some method from the helper libraries and return
the result as HTML.

When in debug mode, we use the Flask server itself. 
When not in debug, we run the server using [Waitress](https://docs.pylonsproject.org/projects/waitress/en/stable/).

### The background jobs

The background jobs run using [APScheduler](https://apscheduler.readthedocs.io/en/stable/),
which allows you to schedule function calls at specific times or intervals.

The jobs are only used for two things:

- **Health checks**: with a configurable interval, the server checks if the DCS and SRS servers are 
  running, and if not (depending on the settings), it starts/restarts them.
- **Daily reboots**: if configured, the server will automatically restart the DCS server at a 
  specific time every day.

### The helper libraries

#### dsm/dcs.py and dsm/srs.py

These two libraries (`dsm/dcs.py` and `dsm/srs.py`) are the ones that do all the heavy lifting.
They encapsulate all the logic that interacts with DCS and SRS: detecting if the servers are 
running, launching or killing them, editing their configs, installing hooks, etc.

Some common logic was left in `dsm/processes.py`.

Both libraries are meant to be used as singletons, which simplifies lots of things:

```python
from dsm import dcs

dcs.current_status()
dcs.restart()
dcs.install_hook()
# etc...
```

There's no need to have a `DcsServer` class and to create instances, and to pass them around 
everywhere in the web app, etc.
This will never need to manage two DCS servers at the same time.
Just run two DSMs instead.

Many of the methods in these libraries require specific configs to be correctly set to be able 
to work.
For instance, we can't launch the DCS server (with `dsm/dcs.py:start()`) if the path to the 
DCS server executable and its parameters weren't configured.
Or we can't list and upload mission files if the Saved Games folder wasn't specified.

It's up to the user to configure everything that's needed, but it's the app's responsibility to:
- Not crash if a setting is missing.
- Inform the user about the missing setting when they try to do something that can't be done.

#### dsm/config.py

Just like the DCS and SRS libraries, the config is also a singleton and very easy to use:

```python
from dsm import config

config.load("some path...")
config.save("some path...")
config.current["SOME_CONFIG_KEY"]
# etc...
```

Again, there's no need to pass around a `Config` instance everywhere or to have multiple configs.
A single config is enough for the whole app.

Configs are defined in a spec (`dsm.config.SPEC`) that specifies their name, type, default value,
and description for the user.

There's also a neat decorator to require configs in any function: `dsm.config.require` (meaning the 
function will rise a nice error telling the user they need to set the specified config).
Some examples on how to use it in the DCS and SRS libraries:

```python
@config.require("DCS_EXE_PATH")
def start():
    # ...
```

#### dsm/logs.py

Another easy to use singleton, with utilities to setup logs, clear them, archive them, etc.

In normal mode, logs in this app are used as a means to show info to the USER, not for a developer 
debugging the app.
The UI allows the user to see those logs, archive them, etc.

They're meant to show the user the historical status of the servers, and to let them know when DSM
did relevant things (like restarting a server, installing a hook, etc).

In debug mode, the logs are also used to show debug info to the developer.

So when adding a new log line to the code use this rule of thumb: should a normal user see this? 
If not, then use DEBUG level.

### The runner script and the exe

The runner script (`run.py`) is the entry point of the app.
To distribute the app, an executable is compiled using [PyInstaller](https://pyinstaller.org/en/stable/).

The exe basically runs the runner script, but it also includes all the other needed files (.py,
templates, static files, etc) inside the exe itself.
This means we need some little tricks to access those files from the code when running from the 
exe, detecting where those files get unpacked.
That's found in `dsm.config.get_data_path()`.

# Configuration



Each operating system may vary on which config items they choose to support.

You can provide configuration to the `server service create` and `server service update` commands as CLI parameters like so:

```bash
server service create startType=auto standardOutPath=logs/out.txt
```

Or you can put them in your `server.json` like so:

```bash
server set service.startType=auto
server set service.standardOutPath=logs/out.txt
```

Or you can set them as global defaults for all services like so:

```bash
config set server.defaults.service.startType=auto
config set server.defaults.service.standardOutPath=logs/out.txt
```

* **serviceName** - The name/ID of the service
* **displayName** - The human readable name of the service
* **description** - The description of the service
* **username** - The username to run as.  On Windows, format of `domain\user` or `machine\login`.  On macOS only a system daemon \(created as root\) can run as another account - a per-user agent always runs as the user that created it, and asking for another account is an error.
* **password** - The password of the user above _\(Windows only\)_
* **startType** - one of the strings `auto`, `delayed`, `ondemand`, `disabled`
* **dependOnGroup** - An array of service groups that need started first.  Comma-delimited list when passed the CLI _\(Windows only\)_
* **dependOnService** - An array of other services that need started first.  Comma-delimited list when passed the CLI
* **processPriority** - One of the strings `realtime`, `high`, `aboveNormal`, `normal`, `belowNormal`, `idle` _\(Windows only\)_
* **CPUAffinity** - The string "all" or CPU IDs, starting from 0 such as "0-2,4" which would use the first, second, third, and 5th CPU core. _\(Windows only\)_
* **exitAction** - One of the strings `Restart`, `Ignore`, `Exit`
* **env** - A struct of ad-hoc environment variables for the service process, in the form `env:NAME=value` on the CLI.  Written into the service definition itself \(`AppEnvironmentExtra` on Windows, `Environment=` on systemd, `EnvironmentVariables` on launchd\), so it's the way to give a service variables it needs *before* CommandBox boots.
* **restartDelayMS** - Number of milliseconds to delay restart when `exitAction` is `restart`. 
* **lockConfig** - Default `false`.  When `true`, the service skips asking CommandBox to generate the server's start script \(once that script exists\) and invokes it directly, which makes starts and restarts much faster.  This skips CommandBox's whole `server start` process on every restart, which is the important trade-off to understand: `.env` files are not re-read, CFConfig is not applied, no CF engine or Java version is downloaded, no CF modules or extensions are installed, and no modules or interceptors \(HostUpdater, for example\) fire.  A locked start brings up exactly the same server, with the same settings, as when the service was created.  See [Locked starts](#locked-starts-lockconfig) below.
* **restartThrottleMS** - Throttles how quickly to restart if the app runs for only a short time. Set the number of milliseconds for this threshold. _\(Windows only\)_
* **standardOutPath** - Path to a file to write the "out" logs. Similar to the `server log` but also includes the raw output of the `server start` command itself.  Useful for debugging failed starts.  Read back with `server service log`.  _\(Windows and macOS; on Linux the journal is used instead\)_
* **errorOutPath** - Path to a file to write the "error" logs. Similar to the `server log` but also includes the raw output of the `server start` command itself.  Useful for debugging failed starts.  Can be set to the same path as the "out" log.  Read back with `server service log --error`.  _\(Windows and macOS; on Linux the journal is used instead\)_
* **rotateLog** - true/false to enable log rotation _\(Windows only\)_
* **rotateLogOnline** - true/false to enable log rotation while service is running as opposed to only during a restart. _\(Windows only\)_
* **rotateLogSeconds** - Number of seconds between log rotations. _\(Windows only\)_
* **rotateLogKB** - Number of Kilobytes of log file size before rotating. When using online rotation, time is ignored and only file size taken into account. _\(Windows only\)_

Note, the `standardOutPath` and `errorOutPath` can be absolute or relative. When relative, the following logic is used to expand the paths.

* Paths provided from the CLI are relative to the current working directory of the command
* Paths provided in `server.json` are relative to the location of the `server.json` file.
* Paths provided in `server.defaults.service` config defaults are relative to the web root of the server.

### Environment variables

A service does not inherit your shell's environment, so anything the CLI needs at launch has to be given to it here — which JDK to use, where BoxLang lives, and so on.

```bash
server service create env:JAVA_HOME=/path/to/jdk21 env:BOXLANG_HOME=/path/to/boxlang
```

Or in `server.json`:

```json
{
  "service": {
    "env": {
      "JAVA_HOME": "/path/to/jdk21",
      "BOXLANG_HOME": "/path/to/boxlang"
    }
  }
}
```

This matters most on macOS, where a service's environment is nearly empty: the CommandBox CLI needs a JDK 21+ of its own, and its BoxLang runtime is resolved from `BOXLANG_INSTALL_HOME`, so a service installed by a normal user needs that set to the user's BoxLang install location.

On Linux, the systemd journal will be used for the server out.  Any issues with startup can be viewed like so:

```bash
journalctl -u nameOfService
```

The same output is available through `server service log`, which runs journalctl for you and passes `-n`, `-f` and `-p err` from its `lines`, `--follow` and `--error` arguments.

### Locked starts \(lockConfig\)

`lockConfig` is **off by default**, and stays off unless you turn it on.

Normally, every service start asks CommandBox to prepare the server: it reads your `server.json` and `.env`, applies CFConfig, resolves and downloads the CF engine and Java version, installs CF modules and extensions, and fires interceptors such as HostUpdater. That's why a first start (and any start after an engine change) can take a while.

With `lockConfig=true`, the service skips all of that and invokes the existing server start script directly:

```bash
server set service.lockConfig=true
```

The result is that restarts come back in a fraction of the time, because you're restarting the exact same server, with the same settings, as when the service was created.

That is also the thing to remember about it: **a locked start will not pick up your changes.** Specifically, on a restart none of this happens:

* `.env` files are not re-read
* CFConfig is not applied
* no CF engine is downloaded or updated
* no Java version is downloaded
* no CF modules or extensions are installed
* no modules or interceptors fire \(HostUpdater, for example, never runs\)

So if you edit your config, your `.env`, or your engine version and then restart the service, nothing will change and it may look like the service is ignoring you. To pick up those changes, run:

```bash
server service resetStartScript
```

That deletes the generated script, so the next start rebuilds it and re-runs the config step. Alternatively, remove and re-create the service, or set `lockConfig` back to `false` for one start.

This is only relevant for server services; `lockConfig` does not apply to task services.






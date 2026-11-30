# Configuration

Each operating system may vary on which config items they choose to support.

You can provide configuration to the `task service create` and `task service update` commands as CLI parameters like so:

```bash
task service create startType=auto standardOutPath=logs/out.txt
```

Or you can put them in your `task.cfc` like so:

```bash
component {

    this.service = {
        startType : 'auto',
        standardOutPath : 'logs/out.txt'
    };
        
    function run() {
    }

}
```

The same settings available to server services also work for task services.

* **serviceName** - The name/ID of the service
* **displayName** - The human readable name of the service
* **description** - The description of the service
* **username** - The username to run as.  On Windows, format of `domain\user` or `machine\login`
* **password** - The password of the user above _(Windows only)_
* **startType** - one of the strings `auto`, `delayed`, `ondemand`, `disabled`
* **dependOnGroup** - An array of service groups that need started first.  Comma-delimited list when passed the CLI _(Windows only)_
* **dependOnService** - An array of other services that need started first.  Comma-delimited list when passed the CLI
* **processPriority** - One of the strings `realtime`, `high`, `aboveNormal`, `normal`, `belowNormal`, `idle` _(Windows only)_
* **CPUAffinity** - The string "all" or CPU IDs, starting from 0 such as "0-2,4" which would use the first, second, third, and 5th CPU core. _(Windows only)_
* **exitAction** - One of the strings `Restart`, `Ignore`, `Exit`
* **env** - A struct of ad-hoc environment variables for the service process, in the form `env:NAME=value` on the CLI.  Written into the service definition itself \(`AppEnvironmentExtra` on Windows, `Environment=` on systemd, `EnvironmentVariables` on launchd\), so it's the way to give a service variables it needs *before* CommandBox boots.
* **restartDelayMS** - Number of milliseconds to delay restart when `exitAction` is `restart`.&#x20;
* **restartThrottleMS** - Throttles how quickly to restart if the app runs for only a short time. Set the number of milliseconds for this threshold. _(Windows only)_
* **standardOutPath** - Path to a file to write the "out" logs. Similar to the `server log` but also includes the raw output of the `server start` command itself.  Useful for debugging failed starts.  Read back with `task service log`.  _(Windows and macOS; on Linux the journal is used instead)_
* **errorOutPath** - Path to a file to write the "error" logs. Similar to the `server log` but also includes the raw output of the `server start` command itself.  Useful for debugging failed starts.  Can be set to the same path as the "out" log.  Read back with `task service log --error`. _(Windows and macOS; on Linux the journal is used instead)_
* **rotateLog** - true/false to enable log rotation _(Windows only)_
* **rotateLogOnline** - true/false to enable log rotation while service is running as opposed to only during a restart. _(Windows only)_
* **rotateLogSeconds** - Number of seconds between log rotations. _(Windows only)_
* **rotateLogKB** - Number of Kilobytes of log file size before rotating. When using online rotation, time is ignored and only file size taken into account. _(Windows only)_

Note, the `standardOutPath` and `errorOutPath` can be absolute or relative. When relative, the following logic is used to expand the paths.

* Paths provided from the CLI are relative to the current working directory of the command
* Paths provided in `task.cfc` are relative to the location of the `task.cfc` file.

### Environment variables

A service does not inherit your shell's environment, so anything the CLI needs at launch has to be given to it here — which JDK to use, where BoxLang lives, and so on.

```bash
task service create env:JAVA_HOME=/path/to/jdk21 env:BOXLANG_HOME=/path/to/boxlang
```

Or in `task.cfc`:

```javascript
this.service = {
    env : {
        JAVA_HOME    : "/path/to/jdk21",
        BOXLANG_HOME : "/path/to/boxlang"
    }
};
```

On Linux, the systemd journal will be used for the server out. Any issues with startup can be viewed like so:

```bash
journalctl -u nameOfService
```

The same output is available through `task service log`, which runs journalctl for you and passes `-n`, `-f` and `-p err` from its `lines`, `--follow` and `--error` arguments.

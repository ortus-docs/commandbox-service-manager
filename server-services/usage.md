# Usage

Here is an overview of the new commands this module adds into CommandBox for you.

```bash
server service create
server service remove
server service update
server service start
server service stop
server service restart
server service status
server service log
server service resetStartScript
```

Each of the `server service XXX` commands above accept the same three parameters that every other server command accepts.

* `name` - The name of an existing server
* `directory` - The web root of an existing server
* `serverConfigFile` - The path to a `server.json` file. \(name can actually be anything\)

If you provide no params, by default, the commands will find the server in that directory. This is suitable for working with a single server in the current working directory. If you want to manage a service for another directory or you have more than one server defined, you can use the params above to be more specific.

#### `server service create`

Create a new service. To customize the service, pass params, set values in your `server.json` or set global config defaults. Use `--start` to also start the service after creating it.

{% hint style="warning" %}
Note: on Windows and Linux you must be an **Administrator** user \(Windows\) or **root** \(\*nix\) to create services. You can start box as such, but keep in mind on \*nix, this changes your runtime user, and thus your CommandBox home. On macOS a service created as a normal user is a per-user agent and needs no elevation at all; creating a system daemon \(`sudo`\) follows the same rule as \*nix.
{% endhint %}

#### `server service remove`

Remove an existing service. Does not affect the CommandBox server itself. Use `--force` to also stop the service if necessary.

#### `server service update`

Update an existing service. To customize the service, pass params, set values in your `server.json` or set global config defaults. Use `--force` to also stop the service if necessary. \(Service will be restarted if it was originally running\)

#### `server service start`

Start a service. Once you start a server via the service, you should also stop and start it via the service as well.

#### `server service stop`

Stop a service. Note, stopping a server directly with `server stop` instead of `server service stop` may cause the service to start again by itself if the `exitAction` is set to `restart`.

#### `server service restart`

Restart a service

#### `server service status`

Get status information for a service. Use `--verbose` to get additional information.

#### `server service log`

Show what the service has written to its log.

```bash
# the whole output log
server service log

# follow the output log, starting a few lines back
server service log --follow

# the whole error log
server service log --error

# follow the error log
server service log --error --follow

# just the last 50 lines of the output log
server service log lines=50
```

Omit `lines` to show the whole log, and pass `lines=0` to show nothing.

On Windows and macOS the output is read from the `standardOutPath` / `errorOutPath` files the service was created with, so a service without those settings has nothing to show and the command tells you how to add them. On Linux a systemd service writes to the journal, so the command runs `journalctl -u <serviceName>` and passes `-n`, `-f` and `-p err` through, showing whatever journalctl returns.

#### `server service resetStartScript`

Delete the server start script the service generated, so the next start rebuilds it.

```bash
server service resetStartScript
```

When a service is created, CommandBox prepares a start script for that server and the service launches from it. A service created with `lockConfig=true` reuses that script on every start and skips CommandBox's config step — which is fast, but also means changes to your config, your `.env` or your engine version don't get picked up. Run this command and the next start rebuilds the script and re-runs that config step, without having to remove and re-create the service.

The service definition itself is not touched, and a running service keeps running — the script is only read when the service starts, so the change takes effect on your next start or restart. If there is nothing to reset, the command says so.

## CommandBox Home

CommandBox installs system modules and saves settings and servers into a `.CommandBox` folder inside the home directory of the current user running the `box` process.  For instance, a `brad` user on Windows and \*nix might have their CommandBox home in these locations:

```bash
C:/Users/brad/.Commandbox/
/home/brad/.CommandBox/
```

What happens when you run a Windows service as the "Local System" account \(the default\) or a Linux service as `root` \(required to bind to ports below 1024\) is the CommandBox home directory changes to match the new user that the process runs as.  

```bash
C:/Windows/System32/config/systemprofile/.CommandBox/
/root/.CommandBox/
```

This is unexpected and often times catches people off guard.  This "second" installation of CommandBox will not have your modules like [CFConfig](https://www.forgebox.io/view/commandbox-cfconfig) or [HostUpdater](https://www.forgebox.io/view/commandbox-hostupdater) installed, neither will it have any default config settings or servers present as all of this data is stored on a per-user basis.  

This can be made to work, but is undesirable since it prevents you from running `server start` inside CommandBox as yourself and getting the same results.  The easy fix is to lock all users into using the same CommandBox home dir.  To do this, choose a folder that has read/write permissions to all users who need to use CommandBox.  Then create a `commandbox.properties` file in the same directory as your `box` or `box.exe` binary.  Add a line defining a property called `commandbox_home` that points to the shared home dir.  Remember to either use forward slashes or escape all backslashes.

```bash
commandbox_home=E:\\CommandBox
or
commandbox_home=E:/CommandBox
or
commandbox_home=/opt/box/.CommandBox
```

This setting will take affect on your next run of `box` and a new, empty home will be created there.  if you wish, you can transfer all your settings, by stopping CommandBox and all servers, manually copying over the current `.CommandBox` folder to the new location first.  CommandBox will pick up the folder and use it if it's already there and everything inside is portable.


# Server Services

This module can be used to create an OS service for a given CommandBox Server.  This allows the server to start when your computer boots and be controlled by the operating system's service manager.  Each service will only control a single CommandBox server, but you can create as many as you like. &#x20;

The simplest form of this is to `cd` into the web root for a server and run this command:

```bash
server service create --start
```

This will create a service and start it for you.  Once you've created a service for a given server, use the service to start and stop the server.

On macOS the kind of service depends on the account that creates it:

* **as your normal user** - a per-user LaunchAgent, plist at `~/Library/LaunchAgents/<name>.plist`, managed in the `gui/<uid>` launchd domain.  Nothing needs elevation, and the server runs as you.  It only runs while you are logged in.
* **as root** (`sudo box server service create ...`) - a system LaunchDaemon, plist at `/Library/LaunchDaemons/<name>.plist`, managed in the `system` domain.  It starts at boot with nobody logged in, and runs as root unless you pass `username` to run it as another account.

A domain is a launchd namespace, not a folder - nothing lives at a path called `system` or `gui/501`.  Which domain a service is in is decided when it is created and it decides who can manage it:

* a service created as your user is a per-user agent, and **only that account can start, stop, restart, status, log or remove it**.  Running those commands with `sudo` looks in the `system` domain, doesn't find a per-user agent, and fails - so manage it as the same user, without `sudo`.
* a service created as root is a system daemon, and every later command needs `sudo` too.

If you want a service managed with `sudo` but its process running as a non-root account, create it as root and pass `username`:

```bash
sudo box server service create name=myapp username=svcuser
```

On Windows and Linux, creating a service requires an Administrator account or `root`.

Service settings come from the `server.json` in the server's web root, so run the service commands from there.  If you'd rather point at a specific config, pass `serverConfigFile=` (or `directory=`) instead of only `name=`.

Everything in the `service` block is embedded into the service definition — the Windows registry entries, the systemd unit, or the macOS plist — when the service is created or updated. Changing it in `server.json` afterwards does not change the installed service: run `server service update` (with `--force` if it's running) to apply the new settings.

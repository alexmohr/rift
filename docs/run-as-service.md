# Run a source build as a launchd service

Run rift from launchd instead of a terminal, so it starts at login and restarts
after a crash.

## 1. Install the binary

Use a copy outside `target/`. Source builds are normally only ad-hoc signed, so
macOS can treat every rebuild as a new app and ask for permission again. With a
separate copy, development builds do not affect the service.

```sh
cargo build --release --bins
mkdir -p ~/.local/bin
for bin in rift rift-cli; do
    cp "target/release/$bin" ~/.local/bin/"$bin.new"
    mv -f ~/.local/bin/"$bin.new" ~/.local/bin/"$bin"
done
```

Make sure `~/.local/bin` is in your `PATH` and that `command -v rift` prints the
copy. The service uses the first `rift` it finds in `PATH`, and only falls back
to the binary you invoked if there is none.

## 2. Stop the instance running in the terminal

Do not run two instances at once. To keep the current layout, save it first:

```sh
rift-cli execute save-layout ~/.rift/before-service.ron
```

Then press Ctrl-C in the terminal that runs rift.

## 3. Start the service

```sh
rift service start
```

This writes `~/Library/LaunchAgents/git.acsandmann.rift.plist` if it is missing
or outdated, then enables and starts it. The plist stores the `PATH` of the shell
you ran it from, so use a normal login shell.

## 4. Grant the permission

rift needs its own permission here, even if it already worked from a terminal.
In System Settings > Privacy & Security, add and enable `~/.local/bin/rift` under:

- macOS 27.3 and later: System & App Protection Override
- earlier versions: Accessibility

This permission lets rift control the computer. rift keeps polling and continues
once it is granted. Until then it does not manage windows, and `rift-cli` reports
that the Mach service is not registered.

## 5. Check it and restore the layout

```sh
rift-cli query displays
rift-cli execute load-layout --scope displays ~/.rift/before-service.ron
```

## Everyday commands

| Task | Command |
| --- | --- |
| Restart | `rift service restart` |
| Stop and disable at login | `rift service stop` |
| Start again | `rift service start` |
| Remove (stop it first) | `rift service uninstall` |
| Show launchd state | `launchctl print gui/$(id -u)/git.acsandmann.rift` |
| Follow the logs | `tail -f /tmp/rift_$USER.*.log` |

To update, repeat step 1 and run `rift service restart`. If rift asks for the
permission again, remove the old entry in System Settings and add the binary
again.

## Troubleshooting

- **Running, but windows are not managed:** look for `Accessibility permission is
  not granted` in `/tmp/rift_$USER.err.log` and repeat step 4.
- **The wrong binary runs:** check `command -v rift` and the `program` line in the
  `launchctl print` output, then run `rift service restart`.
- **Testing a development build:** run `rift service stop` before
  `cargo run --release --bin rift`, and `rift service start` afterwards.

# Full control on Windows

plaind is an ordinary program, and Windows keeps an ordinary program away from
some of the screen: while an Administrator window has focus its mouse and
keyboard input is dropped, and it can neither see nor answer a UAC prompt or
the lock screen. An optional service lifts that:

```
plaind service install     # from an Administrator terminal, or the tray's "Install full control…"
plaind service status
plaind service uninstall
```

`install` copies plaind to `C:\Program Files\plaind\` and registers a service
that runs as SYSTEM. The service keeps a small **desktop agent** running in the
session that owns the screen; the daemon hands that agent the phone's `screen`
and `input` frames over a local pipe and relays its frames back. Shells, file
sync and the clipboard stay in the daemon, running as you. Nothing changes on
the phone. The tray shows `desktop: full control` while an agent is in use.
Without the service plaind works as before.

After rebuilding, run `plaind service install` again to update the copy. Logs:
`C:\ProgramData\plaind\service.log` and `agent.log`; a failed install started
from the tray leaves its reason in `last-error.txt` there.

Things to know:

- Any program running under your Windows account can use the agent's pipe, and
  so can make it click, including on a UAC prompt. The pipe is closed to other
  accounts, but not to your own programs.
- `install` lets services send Ctrl+Alt+Del (the `SoftwareSASGeneration` policy);
  `uninstall` puts the policy back.
- A sleeping computer still cannot be reached, and neither can the sign-in
  screen after a reboot, before anyone has logged in.

`cargo run --example inputprobe` tells whether input sent through a running
plaind reaches Windows with whatever window currently has focus.

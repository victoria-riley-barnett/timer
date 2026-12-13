# timer

![A timer rings: the annotation line in the pane, and the notification](docs/ring.png)

A timer that rings through the terminal, over the Program Status Protocol.

A ring is three escape sequences written to the pane:

| Sequence | What it does |
| --- | --- |
| OSC 7501 `state=done` | Program status: tab symbol, Dock badge, activity sound |
| OSC 9 | A desktop notification, with a body |
| OSC 777 | A desktop notification, with a title and a body |

Rex reads all three. Any terminal that reads one of them shows that part.
The protocol is described at
[Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status).

```
  t 51 NAME        # start
  t                # list what is pending
  t clear          # cancel all
  t help           # this
```

`51` means 51 minutes. Units are `s`, `m` and `h`. `-f` holds the prompt,
and `-s none` mutes.

## Install

```sh
git clone https://github.com/victoria-riley-barnett/timer.git
ln -sf "$PWD/timer/timer" ~/.local/bin/timer
```

For the `t` name in bash, zsh, fish and nushell, add this line to the alias
engine [ae](https://github.com/victoria-riley-barnett/ae):

```
t     timer {0-}
```

## How it works

The wait runs in a subshell, so the prompt stays free. The ring writes to
`/dev/tty`, so `timer 5m | head -1` returns at once. The wait belongs to the
pane, so a long timer belongs in a pane of its own.

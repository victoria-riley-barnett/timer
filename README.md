# timer

![A ring: the ⏱ line in the pane, and the notification](docs/ring.png)

A timer that rings through the terminal over the Program Status Protocol.

| Standard | Interaction |
| --- | --- |
| OSC 7501 `state=done` | Program status: tab symbol, Dock badge, activity sound |
| OSC 9 | A desktop notification, with a body |
| OSC 777 | A desktop notification, with a title and a body |

[Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status).

```
  t 51 NAME        # start
  t                # list what is pending
  t clear          # cancel all
  t help           # this
```

## Install

```sh
git clone https://github.com/victoria-riley-barnett/timer.git
ln -sf "$PWD/timer/timer" ~/.local/bin/timer
```

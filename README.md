# fd-replay project

This version requires Python 2 and is not compatible with Python 3. Python 2 is
end-of-life; a Python 3 port is planned, not yet available. See the
[porting plan](https://github.com/decryptus/fd-replay/blob/master/docs/python3-port.md) for progress and validation criteria.

fd-replay is an open-source daemon for replaying live HTTP traffic into multiple test environments.

## Getting started
For example, if you use nginx in your production environment, you can add a [mirror](https://nginx.org/en/docs/http/ngx_http_mirror_module.html) or `post_action` directive to forward traffic to fd-replay.
Copy [etc/fd-replay/fd-replay.yml.example](https://github.com/decryptus/fd-replay/blob/master/etc/fd-replay/fd-replay.yml.example) to `/etc/fd-replay/fd-replay.yml` (default `-c` path) and declare your different endpoints.

## Installation

Use a Python 2.7 interpreter. Releases published on PyPI up to 0.0.14 do not
declare this restriction, so pip running on Python 3 would install a package
that cannot run.

```sh
python2 -m pip install fd-replay
```

### Running daemon

`fd-replay -c <conffile> -p <pidfile> --logfile <logfile>`

### Running foreground

`fd-replay -f -c <conffile> -p <pidfile> --logfile <logfile>`

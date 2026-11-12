# SSH route fallback

Operation for the only enrolled alias, `vps-5.34.180.19-root`. The target is 5.34.180.19 port 54. The decision is [the route ADR](../adr/0001-ssh-route-fallback.md). The terms are in [GLOSSARY.md](../../GLOSSARY.md).

## Enrolled route

Preferred assignment and first candidate: 212.22.94.19 port 18446. Reserve candidate: 127.0.0.1 port 11891. Direct fallback is enabled for this alias.

Attempt order is a fresh route cache entry, the preferred assignment, the candidates in list order, then direct. A candidate that duplicates the preferred proxy is skipped. Each attempt waits at most 2 seconds. The walk stops at 8 seconds. A winner stays in the route cache for 60 seconds; if that cached hop fails, it is forgotten and the walk continues. If the proxy vault or the panel database cannot be read, the helper reports that the route configuration is unavailable and does not use the global ssh fallback proxy at 127.0.0.1 port 11889. That global proxy is only for aliases with no candidates.

## awg dependency

`gost-ssh-relay-534` on 212.22.94.19 serves the route proxy on port 18446. Its config is `/etc/gost/ssh-relay-534.yaml`. The chain target is 10.10.10.1 port 2016, danted on 5.34.180.19, reachable from the relay only over awg. The reserve listener 127.0.0.1 port 11891 uses that same tunnel. If awg is down, both proxy candidates fail the connect to port 54, and the only remaining attempt is direct fallback. Direct works only when the public path to 5.34.180.19 port 54 is open. Leave the existing DPI relay on port 18444 alone when changing this route.

## Rotate the danted credential

The relay password stored in the proxy vault is the danted credential. Rotation is manual. From the panel-ssh-ops repository, rerun `scripts/seed-ssh-route.py` with the proxy username in `--username` and the new password piped on stdin. The script refuses a terminal stdin, and the password must not be passed as an argument. The rerun updates the vault entries for 212.22.94.19 port 18446 and 127.0.0.1 port 11891, keeps this alias's candidate order, sets the preferred assignment to the relay, and refreshes the managed SSH include. Use the panel virtualenv interpreter, `.\.venv\Scripts\python.exe`.

## Roll back to legacy mode

Clear the route candidates for `vps-5.34.180.19-root`. An empty candidate list is legacy mode: the alias uses its single assigned proxy, then the global ssh fallback proxy, and connect-time route fallback is not used. Put the two candidates back, with direct fallback enabled, to restore the enrolled route. Changing candidates rewrites the managed include. The alias command stays `ssh vps-5.34.180.19-root`.

## Events and backups

Each attempt is a row in the panel table `ssh_route_events`: alias, target, stage (`cache`, `preferred`, `candidate`, or `direct`), result, duration, and a sanitized error. Rows do not contain passwords, usernames, or proxy URLs. Files saved before route changes are in `J:\Tools\Gost\run\backups`.

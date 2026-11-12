# SSH route fallback resolves one alias at connect time

SSH to `vps-5.34.180.19-root` fails when the public path from the jump host to port 54 is filtered. A single vault assignment cannot express an ordered reserve, and the global ssh fallback proxy is the wrong egress for this host. Route choice stays on the connection that needs it, limited to an ordered allowlist.

## Context

The alias keeps the same command. The target is 5.34.180.19 port 54. Public TCP from 212.22.94.19 to that port does not open, while sshd is up and accepts only management sources. A route proxy on 212.22.94.19 port 18446 (systemd unit `gost-ssh-relay-534`, config `/etc/gost/ssh-relay-534.yaml`) chains over awg to 10.10.10.1 port 2016, where danted on 5.34.180.19 can originate a connection the management policy allows. The reserve candidate is the local listener 127.0.0.1 port 11891. Direct TCP to 5.34.180.19 port 54 remains for when the public path returns.

Only this alias is enrolled. Other hosts keep one assigned proxy. The global ssh fallback proxy at 127.0.0.1 port 11889 is not consulted once an alias has route candidates. A vault health flag is not evidence that a proxy can open this target port.

## Decision

For an alias that has candidates, each SSH connection resolves a route in this order: a fresh route cache entry, the preferred assignment, the route candidates in list order, then direct fallback only when that alias allows it. A candidate that is already the preferred proxy is not dialed again. The first hop that connects to the target host and port wins and is cached for 60 seconds. A failed cached hop is dropped and the walk continues. Each attempt is limited to 2 seconds, and the whole resolution is limited to 8 seconds. If the proxy vault or the panel database cannot be read, resolution stops with a configuration error and does not switch to the global fallback proxy.

The allowlist is explicit. The helper does not try other vault proxies. Clearing the candidate list returns that alias to legacy mode: one assigned proxy, then the global fallback proxy.

## Alternatives

Per-connection resolution plus a 60 second cache, rather than background reassignment. A background job could rewrite the preferred proxy before the user connects, but it would decide from probes that are not this SSH attempt, race with live sessions, and leave a stale assignment in place until the next rewrite. Resolving on the connection uses the path that is about to carry SSH, and the cache skips that probe for a minute. The cost is that the first connection after a failure pays the probe time, up to the 8 second budget, and a cached winner can be wrong until it fails or expires.

An ordered allowlist, rather than trying every proxy in the vault. A full scan would add delay and could select an egress that cannot pass the management filter on port 54. The allowlist is only the proxies an operator placed on that alias, in the order they set, with a cap of four. The cost is that a useful proxy stays unused until someone adds it.

## Consequences

Operators enroll an alias by giving it candidates. They do not get automatic coverage for every host. This rollout covers only `vps-5.34.180.19-root`: preferred assignment and first candidate 212.22.94.19 port 18446, then 127.0.0.1 port 11891, with direct fallback enabled. The relay reaches danted only over awg, and the reserve listener uses that same tunnel, so an awg outage leaves direct fallback as the only hop that does not need the tunnel. Attempts are recorded without proxy credentials. Legacy hosts stay unchanged, and an alias returns to that behavior when its candidates are cleared.

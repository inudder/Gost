# SSH routing

Language for the path an SSH alias takes to its host, and for the stored proxies that path may use.

## Language

**ssh routing**:
The panel context that decides which path an SSH alias uses to reach its host.
_Avoid_: ProxyCommand, jump host, ssh config

**proxy vault**:
The panel's encrypted set of SOCKS proxies available to ssh routing.
_Avoid_: proxy list, password file, settings

**route proxy**:
A proxy vault proxy that is suitable for reaching one specific SSH host.
_Avoid_: fallback proxy, exit node, jump host

**route candidate**:
One position in an alias's ordered route-proxy allowlist.
_Avoid_: backup server, assignment, health check

**route fallback**:
Connect-time selection among an alias's fresh route cache, preferred assignment, and route candidates.
_Avoid_: global fallback, background reassignment, vault scan

**route cache**:
The short-lived memory of the path that last reached an alias's host.
_Avoid_: assignment, health status, session

**direct fallback**:
An optional last path that reaches the SSH host with no proxy.
_Avoid_: default route, global fallback, clearnet

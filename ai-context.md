# AI context: proxy relay setup

## SSH route for vps-5.34.180.19-root

Only this alias uses ordered route fallback. The command stays `ssh vps-5.34.180.19-root`. The target is 5.34.180.19 port 54.

    ssh client
      -> fresh route cache, else preferred assignment, else candidates in order
      -> 212.22.94.19 port 18446
         gost-ssh-relay-534, config /etc/gost/ssh-relay-534.yaml
         -> awg -> 10.10.10.1 port 2016 (danted on 5.34.180.19)
      -> else 127.0.0.1 port 11891
      -> else direct TCP to 5.34.180.19 port 54, only when direct fallback is enabled

The relay is not dialed twice when it is both the preferred assignment and the first candidate. The global ssh fallback proxy at 127.0.0.1 port 11889 is not used while this alias has candidates. Each attempt is limited to 2 seconds, the whole walk to 8 seconds, and a winner is cached for 60 seconds. A vault or database error in this mode fails fast.

Decision: [docs/adr/0001-ssh-route-fallback.md](docs/adr/0001-ssh-route-fallback.md).

Operation: [docs/runbooks/ssh-route-fallback.md](docs/runbooks/ssh-route-fallback.md).

Terms: [GLOSSARY.md](GLOSSARY.md).

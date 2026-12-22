# Attack simulation and detection

All attacks were run from my own machine against the load balancer's public
IP, the only source NSG rules allow on port 80. DVWA's security level was
set to Low unless otherwise noted.

## SQL injection (UNION-based)

Payload: `1' UNION SELECT user, password FROM users-- -`

![Exploited](../evidence/sql-injection.png)
![In Kibana](../evidence/sql-injection-log.png)

Found in Kibana by filtering `url.original : *UNION* or url.original :
*SELECT*`.

## Reflected XSS

Payload: `<script>alert(document.cookie)</script>`

![Payload executed](../evidence/xss-reflected.png)
![In Kibana](../evidence/xss-req.png)

## OS command injection

Payload: `127.0.0.1; whoami`, returned the web server's process user
(`www-data`).

![Command injection](../evidence/command-injection.png)

## Brute force on the login form

Run with Hydra against the DVWA brute-force page, four valid passwords
recovered from a wordlist.

![Hydra run](../evidence/hydra.png)
![In Kibana](../evidence/vuln-brute-req.png)

## Reconnaissance

```
nmap -sV <target>
nikto -h http://<target>
```

![nmap](../evidence/nmap.png)
![nikto](../evidence/nikto.png)

The nikto scan alone generated several thousand requests in a few minutes,
visible as a sharp spike in 404 responses:

![404 spike](../evidence/404-codes-count-nikto-nmap.png)
![Requests per minute](../evidence/Lens-panel-requests-count.png)
![Response codes over time](../evidence/response-codes-count.png)

## MITRE ATT&CK mapping

| Attack | Technique |
|---|---|
| SQL Injection | T1190 — Exploit Public-Facing Application |
| Reflected XSS | T1190 |
| Command Injection | T1190 / T1059 |
| Brute Force | T1110 — Brute Force |
| Scanning | T1046 — Network Service Discovery |

## Mitigation

DVWA's "High" security level escapes special characters and adds a session
token, but does not stop UNION-based SQL injection: the same payload above
still returned all usernames and password hashes at this level.

Switching to "Impossible", which uses parameterized queries, stopped the
leak:

![SQLi against Impossible level](../evidence/sqli-imposs-security.png)

The request itself is still logged in Kibana at either security level — the
application stopped leaking data, but the attempt remained visible,
confirming detection does not depend on the exploit succeeding.

## Not implemented

Native alerting (Kibana's Rules/Alerting on this version required a license
tier not available here). ElastAlert2 would be a free alternative worth
adding; a dashboard panel showing live counts per attack type was used
instead as a manual stand-in.

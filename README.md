\# Own SOC — Segmented Web App with Centralized Logging and Attack Detection on Azure



A small home-lab environment built to understand, end to end, how a segmented

cloud infrastructure behaves under attack and how that attack surfaces in a

centralized logging setup. The target application is DVWA (Damn Vulnerable

Web Application), deployed behind a load balancer and monitored through an

ELK stack.



\## Architecture



!\[Architecture](diagrams/rg-own-soc-diagram.png)



Traffic reaches the environment only through two controlled paths: HTTP

through the load balancer, and SSH/RDP administration through Azure Bastion.

No backend VM has a public IP.



| Component | Role | Subnet |

|---|---|---|

| Load Balancer | Public entry point, health probes | — |

| vm-web-1 | Runs DVWA (Docker), Filebeat, Metricbeat | snet-web (10.0.2.0/24) |

| vm-elk | Elasticsearch + Kibana (Docker) | snet-siem (10.0.3.0/24) |

| Azure Bastion | Managed SSH access | snet-mgmt (10.0.1.0/24) |

| NAT Gateway | Outbound internet for private subnets | — |



Network security groups enforce deny-by-default: each subnet allows only the

specific traffic it needs, and a Deny-VNet-Inbound rule stops lateral

movement between subnets. See `evidence/Az\_subnets.png`,

`evidence/Az\_nsg\_siem\_inboud\_rules.png`, and `evidence/nsg-mgmt-rules.png`.



An earlier version of this setup used a self-managed jumpbox for

administration (`evidence/rg-own-soc.png`). It was later replaced with Azure

Bastion to work around a vCPU quota limit on the subscription, without

giving up the "no public SSH" principle.



\## What this covers



\- Network segmentation with NSGs (management / web / SIEM subnets)

\- Load balancing with health probes

\- Infrastructure automation with Ansible (idempotent playbooks)

\- Centralized logging with Filebeat and Metricbeat feeding Elasticsearch

\- Attack simulation and detection through Kibana

\- A concrete comparison of a weak mitigation versus an actual fix



\## Deployment



DVWA, Filebeat, and Metricbeat are installed through Ansible playbooks

(`ansible/`), run locally on each VM. Example run and verification:



!\[Ansible playbook run](evidence/ansible-playbook.png)

!\[Ansible connectivity check](evidence/ansible-ping-webservers.png)



\## Monitoring



Filebeat ships Apache access/error logs and system logs; Metricbeat ships

system and Docker metrics. Both are sent directly to Elasticsearch, with

Logstash disabled to reduce resource usage.



!\[Kibana requests over time](evidence/kibana1.png)

!\[Request types](evidence/req-type-count.png)

!\[Response codes](evidence/response-codes-count.png)



\## Attacks and detection



Each attack was launched against the public IP of the load balancer and

checked afterward in Kibana Discover, filtering on `url.original`,

`source.address`, and `http.response.status\_code`.



\*\*SQL injection (UNION-based)\*\*



!\[SQLi exploited](evidence/sql-injection.png)

!\[SQLi in Kibana](evidence/sql-injection-log.png)



\*\*Reflected XSS\*\*



!\[XSS payload](evidence/xss-reflected.png)

!\[XSS in Kibana](evidence/xss-req.png)



\*\*OS command injection\*\*



!\[Command injection](evidence/command-injection.png)



\*\*Brute force on the login form\*\*



!\[Hydra run](evidence/hydra.png)

!\[Brute force in Kibana](evidence/vuln-brute-req.png)



\*\*Reconnaissance\*\*



!\[nmap scan](evidence/nmap.png)

!\[nikto scan](evidence/nikto.png)

!\[Resulting 404 spike](evidence/404-codes-count-nikto-nmap.png)



| Attack | MITRE ATT\&CK |

|---|---|

| SQL Injection | T1190 — Exploit Public-Facing Application |

| Reflected XSS | T1190 |

| Command Injection | T1190 / T1059 |

| Brute Force | T1110 — Brute Force |

| Scanning (nmap, nikto) | T1046 — Network Service Discovery |



\## Mitigation, tested rather than assumed



DVWA's "High" security level only escapes special characters; the same

UNION-based payload still worked. The actual fix came from DVWA's

"Impossible" level, which uses parameterized queries:



!\[SQLi against Impossible level](evidence/sqli-impossible-security.png)



The request still appears in Kibana either way — the application stopped

leaking data, but the attempt remained visible in the logs.



\## Problems encountered and how they were solved



\- The original design used four VMs, which did not fit the subscription's

&#x20; 4-vCPU quota. The jumpbox was replaced with Azure Bastion, which does not

&#x20; consume vCPU quota, freeing capacity for the ELK VM.

\- An outdated Ansible image failed against the target's Python runtime

&#x20; (`ModuleNotFoundError: ansible.module\_utils.six.moves`). Rebuilt the

&#x20; control environment with a current Ansible release.

\- Filebeat 7.6.1 crashed on startup (`pthread\_create failed: Operation not

&#x20; permitted`) because its built-in seccomp filter predates a newer kernel

&#x20; syscall. Disabled seccomp for that agent as a documented trade-off.

\- Elasticsearch failed to allocate its configured heap on an undersized VM;

&#x20; resized the VM and capped the JVM heap explicitly instead of leaving

&#x20; defaults in place.

\- VMs without public IPs lost outbound internet access by default; added a

&#x20; NAT Gateway so they could still reach package and image repositories.



\## Not done / possible extensions



\- Automated alerting (Kibana's native alerting required a license tier not

&#x20; used here; ElastAlert2 is a viable free alternative)

\- A second web server behind the load balancer to demonstrate real failover

&#x20; (blocked by the same vCPU quota)

\- A web application firewall in front of the load balancer

\- Upgrading the stack to a current Elastic version



\## Repository layout



```

ansible/     playbooks used to deploy DVWA, ELK, Filebeat, Metricbeat

diagrams/    architecture diagrams

evidence/    screenshots referenced above

```



Inventory files and SSH keys are not included.


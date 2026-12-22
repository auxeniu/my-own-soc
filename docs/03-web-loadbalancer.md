# Web server and load balancer

## Design

A Standard Load Balancer exposes DVWA on port 80 through a public IP. The
backend pool contains the web VM, which has no public IP of its own.

| Setting | Value |
|---|---|
| Frontend | Public IP, static |
| Backend pool | vm-web-1 (private IP only) |
| Health probe | TCP, port 80 |
| Rule | 80 → 80, TCP |

The load balancer operates at layer 4 and does not rewrite the source IP,
so requests logged on the web server show the real client address. This
matters later for attack detection: the attacker's IP is visible end to
end, not replaced by the load balancer's address.

## Outbound internet access

VMs without a public IP in this environment do not get outbound internet
access by default. Without it, `apt` and Docker image pulls on the web and
SIEM VMs would fail. A NAT Gateway was attached to both the web and SIEM
subnets to provide outbound-only connectivity, separate from the load
balancer's inbound path.

## Verification

Health probe status was checked in the portal before and after DVWA was
deployed, confirming the backend only reports healthy once something is listening on port 80.

# Network and NSGs

## Design

One virtual network (`vnet-own-soc`, 10.0.0.0/16) split into three subnets,
each with a dedicated role and its own NSG:

| Subnet | CIDR | Purpose |
|---|---|---|
| snet-mgmt | 10.0.1.0/24 | administrative access |
| snet-web | 10.0.2.0/24 | web servers |
| snet-siem | 10.0.3.0/24 | SIEM (ELK) |

![Subnets](../diagrams/Az_subnets.png)

## Why segmentation

A single flat subnet means that compromising any one VM gives an attacker
network-level access to everything else. Splitting by role limits lateral
movement.

## Default rule that undoes segmentation if left unchecked

Every NSG ships with an implicit `AllowVnetInBound` rule (priority 65000),
which permits all traffic between resources in the same VNet. Left alone,
this rule defeats the purpose of having separate subnets. Each NSG in this
project adds an explicit `Deny-VNet-Inbound` rule at priority 4000, above
the implicit allow, so that only traffic matching an earlier, more specific
rule gets through.

![nsg-siem inbound rules](../diagrams/Az_nsg_siem_inboud_rules.png)
![nsg-mgmt inbound rules](../diagrams/nsg-mgmt-rules.png)

## Rule set, by subnet

**nsg-mgmt**
- Allow SSH (22) from my IP only
- Deny all other inbound from the VNet

**nsg-web**
- Allow SSH (22) from snet-mgmt
- Allow HTTP (80) from my IP
- Allow Azure Load Balancer health probes
- Deny all other inbound from the VNet

**nsg-siem**
- Allow SSH (22) from snet-mgmt
- Allow Kibana (5601) from my IP
- Allow Elasticsearch/Kibana (9200, 5601) from snet-web, so Beats agents can
  ship data and run setup
- Deny all other inbound from the VNet

## Verification

Network Watcher's IP flow verify was used to confirm that traffic from one
subnet to another is actually blocked where it should be.

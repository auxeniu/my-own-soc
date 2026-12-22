# Administrative access: from Jumpbox to Azure Bastion

## Initial design

The first version of this project used a dedicated jumpbox VM in
`snet-mgmt`, with a public IP restricted to my own IP address on port 22.
An Ansible control node ran inside a Docker container on the jumpbox, using
a separate SSH key pair to reach the other VMs.

![Jumpbox design](../diagrams/rg-own-soc-diagram.png)

Two separate key pairs were used on purpose: one for my own access to the
jumpbox, and a second one, stored only on the jumpbox, for Ansible to reach
the backend VMs. If the jumpbox were compromised, the attacker would get
the automation key but not my personal one.

## Why it changed

The subscription used for this project has a 4-vCPU regional quota. The
original design (jumpbox + web server + ELK, each with 2 vCPUs) used the
entire quota before the SIEM VM could even be created. Resizing to
1-vCPU VM sizes was not possible in this region/subscription, and
requesting a quota increase was not available on this subscription tier.

## Replacement

The jumpbox was removed and replaced with Azure Bastion (Developer tier),
which does not consume vCPU quota and does not require a public IP or open
port 22 on any VM. This freed enough quota to run the ELK VM.

Ansible playbooks were adjusted to run locally on each target VM
(`connection: local`) instead of from a central control node, since there
is no longer a single host to run them from.

![Final architecture](../diagrams/rg-own-soc.png)

## Trade-offs

- Azure Bastion Developer connects to one VM at a time, through the portal,
  with no file transfer.
- There is no longer a single place to run Ansible against multiple hosts
  at once; each VM configures itself.
- The authentication key used with Bastion needed to be a password-less RSA
  key in PEM format; an ed25519 key with a passphrase was rejected silently
  by the service during testing.

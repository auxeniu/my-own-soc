# ELK stack

## Components used

- **Elasticsearch** stores and indexes log data
- **Kibana** provides search, visualization, and dashboards
- **Logstash** was intentionally not started; Beats agents send data
  directly to Elasticsearch, and Logstash's processing was not needed for
  this setup

## Deployment

The `sebp/elk:761` Docker image runs Elasticsearch and Kibana on a VM sized
for the memory this stack needs (8 GiB). Two settings matter in practice:

- `vm.max_map_count` must be raised to at least 262144, or Elasticsearch
  fails to start.
- The JVM heap size was explicitly capped (`-Xms2g -Xmx2g`) rather than left
  on defaults, to avoid Elasticsearch trying to reserve more memory than
  the VM actually has.

## Issue: insufficient memory

The VM was initially sized with far less RAM than the stack needs.
Elasticsearch failed to start with
`os::commit_memory ... failed; error='Cannot allocate memory'`, since it
could not reserve the heap size requested. Resizing the VM to one with 8
GiB of RAM resolved it.

## Access

Kibana has no public IP route by default in this network; a public IP was
added directly to the ELK VM's network interface, restricted by NSG rule to
my own IP on port 5601 only. This is a deliberate trade-off for a lab
environment: Kibana on this version has no authentication and runs over
plain HTTP, acceptable only because access is restricted to a single known
IP.

![Kibana dashboard](../evidence/kibana1.png)

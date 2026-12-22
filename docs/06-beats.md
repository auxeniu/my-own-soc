# Filebeat and Metricbeat

## Purpose

Filebeat ships log files (Apache access/error logs for DVWA, plus system
and auth logs) to Elasticsearch. Metricbeat ships system and Docker metrics
on the same path. Both run on the web VM and send data directly to
Elasticsearch, matching the Elasticsearch version (7.6.1) to avoid index
template mismatches.

## Issue: agent crash on startup

Filebeat failed to start with:

```
runtime/cgo: pthread_create failed: Operation not permitted
SIGABRT: abort
```

The configuration itself was valid (`filebeat test config` passed). The
cause was the agent's built-in seccomp syscall filter, written for an older
kernel, rejecting a newer thread-creation syscall used by the current
Ubuntu kernel. This was resolved by explicitly disabling seccomp in the
agent configuration (`seccomp.enabled: false`). A
current Elastic release would not need this.

## Configuration

Filebeat modules enabled: `apache` (pointed at `/var/log/dvwa/`) and
`system` (syslog, auth). Metricbeat modules enabled: `system` and `docker`.

## Verification

```
filebeat test output
metricbeat test output
```

Both confirmed a working connection to Elasticsearch on port 9200. DVWA
traffic was then checked in Kibana Discover to confirm log events were
arriving with the expected fields (`source.address`, `url.original`,
`http.response.status_code`).

![Discover view](../evidence/kibana1.png)

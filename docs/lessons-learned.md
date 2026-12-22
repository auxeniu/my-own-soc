# Lessons learned

- **Quota planning matters before VM sizing.** A 4-vCPU regional quota
  looks generous until four 2-vCPU VMs are planned. Checking quota limits
  before designing the VM layout would have avoided a mid-project redesign.
- **A jumpbox is not the only way to restrict administrative access.**
  Azure Bastion achieved the same goal (no public SSH port on any VM)
  without consuming compute quota, at the cost of losing a single control
  node for running Ansible against multiple hosts at once.
- **Tool versions need to match across the whole chain, not just within a
  pair.** Ansible's control node needed to match the Python runtime on the
  targets; Filebeat's bundled seccomp filter needed to match the kernel it
  ran on. Pinning one version in isolation is not enough.
- **Default resource limits deserve a sanity check.** Elasticsearch's
  default heap configuration assumed more memory than the first VM size
  provided. Capping the heap explicitly, and not trusting defaults,
  avoided repeating the same failure after resizing.
- **A mitigation should be tested.** DVWA's "High" security
  level looks like a fix but does not stop UNION-based SQL injection.
  Testing the exploit again after applying a mitigation caught this before
  it was reported as resolved.
- **Logging should be verified independently of whether the attack
  succeeds.** The SQL injection attempt was visible in Kibana both when it
  leaked data and when it did not, which is the behavior expected of
  detection: it should not depend on the attacker's success.

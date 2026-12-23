Apache CloudStack Kubernetes Provider Changelog
====

Unreleased
---

### Features

- feat(deps): Update K8s deps to v0.37.4 for K8s 1.37 support

v1.11.2 (2026-12-23)
---

### Dependencies

- Updated K8s deps to v0.36.8
- Bump azure/setup-helm from 5.0.1 to 5.1.0
- Bump helm/kind-action from 1.15.1 to 1.15.2
- Bump helm/chart-releaser-action from 1.7.0 to 1.9.0

### Maintenance

- Skip the PR check and release workflow for chart-only changes
- Bump Helm chart to v1.9.1 for CCM release v1.11.1

v1.11.1 (2026-10-27)
---

### Dependencies

- Updated K8s deps to v0.36.5
- Bump helm/chart-testing-action from 2.8.0 to 2.9.0
- Bump helm/kind-action from 1.15.0 to 1.15.1

### Maintenance

- Remove unneeded replace directives for indirect K8s deps
- Group Dependabot updates
- Bump Helm chart to v1.9.0 for CCM release v1.11.0

v1.11.0 (2026-10-08)
---

### Features

- Protect the CloudStack API from request storms at CCM startup (rate limiting, throttle backoff with Retry-After support, VM cache)
- Do not resend LB assign/remove jobs that are still running
- Log VM cache settings at startup and cache hits at V(4)

### Bug Fixes

- Switch the LB rule in place when the proxy protocol is toggled
- Release the LB IP when deleting the rules timed out
- Only report orphaned IPs that the CCM took over, and never NAT IPs
- Count a node that matches a VM by its ProviderID as matched
- Compare node creation time with the VM list fetch time in whole seconds

### Maintenance

- Bump Helm chart to v1.8.0 for CCM release v1.10.0

v1.10.0 (2026-09-21)
---

### Dependencies

- Updated K8s deps to v0.36.4
- Updated testify to v1.12.1
- Bump actions/checkout from 6 to 7
- Bump actions/setup-go from 6 to 7
- Bump actions/setup-python from 6 to 7
- Bump azure/setup-helm from 5.0.0 to 5.0.1
- Bump helm/kind-action from 1.14.0 to 1.15.0

### Testing

- Add unit tests for GetLoadBalancer and UpdateLoadBalancer
- Enable the race detector in the Makefile test target

### Maintenance

- Run lint and tests before pushing release images
- Replace archived release actions with softprops/action-gh-release
- Limit Dependabot gomod updates to direct dependencies

v1.9.0 (2026-08-27)
---

### Features

- feat(deps): Update K8s deps to v0.35.8 for K8s 1.36 support

### Maintenance

- chore(build): Update to Go 1.26 / golangci-lint v2.13.1

### Dependencies

- Bump azure/setup-helm from 4.3.1 to 5.0.0
- Bump helm/kind-action from 1.13.0 to 1.14.0
- Bump helm/chart-testing-action from 2.7.0 to 2.8.0
- Bump docker/login-action from 3 to 4
- Bump docker/setup-buildx-action from 3 to 4

v1.8.1 (2026-04-13)
---

### Dependencies

- Rollback cloudstack-go to v2.17.1

v1.8.0 (2026-04-08)
---
### Features

- feat: K8s 1.35 Support and K8s Dependencies update to v0.34.3
- feat(lint): Update golangci-lint to 2.7.2

v1.7.1 (2026-03-20)
---

### Bug Fixes

- Filter LB rules by name prefix in getLoadBalancerByID
- Default to TCP protocol when proto empty

v1.7.0 (2026-03-05)
---

### Features

- Add load-balancer-id and network-id annotations with ID-based lookup
- Make load balancer address annotation user-settable with keep-ip support
- Clean up load balancer annotations in EnsureLoadBalancerDeleted

### Bug Fixes

- Prevent public IP orphaning under partial failure conditions
- Validate target IP before tearing down existing load balancer
- Address multiple bugs found during code audit
- Enable gosec and wrapcheck linters and fix issues

### Refactoring

- Remove live IP reassignment support from load balancer

### Dependencies

- Updated K8s deps to v1.33.9
- Updated mock to v0.6.0, testify to v1.11.1

### Maintenance

- Move documentation to docs/ folder and update README
- Rename CHANGES.md to CHANGELOG.md and add missing releases
- Remove unused scripts (get_kubernetes_deps.sh, performrelease.sh)

v1.6.2 (2026-02-20)
---

### Bug Fixes

- Reconcile host membership in EnsureLoadBalancer for existing rules

### Maintenance

- Updated golangci-lint to v1.64.8

v1.6.1 (2026-02-16)
---

### Bug Fixes

- Associate specific LB IP when defined in the service spec
- Fix LB reconciles during node rollouts

v1.6.0 (2025-10-29)
---

### Dependencies

- Updated K8s deps to v1.33.3

v1.5.0 (2025-07-30)
---

### Dependencies

- Updated K8s deps to v1.32.7

v1.4.0 (2025-05-08)
---

### Features

- Implement KEP-1860 - support for LoadBalancerIPMode

### Bug Fixes

- Correct Dockerfile and add new GitLab CI step

### Dependencies

- Updated K8s deps to v1.31.8

### Maintenance

- Add lint make target, golangci-lint installation, and lint fixes
- Add lint step to GitHub Actions workflow

v1.3.0 (2024-10-15)
---

### Dependencies

- Updated K8s deps to v1.30.5

v1.2.1 (2024-10-02)
---

### Bug Fixes

- Default to allow-all if no allowed CIDRs are defined

v1.2.0 (2024-09-24)
---

### Features

- Add support for LoadBalancerSourceRanges annotation and better LB rule names
- Add an event recorder to emit events on Service objects to inform or warn users

### Bug Fixes

- Fix panic when listVirtualMachines returns VMs without NICs
- Improve logging

### Dependencies

- Updated K8s deps to v1.29.9
- Updated to Go 1.22

v1.1.0 (2024-05-10)
---

### Features

- Use structured logging and klog.KObj

### Bug Fixes

- Make sure all the required functions for the cloudprovider interfaces are implemented
- Release loadbalancer IP even if it is Spec.LoadBalancerIP
- Set provider name and disable route controller

### Refactoring

- Move cloud package into subdir cloudstack

### Dependencies

- Updated K8s deps to v1.29.4
- Updated cloudstack-go to v2.16.0, testify to v1.9.0

v1.0.1 (2024-03-22)
---

### Dependencies

- Updated Kubernetes deps to v1.26.15 to resolve a moderate level security issue in protobuf (CVE-2024-24786)

v1.0.0 (2024-03-13)
----

This is the first release of the CloudStack Kubernetes Provider.

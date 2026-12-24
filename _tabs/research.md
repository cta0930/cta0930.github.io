---
title: Research
icon: fas fa-shield-alt
order: 0
---

This is a collection of practical defensive engineering notes: how controls are built, how they are tested, and how their results can be interpreted. Lab observations and fictional reference environments are distinguished from production evidence.

## Start here

### Identity and cloud security

- [Microsoft Entra ID and Intune: device-compliance rollout]({{ '/posts/entra-intune-zero-trust-device-management/' | relative_url }}) — Plan and validate device compliance in a fictional Microsoft 365 environment.

### Detection and threat intelligence

- [End-to-end home lab SOC]({{ '/posts/end-to-end-soc-dshield-suricata-wazuh/' | relative_url }}) — Follow telemetry from sensors through collection and indexing to investigation.
- [Suricata validation on OPNsense]({{ '/posts/opnsense-suricata-ids-ips-validation/' | relative_url }}) — Establish a monitoring baseline before making enforcement changes.
- [Wazuh standalone deployment]({{ '/posts/wazuh-docker-standalone-setup/' | relative_url }}) — Build a reproducible reference for log aggregation and alerting.
- [OpenCTI standalone deployment]({{ '/posts/opencti-docker-standalone-setup/' | relative_url }}) — Organize threat intelligence and validate connector workflows.

### Network and infrastructure defense

- [OPNsense VLAN firewall validation]({{ '/posts/opnsense-vlan-firewall-validation/' | relative_url }}) — Check expected allowed and denied network paths rather than relying on configuration alone.
- [WireGuard remote-access troubleshooting]({{ '/posts/wireguard-opnsense-remote-access-troubleshooting/' | relative_url }}) — Validate authorized remote connectivity in a home lab.
- [Hardening a Docker-based security server]({{ '/posts/docker-security-infrastructure-hardening/' | relative_url }}) — Review container and host safeguards with reproducible checks.
- [AdGuard DNS enforcement validation]({{ '/posts/adguard-dns-enforcement-standalone-setup/' | relative_url }}) — Verify a lab DNS enforcement policy.

## Find more

Browse the [complete article archive]({{ '/archives/' | relative_url }}) or the [separate CTF and training-lab archive]({{ '/ctf-archive/' | relative_url }}).

This portfolio is a technical research resource. For business security consulting and practitioner resources, visit [CTC Cybersecurity](https://ctccybersecurity.com/), [CTC's digital field guides](https://ctccybersecurity.myshopify.com/), [Medium articles](https://medium.com/@ctilley0930), or [CTC Cybersecurity on LinkedIn](https://www.linkedin.com/company/ctc-cybersecurity/).

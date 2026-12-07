# QA golden configs – NCP 2.1 Golden Config drift

One folder per fabric. Pick the folder with the chat's path template.

| Folder | Fabric | Controller | Path template |
|---|---|---|---|
| ai-one-center/ | AI one center (Cisco-Nexus-Switch3048-*) | 10.20.11.3 (connector nexus-r20-64501) | ai-one-center/{hostname}.cfg |
| engineering/ | Nexus_Lab_Classic_Engg (cisconx-engai-*) | ND-ENG 10.4.4.8 | engineering/{hostname}.cfg |
| sonic-lab/ | SONiC Leaf-2 / Spine-1 (10.4.6.12/13) | - | sonic-lab/{hostname}.cfg |

- Deliberately missing (for "No golden config" tests): Cisco-Nexus-Switch3048-Spine2 (only as 10.20.11.205.cfg, for the {ip} template) and cisconx-engai-spine02.
- Source: dev repo AvizNetworks/ncp-golden-config-sonic-lab, branches nexus-golden and nexus-engg-golden. Secrets are masked (<hmac:...>).
- dev-reference/ = dev's role files (leaf.cfg, spine.cfg), not used by 2.1.

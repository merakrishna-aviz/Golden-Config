# Golden configs (SONiC fmcli) for the PNCP-244 drift POC

- `golden/<role>.cfg`: intended config per role (fmcli `show running-config` format)
- `inventory.yml`: device → role
- `rules/sonic_fmcli.yml`: normalise/ignore rules for device-specific lines

NCP reads this repo at a pinned commit and diffs each device's running config (pulled via ONES) against its role golden.

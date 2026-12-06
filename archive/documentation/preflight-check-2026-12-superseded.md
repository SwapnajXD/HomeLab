# Olympus HomeLab V2 read-only pre-flight audit

**Audit date:** 2026-12-06 (Asia/Kolkata). The initial repo audit made no changes other than creating this report. The operator subsequently pasted read-only Apollo, Athena and Hermes output; findings below reflect that output. Checks missing from the pasted output remain UNKNOWN.

Status meanings: **PASS** means direct current evidence meets the check; **FAIL** means evidence shows a problem; **UNKNOWN** means unavailable or not safely checked. Repository checks use current tracked/untracked file inspection as specified below.

## Summary

| Check ID | Status | One-line finding |
|---|---|---|
| A1 | PASS (backup jobs) / UNKNOWN (integrity and restore) | Dec 6 post-repair VM 101 and 102 snapshot backups both completed successfully; each archive is about 5.9G. Compression tests and restore tests were not run. |
| A2 | PASS | `Storage` active and mounted on SATA at 33% filesystem use with 148G available. |
| A3 | UNKNOWN | NVMe SMART passed; SATA SMART remains unchecked because the pasted command used `/dev/sdX`; kernel output includes CPU initialization, GPU UCSI and USB errors. |
| A4 | FAIL | Neither VM has a functioning guest agent: VM101 is enabled but guest-ping timed out in both scheduled backups; VM102 has no agent setting. |
| A5 | PASS | `qm list` has QEMU VMs 101 and 102; `pct list` produced no entries. VM 101 archive is `vzdump-qemu`, while old LXC-101 backups remain. |
| A6 | PASS | Apollo has 15Gi reported; VM allocations total 6 vCPU and 8192 MiB, plus 8Gi swap. Athena allocation is 2 vCPU/2Gi; Hermes 4 vCPU/6Gi. |
| A7 | UNKNOWN | Artemis filesystem capacity unavailable; no Artemis output supplied. |
| B1 | FAIL | Apollo reports VE 9.2.0 / pve-manager 9.2.20 and kernel 7.0.14-19-pve; Hermes K3s matches docs; Athena's disk incident is repaired and telemetry containers are now Up. |
| B2 | PASS (sampled) | Prometheus `up` query returned eight series with value 1, including `probes`; this is a point-in-time target check. |
| B3 | FAIL | Apollo VE/manager/kernel and Hermes K3s versions confirmed; Athena has 2 vCPU/2Gi, contrary to docs calling resources not supplied. |
| B4 | PASS | Active-tree search shows Terraform provisioning only planned and Telegram alerting described as historical/pending; neither active implementation is present in current repo files. |
| C1 | FAIL | `pve-firewall status` reports disabled; wildcard SSH, Proxmox web and rpcbind listeners exist with ACCEPT policies; no Hestia DNAT rules appeared. |
| C2 | UNKNOWN | Hermes 6443 listens on wildcard IPv4/IPv6; the VM bridge has no physical port and Apollo showed no DNAT, so external reachability is unestablished. |
| C3 | UNKNOWN | Athena 61208/12345 bind wildcard; Hermes 12345 is Tailscale-bound. The private bridge and no-DNAT evidence do not establish internet exposure; 4566/3100 were absent during the outage. |
| C4 | UNKNOWN | `gitleaks` was not found on PATH; broad Git-history grep was inconclusive. |
| C5 | FAIL | Current docs publish Tailscale IPs and a Wi-Fi interface name that encodes the adapter MAC without separators. Identifiers are redacted in this report. |
| D1 | PASS | Both VMs have onboot=1; Hermes startup up=60, Athena up=120. |
| D2 | PASS | `timedatectl` reports synchronized on Apollo, Athena and Hermes; `chronyc` is installed only on Apollo. |
| D3 | PASS / FOLLOW-UP | Athena LV is 30G; root is 15G used, 14G available (52%). Latest `docker ps` shows Prometheus, Grafana and Loki Up for 24 minutes. Hermes root is 44% used. Retention flags unavailable. |
| D4 | UNKNOWN | Pasted lspci output was broad and did not isolate GPU endpoint LnkCap/LnkSta; reported root-port lines include Gen1 x8. Need targeted GPU/device-parent output; load state not specified. |
| D5 | UNKNOWN | Firewall script and systemd unit contents unavailable; the old report only describes an earlier retry loop. |
| E1 | PASS | Allocated totals: 6 vCPU and 8GiB RAM on Apollo’s 16GiB host; 10 vCPU threads remain unallocated (host CPU total 8 cores/16 threads per existing inventory). |
| E2 | PASS | `kubectl top node` works: Hermes 71m CPU (1%), 2074Mi memory (35%). |
| F1 | FAIL | Required active reproducibility exports are missing; only placeholders/readmes and historical archived samples exist. |

## Phase 0.5 — Stabilize Athena

Athena's root cause was disk exhaustion on an LV that had not been extended: the 32G virtual disk had a 30G partition, a 15G root LV and 15G free in `ubuntu-vg`; Prometheus/Loki reported `no space left on device`, Grafana reported database/disk full, and all three showed `OOMKilled=false`. The LV and filesystem were expanded online to 30G, leaving 14G free. A post-fix Prometheus `up` query returned eight series with value 1, Loki's labels endpoint responded, and the latest `docker ps` shows Prometheus, Grafana and Loki Up for 24 minutes. Athena remains at 2GiB RAM; evidence does not point to OOM. Both VMs now have successful post-repair Dec 6 backup jobs. Compression integrity of those new archives has not been tested. Dashboard/data-source loading, current Hermes log arrival, retention, and alerting/heartbeat remain follow-ups.

Remaining ordered work: (1) verify Grafana dashboards/data sources and recent Hermes log arrival; (2) inspect Loki/Prometheus retention settings and plan disk alert/external heartbeat; (3) determine the outage window from filesystem metrics and write the incident timeline. Restore testing is not planned per operator preference. Keep Athena at 2GiB unless new evidence indicates memory pressure. Decide whether to retain VM100 copies; identify LXC101 archives before any restore.

| Diagnostic | Command / status | Result and evidence |
|---|---|---|
| Athena block/LVM layout | `lsblk`; `sudo vgs`; `sudo lvs`; `sudo lvextend -r ...`; `df -h /` — PASS after repair | Initially 32G disk, 30G partition, root LV 15G and VG free 15G. LV/filesystem then expanded to 30G; root now 15G used, 14G available (52%). |
| Container state | `docker ps -a`; `docker ps --format ...`; `docker inspect ...` — PASS (sampled) | Latest `docker ps` shows Prometheus, Grafana and Loki Up for 24 minutes; all five other containers are Up, with cAdvisor healthy. Earlier inspect showed restart counts 78/78/77; the 24-minute running status confirms they remained up well beyond the prior ten-minute stability interval. |
| Prometheus logs | Pre-fix `docker logs --tail 30 prometheus` — FAIL (historical) | Before LV expansion, `queries.active` failed to write with `no space left on device`; post-fix logs showed WAL checkpoint/compaction and the requested last-10-minute log query had no output. |
| Loki logs | Pre-fix `docker logs --tail 30 loki` — FAIL (historical) | Before LV expansion, scratch directory creation failed from no space. Post-fix Loki started and rejected old Oct 11/12 log entries as too old (cutoff Nov 29). |
| Grafana logs | Pre-fix `docker logs --tail 30 grafana` — FAIL (historical) | Before LV expansion, database-full/rollback errors; post-fix logs reported modules healthy and HTTP listener, with a plugin-update permission error. |
| OOM/restarts | `docker inspect ...` — PASS for no OOM | `OOMKilled=false`; restart counts rose from 66/66/65 to 78/78/77, then latest sample shows running/exit 0 with those counts. The sample interval was not recorded. |
| Docker storage | `docker system df` — PASS | Images 3.987GB (129.8MB reclaimable); volumes 4.221GB, none reclaimable; containers 3.183MB. Do not infer safe pruning from image reclaimability. |
| Large directories | `sudo du -xh / --max-depth=2 ...` — PASS | `/var/lib` 8.7G; `/var/log` 809M; total root 15G. |

### Recovery evidence after LV extension

Operator pasted `lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv`: the LV grew from 15GiB to 30GiB and online `resize2fs` completed. `df -h /` reported 30G total, 15G used, 14G available (52%). This is a successful storage repair.

The first check after LV expansion still listed Prometheus, Grafana and Loki as restarting; counts reached 78/78/77 and all were `OOMKilled=false`. A Prometheus query returned eight `up` series, all value `1`, including `probes`. Loki's labels endpoint returned `container`, `host`, and `service_name`. The later `docker ps` sample shows Prometheus, Grafana and Loki Up for 24 minutes, confirming they stayed running beyond the earlier ten-minute interval. Labels alone do not prove current Hermes logs are arriving; check recent Hermes streams in Grafana Explore.

Loki logs show its HTTP server starting on port 3100, then repeated old log entries (dated 2026-10-11/12) rejected as “timestamp too old”; the oldest acceptable timestamp was 2026-11-29. This confirms Loki is rejecting backlog entries, not that no logs are arriving. Grafana logs report “All modules healthy” and HTTP listener startup, plus an Elasticsearch plugin update failure due to permission denied; check whether dashboards and data sources load. Prometheus logs show WAL checkpoint/compaction. Verify current Hermes log receipt and Grafana UI; the outage interval is not yet established.

Backup schedule evidence from Apollo: `/etc/pve/jobs.cfg` has enabled monthly all-guest snapshot backup to `Storage`, compression zstd. `pvescheduler` logs show successful Oct 1 and Nov 1 runs for QEMU VMs 101 and 102; VM101 QGA ping timed out on both, but backups completed. The output contains no Dec 1 run. `repeat-missed 0` is set. On Dec 6 the operator ran a manual snapshot backup for VMs 101 and 102. Both completed successfully: VM101 archive `vzdump-qemu-101-2026_12_06-10_44_29.vma.zst` (~5.87GB), finished 10:45:34 IST; VM102 archive `vzdump-qemu-102-2026_12_06-10_45_34.vma.zst` (~5.85GB), finished 10:46:38 IST. The logs report 57% and 56% sparse zero data respectively. VM101's log says its configured guest agent was not running, so filesystem freeze was skipped; VM102 had filesystem freeze disabled in VM options. These are post-repair recovery points. Their new archives have not been independently checked with `zstd -t`, and no restore drill was performed per operator preference. Same-host backups cannot protect against Apollo/storage failure. Monthly cadence leaves a long recovery point gap; weekly scheduling and pruning are future decisions, not completed changes.

## Blockers before Phase 1

Remaining A blockers/unresolved items: A3 SATA SMART and interpretation of kernel errors, and A7 Artemis disk capacity. A1 now has successful post-repair local backup jobs for VMs 101 and 102 on Apollo Storage, but their archive compression integrity and restore behavior are untested, and there is no off-host copy evidence. Six VM100 backups remain despite README text saying they were removed. Three LXC101 archives coexist with QEMU VM101 backups; confirm identity before any restore. A2 shows available space. A4 guest agents are not functioning on either VM. A6 reports current VM allocations from `qm list`/configs.

| Check | Command(s) requested / status | Raw result summary and evidence |
|---|---|---|
| A1 | Dump listing; `pvesm list Storage`; backup job output — PASS for job completion; UNKNOWN for integrity/restore | Dec 6 post-repair snapshot jobs completed successfully for VM101 and VM102. Archives are approximately 5.9G each; logs report 57%/56% sparse zero data. New archives were not tested with `zstd -t`, and no restore test was performed. The earlier 10:17 VM102 archive passes `zstd -t` but predates the repair. Six VM100 QEMU and three LXC101 archives also remain. All shown backups are on Apollo Storage; no off-host copy was evidenced. |
| A2 | `pvesm status`; `df -h /mnt/pve/Storage`; `mount  grep Storage` — PASS | Storage active; `/dev/sda1` ext4, 229G total, 70G used, 148G available (33%); mounted read-write. |
| A3 | NVMe `smartctl -H`; SATA SMART; `dmesg` filter — UNKNOWN | NVMe SMART overall PASSED. SATA command used `/dev/sdX` and failed “No such device”; actual SATA disk listed as `/dev/sda`, so SATA health is UNKNOWN. dmesg includes `amd_pstate` initialization failures (CPU0-15), NVIDIA UCSI/I2C timeout, and repeated USB descriptor/device errors. |
| A4 | `qm config 101/102`; scheduler logs — FAIL | VM101 has `agent: enabled=1`, but guest-ping timed out on Oct 1 and Nov 1 backup runs; VM102 has no `agent` line. |
| A5 | `qm list`; `pct list`; backup names — PASS | VMs 101 Hermes and 102 Athena running; pct list empty. VM101 QEMU backups (Oct/Nov) coexist with old LXC101 backups (Jul-Sep), a potential restore identity/clash hazard; VM100 archives are historical. No restore operation was attempted. |
| A6 | `free -h`; `qm list`; `qm config 101/102` — PASS | Apollo `Mem: 15Gi`, 6.8Gi used, 8.5Gi free, 8.7Gi available; swap 8Gi unused. VM101 4 cores/6144MiB; VM102 2 cores/2048MiB; no balloon line shown. |
| A7 | `df -h` on Artemis — UNKNOWN | Artemis was outside the three supplied SSH host targets and no endpoint was given. |

## Doc corrections needed

These are proposed reconciliations, not edits. Exact line references below are from the current checkout; host observations come from operator-pasted read-only command output.

| File / line | Evidence or conflict | Proposed text |
|---|---|---|
| `docs/infrastructure.md:21` | Live `pveversion -v` confirms `proxmox-ve 9.2.0` and `pve-manager 9.2.20`; `9.2.2` appears for `libpve-common-perl`, not Proxmox VE. | “Live Apollo output on 2026-12-06: Proxmox VE 9.2.0, pve-manager 9.2.20, kernel 7.0.14-19-pve. Earlier VE 9.2.2 account is superseded.” |
| `docs/infrastructure.md:9-12,15` | Athena “Not supplied” resource fields are superseded by Apollo VM102 config: 2 vCPU, 2GiB RAM, 32GiB disk. Hermes config confirms its 4 vCPU/6GiB/32GiB figures. | Add Athena `2 vCPU / 2 GiB RAM / 32 GiB disk (checked 2026-12-06)` and mark Hermes allocation checked on that date. Leave Athena at 2GiB; evidence supports disk exhaustion rather than OOM. |
| `README.md:47` | “A retained recovery point for VM 102 is not established” is contradicted by local VM102 backup files dated Oct 1 and Nov 1; off-host copy and restore integrity are still unproven. | “Apollo Storage contains local VM102 backups dated 2026-10-01 and 2026-11-01; no off-host copy or restore test is established.” |
| `README.md:47` | README says migration backups and VM100 disk were removed, but six VM100 backup files are listed on Storage. | “VM100 disk was removed after verification; six VM100 backup archives remain on Storage pending a retention decision.” |
| `docs/architecture.md:8` | Eight containers are visible; latest check shows Prometheus, Grafana and Loki Up. Prometheus `up` query returned eight series, all 1. | “VM 102; eight containers listed. At the 2026-12-06 recovery check the core services were Up and Prometheus returned eight `up` series with value 1.” |
| `README.md:45` | Current Prometheus `up` query returned eight series, all with value 1, including `probes`; this is a point-in-time result. | “At the 2026-12-06 check, Prometheus returned eight `up` series with value 1, including the external `probes` job.” |
| `docs/networking.md:32,38-40` | Hermes 6443 and selected Athena services bind wildcard. The VM bridge has no physical port and Apollo showed no DNAT, so external reachability is unproven. | “Socket output on 2026-12-06 showed wildcard binds for Hermes 6443 and selected services. Apollo showed no DNAT and the VM bridge has no physical port; public reachability was not tested.” |
| `docs/networking.md:8,13-16,25-30` | Publishes Wi-Fi interface name and tailnet addresses. Requested public-identifier audit flags this exposure. Identifiers are intentionally not repeated here. | Replace identifiers with placeholders such as `<redacted-interface>` and `<tailnet-IP>` in a public copy; preserve actual values only in access-controlled operational notes. |
| `docs/architecture.md:19,43-45` | Publishes WAN addressing and tailnet addresses, with same exposure. | Replace host/tailnet identifiers with role labels or placeholders in a public copy. |
| `docs/networking.md:32,36,38-40` | Describes API reachability, interface/configuration, and listeners as previously verified, not audited now. | Add “reported on 2026-10-09; not rechecked in this pre-flight” to prevent readers treating these as current audit results. |

Hermes “last recorded” figures match the pasted Apollo configuration. Athena’s resource row needs the 2 vCPU / 2 GiB / 32 GiB allocation added. Prometheus has eight `up` series; this count is independent of the eight Athena containers. The latest sample confirms the core services running, while stability over a known interval and dashboard/log checks remain pending.

### Telegram and Terraform implementation search

Command: `rg -n -i 'telegram|terraform' --glob '!archive/**' --glob '!docs/history/**' --glob '!screenshots/**' --glob '!*.png' .` plus `git grep` over tracked files. A separate `git log -p --all` scan was used for C4.

Result: current content mentions Terraform in `terraform/README.md`, roadmap and planning docs, but active Terraform infrastructure code is absent; Terraform examples are only under `archive/v1/terraform/`. Telegram appears in alerting diagrams and historical/pending statements; no current Telegram integration/configuration is present in active files. This aligns with `docs/resume-claims.md:17,19` and `docs/operations.md:36`. PASS for the requested implementation-vs-mention classification: **mentioned/planned or historical, not established as active implementation**.

## Security findings (ordered by severity)

1. **Medium — Apollo host firewall disabled.** `pve-firewall status` returned `Status: disabled/running`; iptables showed default ACCEPT policies. SSH 22, PVE web 8006 and rpcbind 111 listen wildcard. The VM bridge has no physical port and no Hestia DNAT appeared, but LAN/Tailscale access remains. Review allow rules for 22/8006 before enabling; determine whether rpcbind is needed.
2. **Low — Hermes K3s API wildcard bind; public exposure unproven.** Hermes `ss` shows wildcard 6443. The private bridge has no physical port and Apollo showed no DNAT; tailnet access is intended. Document listener scope separately from public reachability.
3. **Low — other wildcard service binds.** Athena 61208/12345 and Hermes 3000/8080/9100/10250 show wildcard binds. With private bridge/no-DNAT evidence, external exposure is unproven; tailnet access may be intentional. Identify the process behind Hermes port 3000 (Docker labels Codexa). During recovery Loki opened port 3100 but rejected October backlog timestamps.
4. **Low to medium — public identifier disclosure (FAIL).** Current docs publish Tailscale IPs and a Wi-Fi interface name encoding the adapter MAC without colons. Tailscale IPs disclose limited information; the encoded MAC is the primary concern. Identifiers are redacted here.
5. **Unknown — repository secret history.** `command -v gitleaks` returned no executable. Git-history grep was inconclusive; no candidate values are reproduced and a reliable secret scan remains outstanding.

## Reliability and capacity checks

| Check | Command(s) / status | Raw result summary and evidence |
|---|---|---|
| D1 | `qm config 101/102` — PASS | Both `onboot: 1`; Hermes `startup: up=60`, Athena `startup: up=120`. |
| D2 | `timedatectl`; `chronyc tracking` — PASS | All three hosts report synchronized. Chrony tracking succeeded on Apollo; command is unavailable on Athena and Hermes. |
| D3 | `df -h` on Athena/Hermes; Prometheus/Loki data directory sizes and retention flags — PASS / UNKNOWN | Athena LV/filesystem is 30G with 15G used, 14G available (52%); latest status reports Prometheus/Grafana/Loki Up. Hermes `/` is 30G, 13G used, 16G available (44%). Data-directory sizes/retention flags were not included. |
| D4 | `lspci -vv | grep -A20 -B5 -i 'VGA\|3D controller'` — UNKNOWN | Output contains GPU endpoint but grep context did not include its Express capability lines. The immediately associated root-port/bridge shows LnkCap 8GT/s x16, LnkSta 2.5GT/s x8. Requires targeted read to confirm exact endpoint link; load state not specified. |
| D5 | Firewall script and systemd unit `cat` — UNKNOWN | Not included in pasted commands/output. Existing `docs/networking.md:19` describes a previously reported retry loop, not current file contents or Restart setting. |
| E1 | `qm list`; `free -h`; `qm config 101/102` — PASS | Guest allocations sum to 6 vCPU and 8192MiB RAM. Apollo reports 15Gi RAM available to OS (`free -h`; installed total previously documented as 16GiB). |
| E2 | `kubectl top node` — PASS | Hermes node reports 71m CPU (1%) and 2074Mi memory (35%), showing metrics-server response. |

## Reproducibility inventory

Repository command: `rg --files --hidden infrastructure docker`. Active configs are considered present only if an implementation file exists outside `archive/`; README placeholders do not count as configs.

| Requested artifact | Status | Evidence |
|---|---|---|
| Athena `docker-compose.yml` | Missing | Only `infrastructure/athena/README.md`; `docker/telemetry/README.md` documents pending export. Historical compose is under `archive/v1/`. |
| `prometheus.yml` | Missing active config | Only `infrastructure/athena/prometheus/README.md` and `alert.rules.yml`; old scrape config exists under `archive/v1/docker-compose/telemetry/prometheus/`. |
| Loki config | Missing | No active Loki config file in `infrastructure/` or `docker/`. |
| Alloy config | Missing | No active Alloy config file. |
| Grafana provisioning | Missing | No active provisioning directory/files found. |
| Apollo interfaces | Missing current export | `archive/v1/configs/apollo/interfaces.backup` is historical only. |
| Apollo firewall script | Missing current export | No active firewall script in repo; only README/documentation and a journal note. |
| Hermes netplan | Missing current export | No active netplan YAML in repo. |
| K3s `config.yaml` | Missing current export | No active K3s config YAML in repo. |

## Things not checked and why

- Artemis filesystem capacity remains unknown because no Artemis address or output was supplied.
- Apollo SATA SMART was not successfully checked: the pasted command used placeholder `/dev/sdX`; `lsblk` identifies the SATA disk as `/dev/sda`.
- GPU link state remains unresolved from the broad grep output; it did not include GPU endpoint LnkCap/LnkSta. The output also did not state whether the link was read at idle.
- Initial Prometheus targets endpoint request during outage returned empty. After repair, the `up` query returned eight series, all value `1`, including `probes`; this supersedes the earlier pre-scrape UNKNOWN observation.
- Prometheus/Loki data directory sizes and retention flags were not included. Firewall script and unit contents were not included.
- `chronyc` was not installed on Athena or Hermes; their `timedatectl` output reported synchronized and NTP active.
- The LV extension is complete. A later Athena `docker ps` showed Prometheus/Grafana/Loki Up for 24 minutes. Post-repair snapshot backup jobs for VMs 101 and 102 both completed successfully on Dec 6; their new archives were not separately compression-tested and no restore drill was performed, per operator preference. Still check Grafana dashboards/data sources, current Hermes log arrival, retention, and alerting/heartbeat. Record outage dates once established.
- Gitleaks remains unresolved; install/run it only in a separate authorized security scan because the audit forbids package installation.
- No repo files other than this report were changed. The working tree already contained unrelated modified files and untracked `docs/resume-claims.md` and `portfolio-export/`; they were left untouched.
# Superseded preflight snapshot

This is the original December 2026 point-in-time audit, preserved without rewriting its historical findings. Later evidence supersedes several statuses, including Athena disk capacity/recovery, current telemetry health, backup archive integrity, and Hermes Alloy log delivery. Use the current guides and incident records for the reconciled status.

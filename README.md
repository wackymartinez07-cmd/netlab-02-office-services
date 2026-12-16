# Office onboarding: DHCP, DNS and an intranet

New desks should reach the office intranet without a technician entering IP settings. R1 leases addresses on one untagged LAN, reserving .1 through .20 for infrastructure. SRV1 answers DNS and serves the intranet.

**Observed outcome.** PC1 renewed 10.2.10.22 and PC2 held 10.2.10.21. Both received gateway .1 and DNS .10, resolved `intranet.office.test` and loaded `netlab-02-SRV1`. After reopening, both clients leased addresses again and the order reversed.

[Cisco’s small-branch case study](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/cisco-sdwan-casestudy-smallbranch.html) provides the office context. [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131.html) describes DHCP lease acquisition and renewal.

## Reading the topology

![PC1 and PC2 connect to SW1 alongside the DNS and HTTP server. R1 supplies the default gateway and DHCP pool.](evidence/topology.png)

PC1 and PC2 connect to SW1 alongside the DNS and HTTP server. R1 supplies the default gateway and DHCP pool.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0 10.2.10.1/24 | — |
| PC1 | F0 10.2.10.11/24 (staging only) | 10.2.10.1 |
| PC2 | F0 10.2.10.12/24 (staging only) | 10.2.10.1 |
| SRV1 | F0 10.2.10.10/24 | 10.2.10.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | SW1 G0/1 | straight |
| SW1 F0/1 | PC1 F0 | straight |
| SW1 F0/2 | PC2 F0 | straight |
| SW1 F0/3 | SRV1 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/). Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. Python derives the address plan with strict IPv4 network arithmetic. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (5 devices, 4 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-02-SRV1</body></html>"}}
pt_server_dns {"device":"SRV1","enable":true,"records":[{"name":"intranet.office.test","type":"A","value":"10.2.10.10"}]}
pt_host_ip_config {"device":"PC1","mode":"dhcp","wait_dhcp_s":30}
pt_host_ip_config {"device":"PC2","mode":"dhcp","wait_dhcp_s":30}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports plus the two confirmed DHCP leases replacing the staging addresses. Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_host_command {"device":"PC1","command":"ipconfig /renew"}
pt_read_dhcp_leases {"device":"R1"}
pt_host_command {"device":"PC1","command":"ipconfig /all"}
pt_host_command {"device":"PC1","command":"nslookup intranet.office.test"}
pt_web_browser {"device":"PC1","url":"http://intranet.office.test"}
pt_host_command {"device":"PC2","command":"ipconfig /all"}
pt_host_command {"device":"PC2","command":"nslookup intranet.office.test"}
pt_web_browser {"device":"PC2","url":"http://intranet.office.test"}
pt_read_routes {"device":"R1"}
```

Compare both clients with the router bindings; do not require a particular lease order. On reopening, advance time until two leases exist before running the probes. The first read here showed two unaddressed clients; another convergence cycle produced both bindings without reconfiguring either client. If the lease API is unavailable, run `pt_cli` on R1 with `["enable","show ip dhcp binding"]` and compare against `ipconfig /all`.

### Rebuild the editable diagram

The saved project already includes the new-hire story and DHCP → DNS → HTTP sequence. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. Update labels and probes if you change the address plan; the desk cards intentionally show the dynamic range rather than fixed leases.

Layout inspiration: [campus service and workstation roles](https://github.com/CodeNinja585/campus-intervlan-network/blob/HEAD/artifacts/topology/Network_Topology.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, SW1. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-02-office-services")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. A single DHCP server and DNS server model onboarding, not redundant production services. The .test name is local to the lab.

<div align="center">
  <img src="./homebound-icon-background.svg" alt="Homebound icon" width="128">
  <h1>Homebound</h1>
  <p><em>Every reply finds its right way home.</em></p>

  <img src="https://img.shields.io/badge/Home%20Assistant-OS-03A9F4" alt="Home Assistant OS">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
  <img src="https://img.shields.io/badge/IP-IPv4%20%2F%20IPv6-blue" alt="IPv4 and IPv6">
  <img src="https://img.shields.io/badge/Architecture-amd64-lightgrey" alt="amd64">
  <img src="https://img.shields.io/badge/Status-Early%20development-orange" alt="Early development">
</div>

Homebound brings the **strong host model** to Home Assistant OS. It enforces per-interface IP address affinity and symmetric reply routing on multihomed hosts, addressing asymmetric host traffic that can otherwise cause connection failures, particularly across stateful firewalls and segmented networks.

Homebound integrates with NetworkManager and dynamically reconciles its networking policies as interfaces, addresses and routes change. It supports both **IPv4 and IPv6**, including replies to Docker-published app ports.

All managed profiles are explicitly selected by the user. No profiles are selected after installation.

## The problem Homebound solves

If your Home Assistant host has multiple network interfaces — for example, one on your LAN and another on a dedicated IoT network — the ordinary routing table may send a reply out of a different interface than the one the request arrived on.

This can result in asymmetric traffic, dropped packets, failed TLS handshakes or otherwise broken connections, depending on the surrounding network and firewall configuration.

### Without Homebound

![Without Homebound: the request arrives on the IoT interface, but the reply leaves on the LAN interface.](./homebound-routing-without.svg)

The main routing table may send the reply via the LAN interface instead of the interface that owns the destination IP of the original request.

### With Homebound

![With Homebound: the request and its reply use the same IoT interface.](./homebound-routing-with.svg)

For selected profiles, Homebound checks that traffic to the host's exact unicast addresses arrives on the owning interface and steers corresponding host traffic through that interface. Docker-published app replies are included.

Homebound controls host-side interface affinity, not the complete end-to-end network path.

## Project origin

Homebound has its roots in an earlier Linux networking project I developed before AI-assisted coding, to support Multipath TCP (MPTCP) on my multihomed laptop.

When similar asymmetric routing issues surfaced in my Home Assistant OS installation, I revisited those concepts and adapted them to HAOS using AI-assisted development. Homebound combines that earlier practical networking experience with the integration, lifecycle management and user interface required for a dedicated Home Assistant app.

## Features

- Strong-host behavior for explicitly selected NetworkManager profiles
- Native IPv4 and IPv6 support
- Dynamic reconciliation of address, route and profile changes
- Ingress validation and source-based policy routing
- Docker-published app port support, including host connections to its own selected LAN addresses
- Profile selection by NetworkManager UUID rather than interface name
- Event-driven reconciliation with configurable debounce and retry backoff
- Lease-based selector expiry after process failure or stalls
- Home Assistant-themed configuration UI via Supervisor Ingress
- Verified policy status and per-profile diagnostics
- Explicit opt-in; no automatic interface selection

## Supported environments

| Environment | Support |
| --- | --- |
| Home Assistant OS (HAOS) | Supported |
| Architecture | amd64 |
| Network management | NetworkManager |
| IP protocols | IPv4 and IPv6 |
| Dynamic addresses | Supported through reconciliation, subject to the limitations below |
| Other Home Assistant installation types and CPU architectures | Not currently supported |

Homebound is particularly useful for HAOS installations with multiple active NICs or VLAN interfaces. It is not a general-purpose router, VPN policy manager or firewall configuration tool.

## Installation and quick start

1. Open **Settings → Apps** in Home Assistant and add this repository to Supervisor.
2. Install **Homebound** and start it.
3. Select **Open Web UI**.
4. Enable the NetworkManager profiles you want Homebound to manage.
5. Wait until the selected profiles are reported as **Active**.

No profiles are selected by default. A saved selection follows the NetworkManager profile UUID, so a disconnected profile becomes inactive and can be managed again when it returns and reconciliation succeeds.

You can enable the Supervisor watchdog to restart a failed app process. The watchdog does not restart an app that has been intentionally stopped.

> [!IMPORTANT]
> Homebound modifies host-level networking. Maintain an alternative means of accessing your Home Assistant installation, especially when first enabling a profile. Do not treat a saved selection as proof that its policy is active.

<details>
<summary>Upgrading from the previous Strong Host app</summary>

Stop the previous app first. Because Home Assistant identifies apps by slug, Homebound receives a new app data volume. To retain saved profile selections and the ownership journal, copy the previous app's `/data` contents into Homebound's `/data` before its first start.

On startup, Homebound moves persisted state into its namespaced directory. If both old and new copies exist, startup fails rather than merging or overwriting them.

If you install without copying the data, Homebound starts with no saved profile selections. This does not by itself remove existing kernel policy left by the previous app. Follow the recovery and ownership guidance in [DOCS.md](DOCS.md).

</details>

## Configuration

Supervisor options are available under **Settings → Apps → Homebound → Configuration**. Options are read at startup; restart the app after changing them.

| Option | Default | Description |
| --- | --- | --- |
| Language | Automatic | Follows the browser's `Accept-Language`, or explicitly selects English, German, Spanish, Italian or Japanese. |
| Cleanup on stop | Off | Removes verified app-owned policy on a normal stop when enabled. Otherwise, selectors are suspended and managed routing state is retained for restart. |
| Lease timeout | 15 seconds | Maximum time selectors can remain active without successful renewal; range 15–60 seconds. |
| Maximum verification interval | 5 seconds | Verification cadence; range 1–20 seconds and at most one third of the lease timeout. |
| Network change debounce | 100 ms | Coalesces bursts of observed network changes; range 25–5000 ms. |
| Maximum retry delay | 30 seconds | Upper bound on retry backoff; range 1–300 seconds. |

Invalid option combinations prevent startup. Profile selections and the cleanup-on-stop preference are shown in the Web UI. The optional `cleanup_on_stop` Supervisor option, when supplied, updates the saved preference; when omitted, the saved value is preserved.

### Profile status

Desired configuration and verified policy are deliberately separate.

| Status | Meaning |
| --- | --- |
| **Active** | The last reconciliation verified the profile's policy and its conservative lease deadline has not expired. |
| **Pending** | The selection has been saved but has not yet been verified. |
| **Unverified** | A network event, observation failure, expired verification deadline or apply error prevents Homebound from claiming active protection. |
| **Inactive** | The saved profile is not currently present or active. |
| **Off** | The profile is not selected. |

Expand **Profile details** to inspect the last verified plan, including marks, routing tables, policy rules, nftables rules and routes. This is a summary of the last verified plan, not a live kernel dump. The active status does not constitute a continuous audit of unrelated firewall changes.

## Behavior and limitations

Homebound applies policies only to explicitly selected, active NetworkManager profiles. There are no automatic interface-type exclusions.

- Strong-host behavior is not guaranteed until startup and reconciliation have completed, or during app downtime.
- Ambiguous address ownership, conflicting reserved routing or mark resources, unsupported route forms and unprovable resource ownership are refused rather than silently approximated.
- IPv6 routes with finite lifetimes must have enough remaining time for safe route copying and renewal. If not, activation is deferred until a safe rebuild becomes possible.
- One shared selector lease and rebuild gates all selected profiles. A failed global rebuild can temporarily suspend policy for all of them.
- Following an app crash or stall, the timed kernel selector lease expires without renewal. Residual managed routes and rules may remain for safe reconciliation.
- Generic transit routing and VPN policy are outside the app's scope.

Read [DOCS.md](DOCS.md) for detailed behavior, limitations, lifecycle management and crash recovery.

> [!IMPORTANT]
> Before uninstalling Homebound, use **Cleanup** in its Web UI and verify that the managed policy is gone. Forced uninstall may remove the ownership journal while runtime kernel resources remain. Refer to the documented recovery procedure; do not delete resources merely because their names appear to belong to Homebound.

## Security and permissions

Homebound requires the host network namespace, the host system D-Bus socket and the Linux `NET_ADMIN` capability to observe NetworkManager and manage host policy routing and nftables selectors.

It does **not** request the Docker socket, host PID namespace or full hardware access. A dedicated AppArmor profile constrains file and socket access. The configuration UI is served through Supervisor Ingress; the web handler checks its proxy peer and requires a CSRF token for state-changing requests.

These are defense-in-depth measures. The granted network capabilities still have meaningful host impact.

For the resource ownership model, permission boundaries and recovery design, see [ARCHITECTURE.md](../ARCHITECTURE.md).

## Development status

**Homebound is under active development** and has undergone initial functional and recovery testing in isolated Home Assistant OS environments.

Recorded tests on the preceding build cover IPv4 and IPv6 correct-interface and wrong-interface behavior, correction of an observed asymmetric routing baseline, Docker-published app traffic, profile address changes, simulated device loss and return, four-profile lease operation, cleanup, reboot reconciliation and a controlled process-crash lease fallback.

These are encouraging initial results, specific to the tested builds and lab topology. They do not establish general production readiness or guarantee identical behavior in other deployments.

Areas requiring further validation include deterministic failure-boundary testing on the final Supervisor-installed build, long-duration operation, sustained load, unattended DHCP renewal, natural expiry of deprecated SLAAC addresses, loss and restoration in the live macvtap topology, and repeated reboots under event load.

Real-world testing, feedback, bug reports and contributions are welcome.

Detailed evidence and outstanding cases are recorded in:

- [Lease acceptance record](../lab/evidence/lease-acceptance-20261229.md)
- [Supervisor acceptance record](../lab/evidence/supervisor-acceptance-20261229.md)
- [Fault matrix](../lab/evidence/fault-matrix-final.md)

## Documentation

- [User guide](DOCS.md) — installation, configuration, lifecycle, troubleshooting and known limitations
- [Architecture](../ARCHITECTURE.md) — policy model, ownership, reconciliation, security and evidence boundaries
- [Go API reference](docs/API.md) — source-derived Go documentation

## Contributing

Contributions, suggestions and reproducible bug reports are welcome. When reporting networking issues, include the HAOS and Homebound versions, relevant interface and routing configuration, selected profile status, and any relevant logs. Redact credentials, tokens and sensitive network details before sharing them.

## License

Homebound is licensed under the [MIT License](../LICENSE).

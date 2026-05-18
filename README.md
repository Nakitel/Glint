# Glint

**Glint** is a macOS / iOS / iPadOS app that monitors and controls
GL.iNet OpenWrt travel routers over SSH. Battery, cellular signal,
SIM rows, tunnels, interfaces, pings, throughput, connected clients,
SMS & USSD - all live, in a native app.

- Website: <https://glint.nakitel.com>
- App Store (Mac / iPhone / iPad): <https://apps.apple.com/ua/app/glint-router-monitor/id6767277999>
- Support: [glint@nakitel.com](mailto:glint@nakitel.com)

## What it does

- **Battery** - percentage, charging state, time-remaining forecast,
  voltage, current, temperature.
- **Cellular** - RSRP / RSRQ / SINR / RSSI per SIM slot, cell mode
  (LTE / 5G NSA / 5G SA), band, bandwidth, cell ID, carrier name.
- **Tunnels** - live toggle for every WireGuard / OpenVPN /
  Tailscale / ZeroTier client. Kill-switch badges.
- **Interfaces** - drag-handle reorder for multi-WAN failover, the
  active path glows.
- **Pings** - multi-host grid, banner when every host fails.
- **Throughput** - per-device rx/tx history, 10 m / 1 h / 12 h / 24 h
  windows.
- **SMS & USSD** - read, send, reply; arbitrary `*<code>#` with
  carrier balance quick-actions.
- **Tunnel + service controls (Pro)** - toggle WG, start/stop
  services, reboot, SIM priority, kill-switch, Ethernet port mode.
- **Push notifications + Live Activity (Pro)** - WAN drop / restore,
  battery low / unplugged, SIM auto-switch, all-pings-dead, VPN
  connect / disconnect, SMS arrival.
- **Widgets (Pro)** - Home Screen + Lock Screen battery / signal /
  ping / throughput / public IP cards.

The app is closed-source. See <https://glint.nakitel.com> for the
full feature list, screenshots, and Free / Pro comparison.

## Open-source companion daemon

The optional router-side daemon **glintd** is MIT-licensed and lives
in its own repository:

<https://github.com/Nakitel/glintd>

Installing it on the router unlocks:

- **24 h of persistent metric history.** The app backfills graphs
  after gaps - close the app overnight, reopen, the chart is filled.
- **Push notifications + Live Activity updates** via Glint's APNs
  relay, even when the app is suspended.

`glintd` is ~1.5 k LOC of Python, capability-detected at startup
(works across the whole GL.iNet line-up without per-model code).
Read the source, audit the install script, install manually - see
the [glintd README](https://github.com/Nakitel/glintd#readme).

Glint works fully without it; the daemon is strictly opt-in.

## Tested routers

End-to-end on Mudi 7 (GL-E5800), Slate 7 (GL-BE3600), Puli AX
(GL-XE3000), Flint 3 (GL-BE9300), Flint 3e (GL-BE6500), Flint 2
(GL-MT6000). Generally works on Mudi V2, Beryl AX (GL-MT3000),
Slate AX (GL-AXT1800), Flint 1, Mango (GL-MT300N). Any OpenWrt 21+
device that exposes SSH (ed25519), `ubus`, `/tmp/sysinfo/model`,
`wg` for tunnels, and `smstools3` for SMS should work.

## Issues

Bug reports and feature requests welcome via this repo's
[Issues](https://github.com/Nakitel/Glint/issues) tab, or by email.

## License

App: proprietary. Daemon (`glintd`): MIT, see the
[glintd repository](https://github.com/Nakitel/glintd).

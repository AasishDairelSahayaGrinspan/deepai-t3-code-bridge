# DeepAI models in T3 Code

A short architecture note about a personal setup that made DeepAI Code-hosted models available from T3 Code on macOS and Linux, including while the DeepAI Code desktop app was closed.

> **Unofficial and experimental.** This is a description of one local setup, not a supported integration or an endorsement by DeepAI, T3 Code, or OpenCode. The bridge implementation and credentials are intentionally **not** included in this repository. Provider APIs, account terms, and desktop-app behavior can change; check the applicable terms before attempting a similar setup.
>
> **Provider terms.** DeepAI's Terms of Service, section 4, prohibits reverse engineering the service, bypassing or circumventing measures that prevent or limit access to it, and developing or using applications that interact with the service without prior written consent. The 0.3.59 client adds a notice citing that section. A relay of this kind is therefore unsupported by the provider and carries a risk of account enforcement. For intended use, use the official client or contact DeepAI for written consent (team@deepai.org). The notes below record observed behavior only.

## What we built

T3 Code can use OpenAI-compatible model endpoints. DeepAI Code's desktop app normally makes its hosted models available through a local gateway while the app is running. We added a small, separate local relay in between:

1. A standalone bridge listens on the machine's loopback interface by default (an optional private-network mode is described below).
2. T3 Code has a custom `deepai` provider configured to use that bridge.
3. The bridge forwards model requests to DeepAI using the user's existing, authorized account session.
4. A per-user service manager starts and restarts the bridge in the background: a macOS LaunchAgent, or a Linux systemd user unit.

Because the relay is separate from the desktop app process, the app does not need to remain open for requests to work. The bridge still depends on the local account session being valid and on the upstream service continuing to accept the integration.

The same relay runs on both systems; only the service manager differs.

## Architecture

```mermaid
flowchart LR
    User[User in T3 Code]
    T3[T3 Code model picker and runtime]
    Config[OpenCode provider config<br/>provider: deepai]
    Bridge[Local bridge service<br/>loopback by default]
    Service[Per-user service manager<br/>launchd or systemd --user]
    Session[Existing local DeepAI account session]
    Cloud[DeepAI hosted model service]

    User --> T3
    Config -. selects endpoint .-> T3
    T3 -->|OpenAI-compatible request| Bridge
    Session -. authorized account context .-> Bridge
    Bridge -->|model request| Cloud
    Cloud -->|model response| Bridge
    Bridge -->|response| T3
    Service -. manages lifecycle .-> Bridge
```

## What appears in the picker

The models are registered under a custom provider ID, for example `deepai/glm-5.3-flash`. In the T3 Code picker, custom providers configured through OpenCode appear within the **OpenCode** section. That section identifies the configuration source; it is not a separate provider-company category. A custom provider can therefore be usable and searchable without receiving its own left-rail icon or section.

## Running the bridge on macOS

A per-user LaunchAgent under `~/Library/LaunchAgents/` runs the bridge with `KeepAlive`, so the service manager restarts it after a crash.

- Load it with `launchctl bootstrap gui/$UID ~/Library/LaunchAgents/<label>.plist` (older systems accept `launchctl load`).
- Inspect it with `launchctl print gui/$UID/<label>`.
- After editing the plist or the bridge, boot it out and bootstrap it again, for example `launchctl bootout gui/$UID <label>` followed by the bootstrap command above.
- Point `StandardOutPath` and `StandardErrorPath` in the plist at a log file with restrictive permissions, and read that file when requests fail.

The bridge itself is a small program run by the service manager; keep it outside the repository and run it with a current Node.js runtime (this setup validated Node 26 installed with mise).

## Running the bridge on Linux (systemd user service)

A systemd user unit keeps the bridge running without a desktop session. With the service name `deepai-bridge`, the unit lives at `~/.config/systemd/user/deepai-bridge.service`:

```ini
[Unit]
Description=Local DeepAI bridge
After=default.target

[Service]
Type=simple
ExecStart=/usr/bin/env node %h/.deepai-code/bin/deepai-bridge.mjs
Restart=on-failure
RestartSec=2

[Install]
WantedBy=default.target
```

```sh
systemctl --user daemon-reload
systemctl --user enable --now deepai-bridge
systemctl --user status deepai-bridge
journalctl --user -u deepai-bridge -f
```

On a headless machine, `loginctl enable-linger "$USER"` starts user units at boot without an active login session. If Node comes from a version manager (for example mise), the unit's `/usr/bin/env node` may not resolve that manager's shim; use the absolute interpreter path or the manager's shim path in `ExecStart` instead.

## OpenCode configuration

The provider block points at the bridge's loopback URL and supplies the bridge's local token. OpenCode releases differ in which key they read for the endpoint:

- 1.x releases read `options.baseURL` (validated on 1.18).
- 2.x releases read `settings.baseURL` (validated on 2.3).

Keep both keys in the provider block while upgrading so either release reads its own. A model that answers in `opencode run -m deepai/<model>` but is missing from the picker usually means the release reads the other key, or that T3 Code was not restarted after the change.

The provider token belongs to the local bridge, not to the DeepAI account. Keep it in a local file with restrictive permissions that is never committed, and rotate it if it may have been copied.

## Optional: private-network access

By default the bridge binds loopback only. If T3 Code runs on another device over a private LAN or VPN, bind each private address explicitly, one listener per interface, and require the bridge token:

- bind the specific LAN or VPN addresses, never `0.0.0.0`;
- keep the bridge token required and rotate it when a device is lost or retired;
- confirm the listeners with `ss -ltnp` on Linux or `lsof -iTCP -sTCP:LISTEN` on macOS;
- do not forward the port through a router or expose it to the internet.

## Security and privacy

- The bridge should bind to loopback only by default; a private-network binding is an explicit opt-in with the token required.
- Keep local credentials and bridge authorization tokens private. Never commit them, paste them into issues, or include them in screenshots.
- Use restrictive permissions for credential and configuration files, and rotate credentials if they may have been exposed.
- The bridge uses the local account session. Anyone who can access that session or the local service may be able to make requests as that account.
- Review the bridge implementation and the provider's current terms yourself. This repository deliberately contains no credential-handling code or undocumented authentication details.

## Limitations

- This is an unofficial personal integration and may stop working if either application or the upstream service changes.
- Closing the DeepAI Code app is different from removing it: the local account session may still be required by the bridge.
- The model list, names, availability, and usage limits can change. Only configure models you are authorized to use.
- A local relay adds another process to maintain and troubleshoot; it is not a hosted service.
- On Linux the unit needs the Node.js runtime on the service's `PATH`, which version managers often do not provide by default.

## Health check and troubleshooting

Verify the whole configured path, rather than only checking whether the local port is open:

1. Confirm the service is running: `launchctl print gui/$UID/<label>` on macOS, `systemctl --user status deepai-bridge` on Linux.
2. Make an authenticated request to the bridge's status endpoint using the locally stored bridge credential. A reachable port alone does not verify authorization. The bridge log shows `account: found` when it can use the local account session.
3. Run a minimal configured-model request, for example:

   ```sh
   opencode run -m deepai/glm-5.3-flash "Reply only: ok"
   ```

4. If it fails, check the bridge's redacted service log for the HTTP status or timeout. Do not paste account keys, bearer tokens, cookies, or request headers into tickets or issues.

| Symptom | Likely cause |
| --- | --- |
| Port open, requests answer 401 or 403 | The provider's bridge token differs from the one the bridge uses |
| Model missing from the picker | Provider block not loaded, or the OpenCode release reads the other endpoint key |
| Bridge exits at start | No usable local account session; `account: found` is absent from the log |
| Works in `opencode run`, missing in T3 Code | T3 Code not restarted, or the model not searched under the OpenCode section |
| Requests answer with the provider's "app version no longer supported" error | The desktop app updated and moved its lane/app identity ahead of the bridge; re-align the bridge's identity constants with the installed release |
| Requests answer 401 with an auth-required error | The account session file is gone: signing out of the desktop app removes it and leaves a marker so it is not restored; sign in again, then restart the service |
| Requests answer 401 while the app is visibly signed in | The account file is sealed rather than plaintext (0.3.59+); the bridge must open the sealed format, not parse it as JSON |

The local maintenance fix described here addresses a relay lifecycle bug: response closure after a completed request must not be handled as a client cancellation. The bridge now cancels upstream work only when the client disconnects before the response completes. After changing a locally managed bridge, syntax-check it, restart its service, and repeat the configured-model request above.

Two further lessons from maintaining this setup (added 2026-11-17):

- The upstream service rejects model requests whose app-version identity trails the installed desktop release, answering with an update prompt. When the desktop app updates, re-check the bridge's version identity against the installed release and align it (the 0.3.36 identity was refused once 0.3.40 shipped, and the 0.3.52 identity once 0.3.59 shipped). The current release also added a relay-activity field to its check-in beacon and validates the session-affinity value before forwarding.
- The account session lives in the app's secrets directory. Signing out of the desktop app removes that file and leaves a marker so it is not restored from a previous configuration, after which the bridge answers with the provider's auth-required error until the app signs in again. Since 0.3.59 the file is sealed rather than plaintext (see below).

This note describes diagnosis and expected behavior only. The machine-specific bridge source and credentials remain intentionally out of this public repository.

## Client-protocol lane bumps

The relay declares the same client-protocol lane number as the desktop app. That
number is a compatibility gate upstream, and it moves when the app moves; the
troubleshooting table above covers the symptom, this section covers the rule.

A relay pinned to an older lane receives the provider's update prompt
(`lane_version_unsupported`). The account session, the balance and the model
list are all still valid at that point — only the lane is refused, which is why
the error reads like a version problem and not like an auth failure.

Varying one value at a time (November 2026):

| Lane sent | Result |
| --- | --- |
| 6, 7 (older app releases) | refused |
| 8 (release at the time) | accepted |
| 9, 99 (newer than that app) | refused |

The gate is an exact match, not a minimum, so guessing forward does not work
against the release you have installed. It moves with the app: once 0.3.59
shipped, lane 8 was refused and **lane 9 accepted** (December 2026). The beacon
fields sent alongside the lane (app version, uptime, activity flags) were not
part of the check in the November tests; the lane alone decided then.

### Credential storage changed (0.3.59, December 2026)

Up to 0.3.52 the account session file was readable JSON. From 0.3.59 it is a
sealed blob: AES-256-GCM under a key derived from a constant shipped in the
client, with a short format tag at the start of the file. A relay that still
parses the file as JSON finds nothing, logs `account: NOT FOUND`, and the
upstream answers 401 ("Sign in to DeepAI") even though the app shows you signed
in. Reading the sealed file requires implementing that format; the account
itself did not change, so no re-login is needed once the relay can open it.

Reseals happen in place, so a relay should re-read the file rather than cache
the key for the life of the process. The public repository intentionally does
not include the key-derivation details — it documents the failure mode, not a
recipe.

### Recovering

1. Update the desktop app first. Its lane is the value the relay must send; the
   older number cannot be recovered by retrying.
2. Read the lane from the installed application bundle instead of hardcoding it.
   It is a plain string in the packaged resources and can be read without
   launching the app.
3. Cache that value against the app version and rescan when the version changes.
   The scan takes seconds, so doing it on every start is wasteful — but doing it
   never is how a relay ends up pinned to a stale number.
4. Restart the service and repeat the health check above.

### Why it will recur

A refusal carries no number, so a relay cannot learn the required lane from the
failure itself. One that hardcodes the lane therefore breaks on the day a new
client ships, and the breakage surfaces in the model picker as a provider error
rather than as a version problem.

Derive the value at runtime where the app is installed. Where it is not — a
headless machine running only the relay — set it explicitly and update it after
each app release.

## Scope of this repository

This public repository documents the architecture and lessons learned from running the setup on macOS and Linux. It does **not** contain the bridge, private account data, tokens, machine identifiers, or setup scripts. That separation is intentional: the original bridge was tailored to one machine and depends on local credentials and an undocumented upstream interface.

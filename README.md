<!-- public profile, rebuilt 2026-12-10; entries verified against repository state -->

<p align="center">
  <img src="./assets/profile-banner.svg" alt="AXYMORRSEN — public work index" width="100%" />
</p>

I build Android/Linux systems, edge inference, device integrations and developer infrastructure. This page indexes work that already has code, tests, tooling or reproducible engineering evidence. Most development happens in private or closed environments; the repositories below are the public surface.

[Public technical evidence / 公开技术成果](PUBLIC-EVIDENCE.md) — releases, experiment records and CI verification.

[Upstream open-source contributions / 上游开源贡献](UPSTREAM-CONTRIBUTIONS.md) — accepted and submitted changes to third-party projects.

## INDEX / 01 — active systems

<table>
<tr>
<td width="50%" valign="top">
<sub>EDGE AUDIO / ML</sub><br>
<strong><a href="https://github.com/Zhanfg/Voxera">Voxera</a></strong><br>
Offline semantic-prosodic voice conversion for edge devices. The repository contains the native staged path, prosody and semantic sidecars, training/export tooling, tests, and the current M4 ONNX deployment-bundle contract.<br><br>
<code>pre-alpha · M4</code>
</td>
<td width="50%" valign="top">
<sub>FIRMWARE RESEARCH</sub><br>
<strong><a href="https://github.com/Zhanfg/ShuffleOS">ShuffleOS</a></strong><br>
Independent firmware research for iPod shuffle 4G (A1373 / S5L8443): USB drag-and-drop music without iTunes, native playback of MP3, AAC, ALAC, WAV, AIFF, FLAC, Ogg Vorbis and Opus, gated on hardware profiling.<br><br>
<code>S5L8443 · M1</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>LOCAL AI RUNTIME</sub><br>
<strong><a href="https://github.com/Zhanfg/omni">OMNI</a></strong><br>
Local-first multimodal REST runtime and stdio MCP adapter. No hosted service, no telemetry; account login stays with the official local clients it adapts.<br><br>
<code>Rust · early alpha</code>
</td>
<td width="50%" valign="top">
<sub>ANDROID NETWORKING</sub><br>
<strong><a href="https://github.com/Zhanfg/TCP_Optimiser_RS">TCP Optimiser RS</a></strong><br>
Rust-based Android congestion-control module with interface-aware policy application, runtime verification, recovery logic, statistics and a responsive WebUI.<br><br>
<code>v3.0.0 · Rust</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub>DEVELOPER INFRASTRUCTURE</sub><br>
<strong><a href="https://github.com/Zhanfg/UpstreamRadar">UpstreamRadar</a></strong><br>
Automated upstream inspection system with Python/Rust/C++ cores, conformance fixtures, scheduled reports, discovery and maintenance workflows.<br><br>
<code>Python · Rust · C++</code>
</td>
<td width="50%" valign="top">
<sub>MCP GATEWAY</sub><br>
<strong><a href="https://github.com/Zhanfg/axymorrsen-infra-mcp">Axymorrsen Infra MCP</a></strong><br>
Security-first MCP gateway with provider adapters, scoped OAuth/JWT authorization, safety modes, audit metadata, secret backends, remote/stdio bridging and release verification.<br><br>
<code>MCP · infrastructure</code>
</td>
</tr>
</table>

## INDEX / 02 — research & device lines

| Surface | What is actually present |
| --- | --- |
| [OP13 FeatureLab](https://github.com/Zhanfg/OP13-FeatureLab) | Clean-room control plane for guarded OnePlus 13 feature experiments: compatibility profiles, preflight capture, transactional mounts/properties, media-provider contracts, WebUI status and release gates. |
| [OnePlus13 CameraBoost](https://github.com/Zhanfg/OnePlus13-CameraBoost) | Official-source camera catalog, compatibility profiles, Android hook module, tests and guarded 10-bit still experiments. |
| [OnePlus13 kernel](https://github.com/Zhanfg/OnePlus13-kernel) | OnePlus 13 OKI/kernel integration and build workspace. Build evidence exists; boot/device validation is still a separate gate. |

## INDEX / 03 — maintained downstreams

These repositories are explicitly downstream work. Their upstream ownership remains part of the public record.

| Repository | Upstream | Local work |
| --- | --- | --- |
| [Android-DataBackup](https://github.com/Zhanfg/Android-DataBackup) | `XayahSuSuSu/Android-DataBackup` | backup/restore architecture and Rustic restore work |
| [RootlessViPER4Android](https://github.com/Zhanfg/RootlessViPER4Android) | `alienware377/RootlessViPER4Android` | rootless ViPER-style DSP development on the downstream audio branch |
| [Miband-OPlusBridge](https://github.com/Zhanfg/Miband-OPlusBridge) | `MiaM1ku/Miband-OPlusBridge` | ColorOS / OPPO Health integration; Mi Band 11 path is device-verified |
| [Bettbox](https://github.com/Zhanfg/Bettbox) | `appshubcc/Bettbox` | maintained network-client downstream |

## INDEX / 04 — workspaces

<table>
<tr>
<td width="50%" valign="top">
<strong><a href="https://github.com/ZhanfgBuild">ZhanfgBuild</a></strong><br>
Source bases, build/release plumbing, tracked upstreams and supporting engineering.
</td>
<td width="50%" valign="top">
<strong><a href="https://github.com/limbweave-lab">LimbWeave</a></strong><br>
Modular wearable mechatronics: mechanics, embedded, control, digital twin and evidence.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<strong><a href="https://github.com/Axymorrsen-Labs">Axymorrsen-Labs</a></strong><br>
Campus community platform work （越州top）: Go API, Android client and web front end.
</td>
<td width="50%" valign="top">
<strong><a href="https://axymorrsen.cc">axymorrsen.cc</a></strong><br>
Project notes and long-form writing live on the site; this profile only indexes code.
</td>
</tr>
</table>

<p align="center">
  <sub><a href="https://axymorrsen.cc">axymorrsen.cc</a> · 中文交流 / English documentation</sub>
</p>

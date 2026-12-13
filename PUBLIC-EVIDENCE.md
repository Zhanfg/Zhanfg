# Public technical evidence / 公开技术成果

Evidence snapshot: 2026-12-13. Links below point to public project records. Release assets are not necessarily independently tested; download counts are asset requests, not unique users. Research results are not peer-reviewed publications.

## Released software

| Project | Evidence | Scope |
| --- | --- | --- |
| [TCP Optimiser RS](https://github.com/Zhanfg/TCP_Optimiser_RS) | [v3.0.0 ZIP and checksum](https://github.com/Zhanfg/TCP_Optimiser_RS/releases/tag/v3.0.0) | Rust Android networking, interface-aware congestion control, WebUI and runtime verification. Algorithm availability depends on the device kernel. |
| [PatchNest](https://github.com/Zhanfg/PatchNest) | [CLI 0.13.5-2](https://github.com/Zhanfg/PatchNest/releases/tag/0.13.5-2), [module v0.4.1-rc2](https://github.com/Zhanfg/PatchNest-Module/releases/tag/v0.4.1-rc2) | Userspace CLI, module/WebUI and KPM catalog integration; includes downstream work from KernelSU-Next. RC is not a stable release. |
| [Commeatus](https://github.com/Zhanfg/commeatus) | [v0.6.0-alpha.1 Android/Linux archives](https://github.com/Zhanfg/commeatus/releases/tag/v0.6.0-alpha.1) | Experimental Rust flow-policy network runtime; not production-qualified. |
| [Infra MCP](https://github.com/Zhanfg/axymorrsen-infra-mcp) | [v0.9.0 Node bundle, SBOM and checksums](https://github.com/Zhanfg/axymorrsen-infra-mcp/releases/tag/v0.9.0), [CI status](https://github.com/Zhanfg/axymorrsen-infra-mcp/actions) | Multi-provider MCP infrastructure gateway. Release build exists; dependency-security and deployment acceptance must be verified separately. |
| [ToastBlocker](https://github.com/Zhanfg/ToastBlocker) | [v1.0.0-rc1 APK](https://github.com/Zhanfg/ToastBlocker/releases/tag/v1.0.0-rc1) | LSPosed API 102 module; release candidate. |
| [Android DataBackup](https://github.com/Zhanfg/Android-DataBackup) | [v3.0.0-preview.3 APK](https://github.com/Zhanfg/Android-DataBackup/releases/tag/v3.0.0-preview.3) | Downstream Android backup development; preview, not a claim of upstream authorship. |

## Reproducible research and engineering evidence

| Project | Evidence | Limits |
| --- | --- | --- |
| [OnePlus 13 performance investigation](https://github.com/Zhanfg/oneplus13-performance-investigation) | [A/B result](https://github.com/Zhanfg/oneplus13-performance-investigation/blob/main/data/ab-result.txt), [methodology](https://github.com/Zhanfg/oneplus13-performance-investigation/blob/main/docs/METHODOLOGY.md), [reproduction](https://github.com/Zhanfg/oneplus13-performance-investigation/blob/main/docs/REPRODUCTION.md) | Single reference device; workload-specific scheduler investigation. The intervention log includes a thermal abort and reversion; not a universal performance claim or recommendation to bypass thermal protections. |
| [ShuffleOS](https://github.com/Zhanfg/ShuffleOS) | [M1 runbook](https://github.com/Zhanfg/ShuffleOS/blob/main/docs/M1_RUNBOOK.md), [2026-12-05 session evidence](https://github.com/Zhanfg/ShuffleOS/blob/main/docs/evidence/s5l8443_m1_session_2026-12-05.json) | Recorded reversible SRAM probe and stock restore; not a finished replacement firmware. |
| [UpstreamRadar](https://github.com/Zhanfg/UpstreamRadar) | [Scheduled report tag](https://github.com/Zhanfg/UpstreamRadar/releases/tag/radar-2026.12.11), [successful radar workflow](https://github.com/Zhanfg/UpstreamRadar/actions/runs/49060536554) | Automated upstream monitoring; algorithm evaluation is separate from evidence of operation. |
| [SRCL](https://github.com/Zhanfg/SRCL) | [Independent reproduction instructions](https://github.com/Zhanfg/SRCL/blob/main/research/reproduction.md), [host model checks](https://github.com/Zhanfg/SRCL/actions/runs/48356490177), [Android build](https://github.com/Zhanfg/SRCL/actions/runs/48356491072) | Research prototype; build success does not establish on-device qualification or general correctness. |
| [Bootvine Android](https://github.com/Zhanfg/bootvine-android) | [Display recording workflow](https://github.com/Zhanfg/bootvine-android/actions/runs/47472954396), [CI](https://github.com/Zhanfg/bootvine-android/actions/runs/47472955883) | Experimental Android boot diagnostics; workflow artifacts expire and may require sign-in. No public stable release verified. |
| [ntfy-unified](https://github.com/Zhanfg/ntfy-unified) | [Desktop CI](https://github.com/Zhanfg/ntfy-unified/actions/runs/43573724730), [unsigned Android build](https://github.com/Zhanfg/ntfy-unified/actions/runs/43573724736) | Downstream Rust/Tauri development; Android emulator quantitative gate did not pass. |
| [Voxera](https://github.com/Zhanfg/Voxera) | [CI](https://github.com/Zhanfg/Voxera/actions/runs/43629799557), [architecture](https://github.com/Zhanfg/Voxera/blob/main/README.md) | M4 pre-alpha; not evidence of trained model quality or production inference. |
| [OnePlus13 kernel](https://github.com/Zhanfg/OnePlus13-kernel) | [build and compatibility notes](https://github.com/Zhanfg/OnePlus13-kernel/blob/main/README.md) | OEM integration and ABI/build research, not a stable flashable kernel. |
| [Workbench Extensions](https://github.com/Zhanfg/workbench-extensions) | [public catalog](https://github.com/Zhanfg/workbench-extensions/blob/main/registry/catalog-v1.json), [regression CI](https://github.com/Zhanfg/workbench-extensions/actions/runs/37291167718) | Public binary distribution surface, not an open-source claim. |

## Verification

Review source history, upstream attribution and component licenses before attributing specific code to an individual. Use release checksums where supplied. CI results establish only the checks that actually ran. No private repository access is necessary to inspect these links. 

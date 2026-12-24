<div align="center">

<a href="https://github.com/Luna-Not-Unix">
  <img src="https://github.com/Luna-Not-Unix.png?size=180" alt="Luna Not Unix" width="120" />
</a>

# Luna Not Unix

### Rethinking the operating system, from the kernel boundary to the desktop.

[![Project: LunaOS](https://img.shields.io/badge/project-LunaOS-6C63FF?style=for-the-badge)](https://github.com/Luna-Not-Unix/lunaos)
[![Kernel: seL4](https://img.shields.io/badge/kernel-seL4-4F46A5?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/Luna-Not-Unix/lunaos)
[![Desktop: Qt 6](https://img.shields.io/badge/desktop-Qt_6-2D9CDB?style=for-the-badge&logo=qt&logoColor=white)](https://github.com/Luna-Not-Unix/lunaos-desktop)
[![System: ORBIT](https://img.shields.io/badge/system-ORBIT-F2994A?style=for-the-badge)](https://github.com/Luna-Not-Unix/Orbit)
[![Visitors](https://api.visitorbadge.io/api/visitors?path=Luna-Not-Unix&label=VISITORS&countColor=%236c63ff&style=for-the-badge)](https://github.com/Luna-Not-Unix)

</div>

Luna Not Unix is an independent systems-software organization exploring a **security-first operating system**, its service architecture, and the desktop environment around it.

> [!IMPORTANT]
> This is an evolving engineering project. The repositories contain architecture, prototypes, experiments, and validated components—not a finished or production-certified operating system.

## Projects

<table>
<tr>
<td width="33%" valign="top">

### <a href="https://github.com/Luna-Not-Unix/lunaos">LunaOS</a>

[![Stars](https://img.shields.io/github/stars/Luna-Not-Unix/lunaos?style=social)](https://github.com/Luna-Not-Unix/lunaos)

The operating-system foundation.

- seL4 / LunaCore architecture
- Capability-based isolation
- Narrow service interfaces
- TUI-first system operation

**Docs:** [Architecture](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/ARCHITECTURE_BASELINE.md) · [Security](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/SECURITY_ARCHITECTURE.md)

</td>
<td width="33%" valign="top">

### <a href="https://github.com/Luna-Not-Unix/lunaos-desktop">LunaOS Desktop</a>

[![Stars](https://img.shields.io/github/stars/Luna-Not-Unix/lunaos-desktop?style=social)](https://github.com/Luna-Not-Unix/lunaos-desktop)

The graphical environment.

- Qt 6, QML, and C++20
- Wayland compositor and shell
- Desktop applications and assets
- Independent shell validation

**Docs:** [Desktop repositories](https://github.com/Luna-Not-Unix/lunaos-desktop)

</td>
<td width="33%" valign="top">

### <a href="https://github.com/Luna-Not-Unix/Orbit">ORBIT</a>

[![Stars](https://img.shields.io/github/stars/Luna-Not-Unix/Orbit?style=social)](https://github.com/Luna-Not-Unix/Orbit)

System coordination experiments.

- Boot-flow research
- Isolation primitives
- Cross-component coordination
- Implementation in evolution

**Docs:** [Source and experiments](https://github.com/Luna-Not-Unix/Orbit)

</td>
</tr>
</table>

## Architecture direction

| Desktop | System services | Kernel | Hardware |
| :---: | :---: | :---: | :---: |
| **Qt 6 · QML** | **Narrow interfaces** | **LunaCore · seL4** | **Devices & platforms** |

The goal is to make authority explicit. Components receive only the resources and permissions their contracts require, rather than inheriting broad system access by default.

## Engineering principles

| Principle | Meaning |
| :--- | :--- |
| **Least authority** | Components receive only the capabilities they need. |
| **Isolation by design** | Boundaries between services and applications are explicit and enforceable. |
| **Small privileged base** | Privileged code stays narrow and reviewable. |
| **Explicit ownership** | Memory, devices, scheduling, and resources have clear limits and owners. |
| **Evidence over claims** | Builds and emulator tests demonstrate specific behavior, not certification. |
| **Clear separation** | The OS core, system services, and desktop shell remain distinct. |

## Current direction

We are progressing from architecture and reproducible bring-up toward stronger capability-isolation evidence, service boundaries, and a coherent user environment.

Hardware validation, adversarial testing, and independent security review remain separate requirements—not implied by a successful build or QEMU run.

## Get involved

Contributions, technical discussion, testing, and careful review are welcome.

1. Explore the repository closest to your area of interest.
2. Read its README and design documents before proposing changes.
3. Check existing issues and pull requests to avoid duplication.
4. Open an issue before beginning substantial design work.

Keep proposals **concrete, testable, and consistent** with the project's security boundaries.

## Explore

- [LunaOS](https://github.com/Luna-Not-Unix/lunaos)
- [LunaOS Desktop](https://github.com/Luna-Not-Unix/lunaos-desktop)
- [ORBIT](https://github.com/Luna-Not-Unix/Orbit)
- [All repositories](https://github.com/orgs/Luna-Not-Unix/repositories)

---

<div align="center">

**Designed with explicit boundaries. Built with evidence.**

<sub>Still a work in progress.</sub>

</div>

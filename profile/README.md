<p align="center"> <b><h1>Luna Not Unix</h1></b> </p>

<p align="center">
  <strong>Rethinking the operating system, from the kernel boundary to the desktop.</strong>
</p>

<p align="center">
  <a href="https://github.com/Luna-Not-Unix/lunaos"><img alt="LunaOS" src="https://img.shields.io/badge/project-LunaOS-6C63FF" /></a>
  <a href="https://github.com/Luna-Not-Unix/lunaos-desktop"><img alt="Desktop" src="https://img.shields.io/badge/interface-LunaOS%20Desktop-2D9CDB" /></a>
  <a href="https://github.com/Luna-Not-Unix/Orbit"><img alt="ORBIT" src="https://img.shields.io/badge/system-ORBIT-F2994A" /></a>
  <a href="https://github.com/Luna-Not-Unix"><img alt="GitHub organization" src="https://img.shields.io/badge/GitHub-Luna--Not--Unix-181717?logo=github" /></a>
</p>

**Luna Not Unix** is an independent systems-software organization exploring a security-first operating system, its service architecture, and the user environment around it.

The central project, **LunaOS**, is being designed around the seL4 microkernel and capability-based isolation. The goal is to make authority explicit: components should receive only the resources and permissions their contracts require, rather than inheriting broad system access by default.

This is an evolving engineering project. The repositories contain architecture, prototypes, experiments, and validated pieces of functionality—not a finished or production-certified operating system.

---

## Projects

### [LunaOS](https://github.com/Luna-Not-Unix/lunaos)

The operating-system foundation.

- Built around **seL4 / LunaCore** as the hardware-owning kernel platform in the target architecture.
- Focused on capability-based isolation, narrow service interfaces, and a small privileged base.
- Establishing the boot, execution, security, and resource-management foundations.
- Taking a **TUI-first** approach to essential system operation and administration.

Read the [architecture baseline](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/ARCHITECTURE_BASELINE.md) and [security architecture](https://github.com/Luna-Not-Unix/lunaos/blob/main/docs/SECURITY_ARCHITECTURE.md).

### [LunaOS Desktop](https://github.com/Luna-Not-Unix/lunaos-desktop)

The graphical environment, maintained separately from the operating-system core.

- Native **Qt 6, QML, and C++20** desktop shell.
- Wayland compositor, shell services, desktop applications, and visual assets.
- Shell-focused validation, packaging, and fuzzing infrastructure.
- Keeps OS-core implementation and security enforcement out of the desktop repository.

### [ORBIT](https://github.com/Luna-Not-Unix/Orbit)

Experimental system coordination and boot-flow work associated with the LunaOS effort. Its implementation and architecture continue to evolve alongside the core platform; consult the repository for its current scope.

---

## Engineering principles

| Principle | What it means |
| --- | --- |
| **Least authority** | Components receive only the capabilities they need. |
| **Isolation by design** | Separate services and applications should have explicit, enforceable boundaries. |
| **Small privileged base** | Keep trusted, highly privileged code narrow and reviewable. |
| **Explicit resource ownership** | Memory, devices, scheduling, and other resources need clear limits and owners. |
| **Evidence over claims** | Builds and emulator tests demonstrate specific behavior; they are not security certification. |
| **Clear separation of concerns** | The OS core, system services, and desktop shell have distinct responsibilities. |

## Current direction

The work is progressing from architecture and reproducible bring-up toward stronger capability-isolation evidence, service boundaries, and a coherent user environment. Several components remain planned or experimental. Hardware validation, adversarial testing, and independent security review are separate requirements—not implied by a successful build or QEMU run.

For the most accurate implementation status, use the documentation and validation notes in each repository.

## Get involved

Contributions, technical discussion, testing, and careful review are welcome.

1. Explore the repository closest to your area of interest.
2. Read its README and design documents before proposing changes.
3. Check existing issues and pull requests to avoid duplicating work.
4. Open an issue to discuss substantial design changes before investing in a large implementation.

Please keep proposals concrete, testable, and consistent with the project's security boundaries.

## Find us

- [LunaOS](https://github.com/Luna-Not-Unix/lunaos)
- [LunaOS Desktop](https://github.com/Luna-Not-Unix/lunaos-desktop)
- [ORBIT](https://github.com/Luna-Not-Unix/Orbit)
- [All repositories](https://github.com/orgs/Luna-Not-Unix/repositories)

---

<p align="center"><sub>Designed with explicit boundaries. Built with evidence. Still a work in progress.</sub></p>

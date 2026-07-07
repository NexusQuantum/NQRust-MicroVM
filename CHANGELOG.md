# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-07-07

**1.0.0 — General Availability.** First stable release of NQRust-MicroVM. This
release promotes the complete feature set developed through the `0.5.0-alpha`
series to stable and marks the platform feature-complete for its current scope:
active development is paused, and the capabilities shipped here are the supported
1.0 feature set. There are **no functional changes from `0.5.0-alpha.6`** — this
is a stabilization and versioning milestone (the alpha suffix is dropped and the
build is published as a stable, non-prerelease).

### Platform capabilities (stable as of 1.0.0)
- **Pluggable VMM backend.** Run workloads as Firecracker microVMs or full QEMU
  "classic" VMs from a single control plane, selectable per VM.
- **Full classic-VM lifecycle (QEMU).** Create / start / stop / restart / delete,
  live data-disk hot-add/remove via QMP, snapshot capture & restore, VNC console,
  install-from-ISO lifecycle with CD eject, correct guest-reboot handling, and
  multi-NIC networking.
- **Windows guests.** Windows 11 install with a real **Secure Boot** option
  (`q35` + `smm=on` + secboot OVMF + pre-enrolled Microsoft-keys NVRAM),
  cloud-init / answer-file provisioning, and VirtIO support.
- **Import & migration.** V2V / P2V import (including VMDK), migration targets,
  and automatic HA rescheduling.
- **microVM platform.** Firecracker VM management, container-per-VM runtime,
  serverless functions, image registry, snapshots, templates, networks, and
  volumes.
- **Provisioning.** Turnkey QEMU host prerequisites for both online and
  air-gapped installs, a Rust TUI installer, and a bare-metal ISO installer.
- **Operations.** Manager / agent / guest-agent architecture with heartbeats, a
  VM reconciler, real-time metrics, WebSocket shell & metrics streams, and user
  auth / RBAC.

### Changed
- Version bumped to `1.0.0` across `manager`, `agent`, `guest-agent`,
  `installer`, `nexus-vmm`, and the UI. Binaries now report `1.0.0` through
  `--version` / health endpoints.

### Security
- Patched two transitive advisories flagged after `0.5.0-alpha.6`:
  `crossbeam-epoch` → `0.9.20` (RUSTSEC-2026-0204) and `quinn-proto` →
  `0.11.15` (RUSTSEC-2026-0185). Lockfile-only; no source changes.
- Documented and deferred the `quick-xml 0.33` DoS advisories
  (RUSTSEC-2026-0194/0195) in `.cargo/audit.toml`: they come from the pinned
  `samael` SAML dependency, have no compatible upgrade yet, and are only
  reachable through opt-in SAML SSO XML parsing.

## [0.5.0-alpha.6] - 2026-06-20

**Alpha 6** — a bug-fix release for the two issues that remained after alpha.5
testing: microVM rootfs sizing now actually applies inside the guest, and QEMU
VMs gain a real Secure Boot option so Windows 11 installs without the
`BypassSecureBootCheck` registry workaround.

### Added
- **Secure Boot option for QEMU VMs.** New `enable_secure_boot` flag threaded
  end-to-end (`CreateVmReq` → `VmSpec` → agent), surfaced as a **Secure Boot**
  toggle in the create wizard's System tab — default **ON for Windows**, OFF for
  Linux. When enabled the agent boots `q35` with `smm=on` and the
  `cfi.pflash01,property=secure,value=on` global, selects the secboot OVMF code
  firmware (`OVMF_CODE_4M.ms.fd`) and the pre-enrolled Microsoft-keys NVRAM
  template (`OVMF_VARS_4M.ms.fd`). The guest firmware then reports
  `Secure Boot State: Enabled`, so Windows 11 Setup passes its Secure-Boot check
  with no registry hack.

### Fixed
- **microVM rootfs size had no effect inside the guest.** The storage fast path
  (`clone_from_image` on the LocalFile backend) extended the rootfs *file* to the
  requested size but never grew the ext4 *filesystem*, so the guest kept seeing
  the source image's size (e.g. 100 MB in a 300 MB file). `rootfs_allocator` now
  runs `resize2fs` after the fast-path clone whenever the file was actually grown
  and the image is ext4 — matching the slow path — so the guest sees the full
  requested size. (Completes the rootfs-resize work begun in alpha.5, which only
  covered the QEMU disk-image overlay path.)
- **Stale agent unit tests** that asserted the old CD `bootindex=0` updated to the
  current disk-first policy (root disk boots first, CD-ROMs after → bootindex 1+).

## [0.5.0-alpha.5] - 2026-06-19

**Alpha 5** — a bug-fix release for the three defects found testing alpha.4:
image/ISO uploads, internet-mode image seeding, and microVM rootfs sizing. With
these, VM creation works end-to-end (Linux and Windows 11) across all install
modes.

### Fixed
- **Image upload always returned HTTP 400** (kernel, rootfs, UEFI disk, and
  installer **ISO**). The upload handler streamed multipart fields in order and
  required the `kind` field *before* the `file` part, but browsers send `file`
  first, so `kind` was always unset when the file arrived → instant 400. The
  handler now streams the file to a staging directory and resolves the
  destination after all fields are parsed, making it field-order independent.
  This affected every UI image upload, not just ISO.
- **Internet (online) installs shipped no kernel/rootfs images**, so microVMs
  couldn't be created ("no Kernel image and no Rootfs image available"). Pre-release
  tags don't attach base images, so the online installer's downloads 404'd and it
  still reported success with an empty `/srv/images`. The installer now falls back
  to a known-good release tag for the base images and **fails loudly** if a kernel
  + rootfs are still missing, instead of completing with an empty registry.
- **QEMU VM rootfs size was ignored** when creating from a disk image.
  `create_qcow2_overlay()` never applied `rootfs_size_mb` — the overlay inherited
  the backing image's virtual size. It now runs `qemu-img resize` (grow-only) when
  the requested size exceeds the source. (The Firecracker microVM path is completed
  in alpha.6.)

## [0.5.0-alpha.4] - 2026-06-15

**Alpha 4** — turns the QEMU/UEFI backend into a Proxmox-style VM platform:
full device management at create- and day-2, CPU model selection, host-side
metrics, and two import paths for bringing existing machines in (VMware V2V and
agentless baremetal P2V/B2V). Firecracker microVMs are unchanged.

### Added
- **Full QEMU device management (create + day-2).** The Proxmox-style create
  wizard and the VM detail page now drive real devices, not just cosmetics:
  - **Multiple NICs** at create and live attach/detach of network interfaces.
  - **Multiple data disks** at create, plus day-2 **add / detach / resize**
    (live via QMP `blockdev-add`/`device_add`/`block_resize`).
  - **Attach existing volumes** to a running QEMU VM.
  - **PCI passthrough (VFIO)** — host PCI devices are enumerated (`lspci`) and
    selectable from a dropdown in the wizard.
- **CPU model selection.** New nullable `cpu_type` column on `vm`; the wizard
  exposes a CPU model picker (e.g. `host`, `kvm64`, `x86-64-v3`, `EPYC`) and
  `host` passthrough for nested virtualization. Emitted as QEMU `-cpu`.
- **Host-side QEMU VM metrics.** CPU/memory for QEMU VMs are sampled from the
  per-VM cgroup (`/sys/fs/cgroup/system.slice/qemu-<id>.service`) and persisted
  to `metrics.vm_metrics`, so QEMU VMs report metrics like microVMs do.
- **V2V import — bring VMware (and other hypervisor) guests in.**
  `POST /v1/images/import/vmdk` converts a VMDK/qcow2/raw disk to a bootable
  UEFI image, optionally running `virt-v2v -i disk` to adapt guest drivers
  (vmxnet3/pvscsi → virtio). New "Import from VMware" registry dialog.
- **P2V / B2V import — bring physical/baremetal machines in (agentless).**
  `POST /v1/images/import/p2v` opens an SSH session to a reachable physical
  host, streams the chosen block device (`dd`, no agent on the source), and
  runs the same virt-v2v pipeline to register a bootable image. Password or
  SSH-key auth. New "Import from Physical (P2V)" registry dialog.
- **Installer provisions the import toolchain (classic + air-gapped).**
  Adds `virt-v2v` + `libguestfs-tools` (V2V/P2V conversion) and
  `sshpass` + `openssh-client(s)` (agentless P2V) to the dependency phase and
  the air-gapped deb bundle, and makes the host kernel readable so libguestfs
  (supermin) works for the non-root manager.

### Fixed
- **virt-v2v output naming.** `virt-v2v -o local` writes the converted disk as
  `<name>-sda` (plus a libvirt `<name>.xml`), not `<name>.qcow2`; the import
  handlers now rename it correctly so registration succeeds instead of 500ing
  after a successful conversion.

## [0.5.0-alpha.3] - 2026-06-11

**Alpha 3** — makes alpha.2 installable turnkey. The installer (and the
air-gapped bundle) now provision the QEMU host prerequisites that alpha.2
required but didn't ship, so a fresh host runs QEMU VMs without manual package
setup.

### Added
- **Installer now provisions the QEMU host prerequisites (classic + air-gapped).**
  The dependency phase installs the QEMU classic-VM packages alpha.2 needed but
  didn't auto-install: `qemu-system-x86`/`qemu-kvm` (the VMM), `ovmf`/`edk2-ovmf`
  (UEFI firmware), `genisoimage` (cloud-init seed ISO), and `swtpm`+`swtpm-tools`
  (TPM 2.0) — on both apt and dnf. The **air-gapped bundle** adds the same set
  (with all transitive deps) to its offline `.deb` set. KVM setup also drops the
  swtpm AppArmor local include (`/etc/apparmor.d/local/usr.bin.swtpm`) granting
  the run dir, so TPM-enabled VMs work out of the box on Ubuntu (enforce mode
  preserved). Resolves the swtpm-AppArmor packaging gap from the alpha.2 known
  issues.

## [0.5.0-alpha.2] - 2026-06-10

**Alpha 2** — the QEMU classic-VM backend, hardened. Alpha.1 was code-complete
but couldn't actually run a VM in production; this release fixes ~14 issues
found by driving the full manager+agent stack on a stock Ubuntu host (agent
non-root) and adds the missing feature paths (in-place restart, snapshot
restore, install-complete CD-eject, live disk hot-add). Every fix below was
validated end-to-end. Still alpha — see the alpha.1 caveats and the known
issues below.

### Fixed
- **QEMU production boot path was completely broken (critical).** The agent
  spawned QEMU via `systemd-run --scope`, which runs *synchronously* and only
  returns once the wrapped process exits — so `boot()` blocked for the VM's
  entire lifetime and never reached the QMP handshake, the socket-perms relax,
  or handle persistence. Every production-mode (non-`AGENT_NO_SUDO`) QEMU boot
  hung until the manager's timeout and was then torn down. Fixed by spawning
  QEMU as a transient **service** (`systemd-run --collect`, no `--scope`),
  which backgrounds it under systemd (PID 1) — also letting VMs survive agent
  restarts, which `rebind` depends on. (`qemu-<id>.scope` → `.service`.)
- **QEMU lifecycle ops orphaned VMs (critical).** QEMU's root-written pidfile
  is mode 0600, unreadable by the non-root agent, so `read_pid` returned
  `None`, `rebind` couldn't confirm liveness, and pause / resume / shutdown /
  destroy all failed with "no live vmm" — `destroy` silently no-opped and left
  the VM and its cgroup running. Fixed by self-healing `read_pid`: relax the
  pidfile via `sudo -n chmod` and retry (mirrors the socket-perms relax).
- **Reconciler marked every running QEMU VM `stopped` (critical, manager-side).**
  `diff_host` decides liveness from the agent inventory, which is
  Firecracker-specific (`fc-*.scope` units + `vms/<id>/sock` paths). A QEMU VM
  runs as `qemu-<id>.service` with its QMP socket elsewhere, so it always looked
  "absent" → the reconciler flagged it for the FC-only in-place `restart_vm`,
  which fails on the empty `kernel_path` and flips the VM to `stopped` (while
  QEMU keeps running) ~seconds after boot. Fixed by excluding QEMU VMs from the
  FC restart path in `diff_host` (QEMU recovery goes through `qemu_service`
  reschedule, per the existing design).
- **QEMU VMs never got network (manager-side).** The cloud-init network-config
  hardcoded `eth0`, but modern cloud images use predictable names (`enp0s3`,
  `ens3`, …) so the stanza never matched — the NIC stayed down and the guest
  never DHCP'd. Fixed by matching `name: "e*"` (covers `en*` + legacy `eth*`).
- All four found and fixed via real end-to-end testing on a **stock Ubuntu
  24.04** host with the agent running **non-root** (the true production
  posture). Agent-path: QEMU UEFI boot of an Ubuntu cloud image → cloud-init
  NoCloud seed → DHCP + serial login → pause/resume/destroy with no orphan,
  cgroup limits enforced. Full-stack: manager + Postgres + registered agent →
  `POST /v1/vms` → qcow2 thin overlay over the base image + cloud-init ISO +
  **real TAP on `fcbr0`** + agent boot → VM stays `running` → guest DHCPs to
  `10.0.0.x` and pings the gateway. This exercises the "production
  sudo/systemd-run/cgroup path" and "TAP bridging for QEMU" that the alpha.1
  caveats flagged as not-yet-validated.
- **QEMU data disks were never attached (manager-side).** `create_drive`
  provisioned a volume and recorded it, but `create_and_start_qemu` never read
  the drives table, so data disks reached neither boot nor hot-plug. Fixed:
  the QEMU boot now assembles data drives from the DB. Their format is read via
  a real `qemu-img info` probe instead of guessing by extension — auto-
  provisioned data disks are raw `.img`, which the extension heuristic
  mislabeled qcow2, making QEMU refuse to open them.
- **Reconciler spammed 502s reconciling QEMU drives.** `reconcile_devices`
  drove Firecracker's per-device HTTP proxy for QEMU drives/NICs every cycle.
  Fixed by skipping QEMU VMs there (QEMU assembles devices at boot).
- **A full-RAM guest was OOM-killed (agent-side).** The cgroup `MemoryMax` was
  pinned to exactly the guest's RAM with no headroom for QEMU's own footprint
  (device models, VNC/virtio-vga framebuffer, firmware, I/O buffers). A guest
  touching all its memory — e.g. a live-ISO installer unpacking its squashfs
  into RAM — pushed QEMU's RSS over the cap and the kernel killed the VM. Fixed
  by adding headroom: `MemoryMax = guest + max(512 MiB, 12.5%)`. Validated by
  booting the Ubuntu 24.04.3 live-server installer (Subiquity reached its
  language screen; the VM previously died at the exact guest-RAM size).
- **QEMU live backup failed (agent-side).** `backup_disk` QMP-`stop`s the guest
  then runs `qemu-img convert`, but `stop` only pauses vCPUs — QEMU keeps the
  qcow2's write lock held, so the convert died with "Failed to get shared write
  lock". Fixed with `qemu-img convert -U` (the preceding `stop` quiesces the
  guest, so the unlocked read is crash-consistent). Validated: a 1.9 GiB qcow2
  backup of a running VM.
- **QEMU VMs couldn't be restarted (manager-side).** `start_vm_by_id` → the
  Firecracker `restart_vm`, which validates an (empty for QEMU) `kernel_path`
  and rebuilds an FC boot — so stop→start always failed for QEMU. Added
  `qemu_service::restart_qemu` (reuse the existing overlay/seed/reservation,
  recreate the TAP idempotently, re-boot via the agent, UPDATE the row) and
  dispatch QEMU VMs to it. Also fixed `stop` leaving the row stuck in
  `stopping`. This unblocks data-disk attachment, which applies at boot.
  Validated: stop→start cycle (`stopped`→`running`) and a data disk created via
  `POST /v1/vms/:id/drives` shows up in the guest (`/dev/vdc`, 2 GiB) after a
  restart.
- **`install-complete` CD-ROM eject failed (agent-side).** CD-ROMs were wired as
  `virtio-blk-pci` on the q35 root complex (`pcie.0`), which can't `device_del`
  (no hotplug) or media-eject — so finishing an ISO install died with a 502.
  Now `cdrom: true` disks attach as `ide-cd` on a dedicated `ich9-ahci`
  controller (real removable media), and the eject uses QMP `eject` (force).
  Also fixed a latent **duplicate-bootindex** crash: multiple CD-ROMs (e.g. a
  Windows installer + virtio-win) all got `bootindex=0`, which makes QEMU refuse
  to start — bootindexes are now unique (CD-ROMs `0,1,…`, root after them).
  Validated: install-complete ejects the ISO (`query-block` inserted→false,
  state `installing`→`running`); cloud-init still configures the guest with its
  seed now an ide-cd (no regression).
- **QEMU snapshot restore was unimplemented.** `POST /v1/snapshots/:id/instantiate`
  was gated Firecracker-only. Two parts: (1) the agent's `snapshot()` did
  migrate-to-file (RAM) but never captured the disk — despite a comment claiming
  it did — so a restore had nothing consistent to boot. It now finds the root
  disk via QMP `query-block` and copies the qcow2 overlay to `<snap>/disk.qcow2`
  while the guest is paused. (2) `instantiate` now has a QEMU path: it clones the
  captured disk into a new VM and reuses `create_and_start_qemu` to boot it.
  Validated: create captures `state.qmp` + `disk.qcow2`; instantiate yields a new
  VM that boots into the snapshot's disk state (restored guest reports the source
  VM's hostname). This is a consistent cold restore (revert-to-snapshot); the
  migrate-to-file RAM image is not yet replayed (live-resume is a future add).
- **A guest reboot powered the VM off (agent-side).** QEMU was always spawned
  with `-no-reboot`, so an in-guest `reboot` exited the VMM. That flag is needed
  only for ISO installers (their post-install auto-reboot would otherwise loop
  into the still-attached installer CD). It's now driven by a `no_reboot` flag
  on `VmSpec`/`BootRequest` that the manager sets only for installer VMs; normal
  VMs reboot in place. Validated: a normal VM's QEMU survives `sudo reboot`
  (same PID); installer VMs still get `-no-reboot`.
- **Deleting a QEMU VM leaked its TAP.** `destroy` tore down the process but left
  `tap-<id>` on the bridge. It now deletes the primary TAP (reconstructed as
  `tap-<vm_id[:8]>`; no-op for user-mode-net VMs). Validated: the tap is gone
  from `fcbr0` after delete.
- **Data disks can now be hot-added/removed live (QMP).** Previously a disk
  created on a running QEMU VM only applied on the next boot. The agent now
  pre-allocates spare `pcie-root-port`s at boot (q35's `pcie.0` can't hotplug),
  `disk_add` `device_add`s onto a free root-port, and the manager's
  `create_drive`/`delete_drive` call the agent's QMP add/remove for running QEMU
  VMs (best-effort; the drive is still persisted so it also survives a restart).
  Validated: adding a 1 GiB disk to a running VM makes the guest's block-device
  count go 1→2 with no restart, and deleting it takes it back to 1.

### Validated this round (full-stack, stock Ubuntu 24.04 host)
- **ISO install:** `POST /v1/vms` with `installer_iso_id` + blank disk → VM
  enters `installing`, boots the installer from the ISO via OVMF/UEFI, VNC
  framebuffer shows the live Subiquity installer.
- **Device extras:** virtio-rng (`/dev/hwrng`, active source `virtio_rng.0`),
  virtio-vsock (`/dev/vsock` + modules, guest-cid wired), virtio-balloon (guest
  lspci) all confirmed inside the guest.
- **Multi-NIC:** a 2-NIC VM shows two virtio-net interfaces in the guest
  (`enp0s3`+`enp0s4`), both up.
- **Snapshots (create):** `POST /v1/vms/:id/snapshots` → QMP migrate-to-file
  writes a full ~600 MiB VM+RAM state; listed via the API.
- **Backup:** `POST /v1/vms/:id/backup` → consistent qcow2 of a running VM.
- **UI:** `apps/ui` builds clean against the manager (all VM/storage/volume/
  template routes compile).

### Known issues (QEMU, found in the same testing — not yet fixed)
- **TPM (swtpm) needs an AppArmor accommodation on Ubuntu (packaging).** TPM 2.0
  works end-to-end (validated: guest gets `/dev/tpm0` + `tpm_version_major=2`),
  but Ubuntu's `swtpm` AppArmor profile confines swtpm's state/socket paths and
  denies the agent's per-VM dir under `FC_RUN_DIR` (`/srv/fc`) out of the box.
  The validated workaround is a one-line `local/usr.bin.swtpm` include granting
  the run dir (profile stays in enforce). The agent installer should ship this
  snippet (or store swtpm state under an already-allowed path like
  `/var/lib/swtpm/`).
- Data-disk volume directories under a storage root that overlaps the agent's
  run dir are misdetected as orphan VMs by the reconciler (noisy cleanup of
  non-existent scopes/socks; the disk files themselves are not deleted).
- `guest_ip` stays null for bring-your-own images: IP reporting relies on the
  in-guest agent, which isn't present in stock cloud images.

## [0.5.0-alpha.1] - 2026-06-08

**Alpha** — first pluggable-VMM release. Adds **QEMU** as a second VMM
backend alongside Firecracker, turning NQRust-MicroVM into a platform
that runs both fast microVMs (Firecracker) and full classic VMs (QEMU:
UEFI Linux, Windows, bring-your-own-ISO). Download and test; **not yet
production-ready** — see caveats below.

### Added
- **Pluggable VMM backend abstraction** (`crates/nexus-vmm`): a
  `VmmDriver` trait + `VmmKind` / `GuestOs` / `BootMode` / `ImageKind`
  enums + a per-backend `FeatureSupport` matrix. Firecracker is a
  thin trait-adapter over the existing path (unchanged behaviour);
  QEMU is a new driver.
- **QEMU q35 + KVM driver**: UEFI/OVMF boot, virtio-blk / virtio-net,
  serial UDS console, optional VNC, QMP lifecycle, snapshot via QMP
  migrate, swtpm (TPM 2.0 for Windows 11), virtio-balloon / -rng /
  -vsock, VFIO PCI passthrough.
- **VM-mode in the UI**: create wizard now offers microVM (Firecracker)
  vs VM (QEMU) with disk-image / installer-ISO / VNC / SSH-key inputs.
- **Image registry**: `image_kind` discriminator (linux_kernel /
  linux_disk / uefi_disk / installer_iso), UEFI NVRAM template path,
  dedicated upload buttons, and **virt-v2v VMware VMDK import**.
- **ISO install lifecycle**: `installing` VM state + browser noVNC
  console + one-click "Install Complete" (QMP CD-ROM eject).
- **Day-2 ops for QEMU VMs** (UI + API): live migration (full
  target-side orchestration), HA reschedule, VM backup (chunked
  nexus-backup for volume-backed VMs, qemu-img for overlays),
  cloud-init / cloudbase-init credential + SSH-key seeding.
- **Resource orchestration**: per-VM `systemd-run` cgroup limits
  (MemoryMax / CPUQuota / MemorySwapMax=0) + per-host atomic vcpu/mem
  reservation so Firecracker and QEMU don't over-commit a shared host.
- **Storage backend pairing**: QEMU disks route through the 0.4.x
  storage registry (local_file / iSCSI / NFS / SPDK / TrueNAS).
- DB migration `0040_vmm_backends.sql` — additive / forward-only.

### Alpha caveats (read before deploying)
- **Validated end-to-end on this build:** QEMU UEFI Linux cloud-image
  VM create → pause → resume → delete (dev mode). Everything else is
  code-complete + unit-tested but **not yet exercised against real
  infrastructure**: Windows install, real iSCSI/NFS/SPDK, the
  production sudo/systemd-run/cgroup path, TAP bridging for QEMU,
  cross-host live migration, auto-HA, and virt-v2v.
- **Dev escape hatches must stay OFF in any real deployment:**
  `AGENT_NO_SUDO`, `AGENT_USER_MODE_NET`, `MANAGER_TEST_MODE`,
  `LICENSE_DEV_MODE`. They bypass cgroup isolation, real networking,
  and licensing respectively.
- **Optional host packages** for full functionality: `swtpm` (Windows
  11 TPM), `virtio-win` ISO (Windows drivers), `genisoimage`/`xorriso`
  (cloud-init seed), `libguestfs-tools` (virt-v2v). The platform
  degrades with warnings when absent.
- No security review of the new routes yet; treat as untrusted-input
  surface until reviewed.

## [0.4.1] - 2026-05-14

Patch release rolling up post-v0.4.0 fixes surfaced while shipping
the release: a real UI bug in the storage backend dialog, the
installer's non-interactive entry point that was a stub since the
file was created, and three release-pipeline workflow fixes that
unblocked the air-gapped bundle build for the first time since
v0.3.0.

### Fixed
- **UI: storage backend dialog grew off-screen with advanced options**.
  Expanding SMB or iSCSI + LVM advanced fields pushed the dialog to
  ~1263px tall — Cancel and Add buttons clipped below the viewport.
  Cap `DialogContent` at `max-h-[90vh]` with flex-column layout; the
  form body scrolls internally with the header and footer pinned
  (commit `837b9b6`).
- **Installer: `--non-interactive` was a stub**. `run_non_interactive`
  printed "Non-interactive installation not yet implemented" and
  exited 0, leaving the Test Installer CI red since November 2025
  and any scripted production install dead in the water. Implemented
  by reusing `executor::run_installation` (the same orchestrator the
  TUI uses) and streaming `InstallMessage` events to stdout, with a
  clear root-required error when run as non-root (commit `b7aed60`).
- **Installer config.sh: glob matching used `[ ]` instead of `[[ ]]`**.
  Two `[ "$INSTALL_COMPONENTS" == *"manager"* ]` checks silently
  evaluated to false (POSIX `[` treats `*` literally), so the
  generated `config.yaml` always reported `manager: false` and
  `agent: false` regardless of `--mode`. Caught by shellcheck SC2081
  in the new Test Installer workflow (commit `ae8d1c6`).

### CI
- **Air-gapped bundle: dropped `sudo apt-get`** on the self-hosted
  Arch (omarchy) runner; replaced with a tool-presence check that
  fails fast with a pacman hint. Bundle build had been red since
  v0.3.0 (commit `09cdcb4`).
- **Air-gapped bundle: pnpm now ships as `.tar.gz`** (since v11),
  not a bare binary. Update `scripts/airgap/bundle-node.sh` to
  download and extract the tarball + `dist/` runtime tree (commit
  `66e8dd8`).
- **Test Installer rewritten** to build the installer from source,
  verify the CLI surface (`--help` for install + uninstall both
  list `--non-interactive`), assert the non-interactive path is no
  longer a stub, and shellcheck every `lib/*.sh` at severity=error.
  Replaces the old workflow that tried full systemd / postgres /
  KVM installs in GHA containers — paths now exercised in
  `infra/test/*-runner.sh` instead.

## [0.4.0] - 2026-05-14

Adds SMB / CIFS as a first-class external storage backend, mirroring the
NFS integration delivered in v0.3.0. The agent owns the privileged
`mount.cifs` call and a per-backend 0600 credential file (Proxmox-style,
outside the DB); the manager stays unprivileged and configures the
backend through the existing storage_backends API + UI.

Verified end-to-end inside a fresh Ubuntu 24.04 KubeVirt VM (Firecracker
nested-KVM), against a real Samba 4.19.5 server with `mount.cifs` from
`cifs-utils 7.5`: 19/19 assertions across backend CRUD, validation,
health probe, anonymous (guest) backend, Firecracker VM lifecycle with
rootfs on the SMB share, edit-in-place password rotation, and protected
backend delete. See `infra/test/smb-runner.sh` for the runner, and
`infra/test/smb-docker-runner.sh` for the lower-level privileged-Docker
variant that exercises the agent's `/v1/storage/smb/*` routes directly
(27/27).

### Added
- **`smb` storage backend (CIFS)** — Vendor-agnostic SMB share support, parallel to `nfs`. Agent runs `mount.cifs` with per-backend credential files (`/etc/nqrust/storage-creds/<id>.cred`, mode 0600). Manager talks to agent over `/v1/storage/smb/*` for set/clear credentials, mount/umount, file lifecycle (create_file, delete_file, snapshot, clone_from_path, clone_from_snapshot).
- **UI form for SMB** with authenticated and anonymous (`-o guest`) modes, password rotation in the Edit dialog, and a typed SMB-version select (`default` / 2.0 / 2.1 / 3 / 3.0 / 3.11). Domain, subdir, and freeform mount options exposed under "Show advanced".
- **Host package**: `cifs-utils` added to apt + dnf installer flows and to the air-gapped Debian bundle.
- **Migration `0039_smb_backend_kind.sql`** — allows `kind = 'smb'` in the `storage_backend` table CHECK constraint (forward-only, per release migration policy).
- `docs/runbooks/smb-troubleshooting.md` — eight failure modes (exit 13/32, version mismatch, anonymous, password rotation, probe timeout, missing cred file, etc.) with reference commands.
- `infra/test/smb-docker-runner.sh` — privileged-container E2E test that brings up Samba and exercises every agent SMB route (set/clear credentials, mount/umount, idempotency, create/delete files, snapshot, clone-from-snapshot, clone-from-path, anonymous mount, wrong-password rejection).

### Changed
- `CreateStorageBackendReq` accepts an optional top-level `password` field for SMB; it is never persisted to the DB but is forwarded to the agent on create/update.
- UI `Field` type extended with `"password"` and `"select"` (with `options`) so the storage form schema can describe each backend kind declaratively.
- `BackendKind` enum + wire string `"smb"` added; `Smb` variant registered in the registry, config validator, and health probe (`df -B1 --output=used,size` for capacity).

## [0.3.0] - 2026-05-09

Stable release. Same code as `0.3.0-alpha.2` — re-tagged after the
in-VM integration suite (23/23) ran clean against the released musl
artifact, confirming the alpha label no longer reflected reality.
Aggregated content of `0.3.0-alpha.1` + `0.3.0-alpha.2` shown below.

## [0.3.0-alpha.2] - 2026-05-09

Bug-fix alpha brings the in-VM E2E integration test suite to 23/23
passing. Two iscsi_lvm bugs found and fixed during the test run:

### Fixed
- **`ensure_volume_registered` failed for block-device rootfs paths**
  (iscsi_lvm, generic iscsi). `fs::metadata().len()` returns 0 for
  block devices, which violated the `positive_size` CHECK constraint
  on the `volume` table — and as a side effect no `volume_attachment`
  row got written, so `lookup_rootfs_volume_handle` returned None and
  the `deactivate_volume` hook never fired on stop. Replaced with a
  direct attachment INSERT when `provision_rootfs` already provided
  the volume handle (commit `98c99a6`).
- **`restart_vm` rejected `/dev/<vg>/<lv>` paths**. `ensure_allowed_path`
  only permits `MANAGER_IMAGE_ROOT` and `MANAGER_STORAGE_ROOT` subtrees;
  backend-resolved block-device paths from `host_path_for()` are
  trusted (they came from a backend we control, not user input) and
  now bypass the check (commit `49eb4a7`). VM start used to return 500
  on iscsi_lvm-backed VMs after a stop.

### Added
- `infra/test/iscsi-alpha-vm.yaml` — KubeVirt VM spec (Ubuntu 24.04 +
  bridge networking + nested-KVM-friendly) for running the integration
  suite without TrueNAS.
- `infra/test/iscsi-alpha-install.sh` — installs the alpha into the
  test VM, falling back to the prior stable for kernel/rootfs.
- `infra/test/iscsi-alpha-runner.sh` — comprehensive runner: 23
  assertions across backend CRUD, validation, initialize lifecycle,
  VM lifecycle on iscsi_lvm, and live registry behaviour.
- `infra/test/HANDOFF.md` — operator runbook for replaying the test
  inside a fresh KubeVirt VM.

## [0.3.0-alpha.1] - 2026-05-05

Alpha release introducing the `iscsi_lvm` storage backend (vendor-agnostic
shared block storage), live registry updates without manager restart, and
the platform auto-update mechanism.

### Added
- Platform auto-update: Settings → Updates page lets admins apply new releases either by uploading a `.nqupdate` bundle (airgap) or by enabling internet checks against a configured manifest URL. Apply order is manager → agents (rolling) → UI; running VMs are not disturbed by agent restart.
- **`iscsi_lvm` storage backend** — vendor-agnostic auto-provisioning of per-VM block devices on top of any iSCSI target. Mirrors Proxmox VE's LVM-on-iSCSI mode. Adds `BackendKind::IscsiLvm`, `activate_volume`/`deactivate_volume` trait hooks, agent routes under `/v1/storage/iscsi_lvm/*`, and a manager `POST /v1/storage_backends/:id/initialize` endpoint with destructive-confirmation UI flow. See `docs/runbooks/iscsi-lvm-troubleshooting.md`.
- **NFS auto-mount via the agent** — manager runs unprivileged and delegates `mount.nfs` to the agent over `/v1/storage/nfs/*` so operators don't need to SSH to mount NFS exports manually.
- **Storage backend live registry** — adding or deleting a backend through the UI is reflected in the manager's in-memory registry immediately; no restart needed before VM-create can pick up the new backend.
- **UI-sourced backends survive manager restart** — `storage_backend.source` column tracks `'toml'` vs `'ui'`; the startup TOML reconciler only soft-deletes rows it owns.
- **Tiered backend kind dropdown** — Add Backend wizard shows three recommended kinds by default (`local_file`, `nfs`, `iscsi_lvm`) with "Show advanced kinds" disclosure for `iscsi`, `truenas_iscsi`, `spdk_lvol`. Default selection is `local_file` (zero-deps).
- **Host package dependencies expanded** — installer + air-gapped bundle now ship `open-iscsi`, `lvm2`, `qemu-utils`, `nfs-common`. `iscsid` is enabled automatically post-install.

### Changed
- Manager and agent binaries are now installed under `/opt/nqrust/bin/<name>.<version>` with a `<name>` symlink, to support atomic self-update.
- systemd units now set `RestartForceExitStatus=42` so a clean self-update exit triggers a restart on the new binary.
- `ControlPlaneBackend` trait gains `probe()`, `host_path_for()`, `activate_volume()`, and `deactivate_volume()` methods (default no-ops). `iscsi_lvm` overrides them; other backends inherit the defaults.
- VM lifecycle calls `activate_volume` before Firecracker spawn and `deactivate_volume` on stop. No-op for stateless backends; iscsi_lvm uses these for `lvchange -aey` exclusive activation.

## [0.1.0] - 2024-XX-XX

### Added

#### Core Platform
- **Manager Service**: Central orchestration service for VM lifecycle management
  - REST API (Axum-based) for VM operations
  - PostgreSQL database with SQLx ORM
  - Automatic database migrations on startup
  - OpenAPI/Swagger documentation
  - Health check endpoint

- **Agent Service**: Host-level VM execution via Firecracker
  - KVM-based microVM isolation
  - Firecracker VMM integration
  - Unix domain socket communication
  - Multi-host support with auto-registration
  - Heartbeat monitoring

- **Guest Agent**: In-VM metrics collection
  - CPU, memory, disk, network metrics
  - Automatic IP reporting to manager
  - Static musl binary for portability
  - Auto-start on VM boot (systemd/OpenRC/sysvinit)

#### Virtual Machine Management
- Complete VM lifecycle (create, start, stop, pause, resume, delete)
- 5-step VM creation wizard
- Multiple boot source support (kernel + rootfs)
- Configurable vCPU and memory allocation
- Multiple network interfaces (NICs)
- Multiple block devices (drives)
- Browser-based terminal access via WebSocket
- Real-time metrics streaming via WebSocket
- VM snapshots (full and differential)
- Snapshot restore functionality
- VM templates for reusable configurations

#### Linux Distribution Support
- **Alpine Linux** (minimal, musl-based)
- **BusyBox** (ultra-minimal)
- **Ubuntu 24.04 LTS** (systemd, cloud-init)
- **Debian 12 Bookworm** (systemd, cloud-init)
- Distribution-aware credential injection
- Automatic init system detection
- Cloud-init support for Ubuntu/Debian
- Build scripts for custom rootfs images

#### Container Management
- Container-per-VM architecture for strong isolation
- Docker Remote API compatibility
- Alpine Linux + Docker daemon in microVM
- Bridge networking for external access
- Container lifecycle management
- Image pull from registries

#### Serverless Functions
- Function execution in isolated microVMs
- Runtime support: Node.js, Python, Ruby
- HTTP invocation API
- Function logs and stdout/stderr capture
- Browser-based code editor (Monaco)
- Automatic function packaging

#### Infrastructure Management
- **Networks Registry**
  - Bridge network management
  - VLAN support (802.1Q tagging)
  - Auto-registration on VM creation
  - NAT and bridged modes

- **Volumes Registry**
  - Central volume tracking
  - Support for ext4, qcow2, raw formats
  - Volume attachment/detachment
  - Auto-registration for rootfs

- **Hosts Management**
  - Agent registration and discovery
  - Real-time host metrics
  - Heartbeat monitoring
  - Multi-datacenter support

- **Image Registry**
  - Kernel and rootfs image management
  - DockerHub browser integration
  - Local file upload support
  - Image metadata tracking

#### Web UI (Next.js 15)
- Modern React 19 with TypeScript
- shadcn/ui component library
- Tailwind CSS 4 styling
- TanStack Query for state management
- Dashboard with resource overview
- VM management pages
- Container management UI
- Function editor with syntax highlighting
- Real-time terminal (xterm.js)
- Live metrics charts
- Responsive design

#### Installation & Deployment
- Automated installer script
- Multiple installation modes (production, dev, manager, agent)
- systemd service integration
- Network bridge auto-setup
- Firecracker binary management
- Database setup automation
- Uninstaller with cleanup options

#### CI/CD Pipeline
- GitHub Actions workflows
- Lint checks (rustfmt, clippy)
- Unit and integration tests
- Multi-profile builds (debug, release)
- UI build verification
- Security audit (cargo-audit)
- Shell script validation (shellcheck)
- Self-hosted runner support

### Security
- Firecracker microVM isolation (kernel-level)
- Per-VM network namespacing
- No shared kernel between VMs
- Secure credential injection
- Input validation on all API endpoints

### Performance
- sccache for faster Rust compilation
- Cargo workspace caching
- Optimized LLD linker
- Stripped release binaries
- Static musl builds for guest-agent

### Documentation
- Comprehensive README
- Feature documentation (FEATURES.md)
- Container guide (CONTAINER.md)
- Network management guide (NETWORKING.md)
- Volume management guide (VOLUMES.md)
- Template documentation (TEMPLATES.md)
- Quick start guide (RUN.md)
- Development instructions (CLAUDE.md)

### Known Limitations
- x86_64 architecture only (no ARM support yet)
- Single region deployment
- No built-in authentication/authorization (planned for v0.2.0)
- Container UI needs implementation
- Template UI partially implemented
- No live migration support

### Requirements
- Linux host with KVM support
- Ubuntu 22.04+ / Debian 11+ / RHEL 8+
- 2GB+ RAM minimum
- 20GB+ disk space
- PostgreSQL 14+
- Node.js 20+ (for UI)

---

## Future Plans

### v0.2.0 (Planned)
- User authentication and RBAC
- Multi-tenant support
- Resource quotas
- API rate limiting
- Audit logging

### v0.3.0 (Planned)
- ARM64 support
- GPU passthrough
- Custom kernel support
- Performance monitoring dashboard
- Alerting system

[Unreleased]: https://github.com/user/nqrust-microvm/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/user/nqrust-microvm/releases/tag/v0.1.0

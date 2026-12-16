# Threat model: libblockdev

## Privilege boundary

libblockdev is a C library for probing and manipulating Linux block devices.
Its plugins perform operations such as filesystem mounting and resizing,
partitioning, encryption, and volume management. These operations normally run
as root. A trusted administrator deliberately performing a privileged
operation is expected behavior.

The important boundary is between a less-privileged user and a privileged
application that uses libblockdev. For example, `udisksd` runs as root and
uses polkit to authorize D-Bus requests. Depending on the policy, an active
local user can perform limited operations, such as mounting removable media,
without administrator authentication. Authorization for an operation on one
device does not grant root privileges or permission to affect other devices
or host files. The application decides who may perform an operation;
libblockdev must carry out that operation without unintended privileged
side effects.

## Untrusted inputs and priorities

- Treat storage media and disk images supplied by users as untrusted,
  including filesystem and partition metadata, labels, and identifiers.
  Consider probing as well as explicit requests to modify devices.
- Treat values passed through by a privileged application as untrusted
  where the requester can influence them. This can include labels, filenames,
  device paths, and operation options. Account for any validation in the
  calling application when assessing reachability.
- Prioritize filesystem operations in `src/plugins/fs/`, storage plugins in
  `src/plugins/`, and shared command execution and device handling in
  `src/utils/`. Pay particular attention to helper argument handling, mount
  restrictions (including temporary mounts), device and path resolution,
  and memory safety in the privileged process. Include unintended reads,
  writes, or disclosure of secrets across user or device boundaries.

Assume the operating system, installed helper programs and plugins, and
root-owned configuration are trusted. Issues requiring pre-existing root
control of those components are outside this model. A flaw solely in
udisks's authorization policy or in a dependency belongs to that project;
unsafe use of a dependency by libblockdev is in scope.

Many functions accept `extra` options (`BDExtraArg`) or a mount options
string. By design, these are passed to the helper program or mount as given,
so callers can use any option the tool supports, and libblockdev does not
validate them. Being able to pass arbitrary options through these parameters
is not a libblockdev vulnerability; deciding which options a requester may
supply is the calling application's responsibility. It is in scope if
libblockdev changes their meaning, for example by splitting one value into
several arguments. Arguments that libblockdev builds from its other
parameters, such as labels, UUIDs, device paths, and sizes, must never be
interpreted as options or as additional arguments.

## Out of scope

- `tests/`, `misc/`, `dist/`, `plans/`, `scripts/`, `docs/`, and CI
  configuration.
- The `lvm-cache-stats` and `vfat-resize` utilities in `tools/`. They are
  run directly by an administrator and are not installed setuid.
- Callers that already act with full administrator authority, such as
  installers (Anaconda through blivet) or scripts running as root.

## Severity and precedents

Rate the impact at the boundary the attacker can actually reach. Identify
the caller and entry point, the permissions or session required, which inputs
the attacker controls, and which protections the caller applies. For udisks,
distinguish behavior under normal polkit policy from behavior that requires
a custom policy or administrator authentication.

- **Critical:** Broadly reachable root compromise with little or no prior
  access, for example through automatic handling of attacker-controlled media.
- **High:** A local user with limited storage permissions can gain root or
  cause a comparably serious breach of host confidentiality or integrity.
  [CVE-2025-6019](https://access.redhat.com/security/cve/cve-2025-6019)
  is an example: a temporary mount used during XFS resize omitted security
  restrictions, turning a delegated storage operation into local root
  escalation through udisks.
- **Medium:** A bounded but meaningful impact, such as crashing the privileged
  storage service or causing a limited unauthorized disclosure or modification.
- **Low:** A limited contract or behavior violation confined to resources
  the requester already controls.
  [CVE-2026-111581](https://access.redhat.com/security/cve/cve-2026-111581)
  is an example: a requested NTFS or VFAT label could be interpreted as a helper
  option. The demonstrated effect through udisks was a label change that
  reported success without taking effect, with no demonstrated privilege
  escalation or cross-user impact.

Rate memory-safety bugs in the privileged process, such as out-of-bounds
access, use-after-free, or double free, by demonstrated impact. A reachable
crash of the privileged service is Medium. Rate it higher only with a
demonstrated path to code execution or privilege escalation.

## Test environment

The scanner image builds the library, plugins, tools, and Python bindings
in place under `/src`. The test suite runs against this build without
installing it.

- `python3 tests/run_tests.py --include-tags nostorage` runs the tests that
  do not need block devices. It works offline without root, the system
  D-Bus, or kernel modules; tests needing those are skipped.
- Run a single test class or method by its module-qualified name, for
  example `python3 tests/run_tests.py utils_test.UtilsExecLoggingTest`.
- The other tests create loop, device-mapper, LIO (targetcli), and other
  devices. They require root, the relevant kernel modules, udev, and the
  system and LVM D-Bus services, and they change system state. Run them
  only in a disposable VM.

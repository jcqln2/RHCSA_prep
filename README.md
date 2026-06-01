# RHCSA prep (EX200)

Personal study workspace for the [Red Hat Certified System Administrator exam (EX200)](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam).

- **Exam base:** Red Hat Enterprise Linux 10
- **Format:** Hands-on, performance-based tasks
- **Persistence rule:** Configurations must survive reboot without intervention (verify after you practice)

## Repository layout

```text
RHCSA_prep/
├── README.md
├── competencies/
│   ├── understand-and-use-essential-tools/
│   │   ├── notes/
│   │   ├── labs/
│   │   ├── scripts/
│   │   ├── commands/
│   │   └── tasks/
│   ├── manage-software/
│   ├── create-simple-shell-scripts/
│   ├── operate-running-systems/
│   ├── configure-local-storage/
│   ├── create-and-configure-filesystems/
│   ├── deploy-configure-and-maintain-systems/
│   ├── manage-basic-networking/
│   ├── manage-users-and-groups/
│   └── manage-security/
├── mock-exams/
│   ├── notes/
│   └── tasks/
├── lab-env/
│   └── notes/
└── resources/
    └── notes/
```

Each competency folder under `competencies/` has the same five subfolders: `notes`, `labs`, `scripts`, `commands`, `tasks`.

## EX200 objective mapping

Folders under `competencies/` align with the official EX200 study categories.

| Folder | Official objective (summary) |
|--------|------------------------------|
| `understand-and-use-essential-tools` | Shell, redirection, grep, SSH, archives, permissions, links, man/docs |
| `manage-software` | RPM repos, install/remove; Flatpak repos and packages |
| `create-simple-shell-scripts` | `if`/`test`, loops, `$1`…, command substitution in scripts |
| `operate-running-systems` | Boot/targets, rescue, processes, tuning, journals, services, `scp`/`rsync` |
| `configure-local-storage` | GPT partitions, PV/VG/LV, UUID mounts, swap non-destructively |
| `create-and-configure-filesystems` | ext4/XFS/VFAT, NFS, autofs, extend LVs, permission fixes |
| `deploy-configure-and-maintain-systems` | cron/at/timers, services, targets, time, packages, bootloader |
| `manage-basic-networking` | IPv4/IPv6, DNS, network at boot, firewalld restrictions |
| `manage-users-and-groups` | Users, passwords/aging, groups, privileged access |
| `manage-security` | firewalld, umask, SSH keys, SELinux modes/contexts/ports/booleans |

## Where to put your work

### Per competency (`competencies/<objective>/`)

| Subfolder | Intended content |
|-----------|------------------|
| `notes/` | Concepts, gotchas, what the grader likely checks |
| `labs/` | Step-by-step lab you ran and outcomes |
| `scripts/` | `.sh` files you wrote or adapted |
| `commands/` | Copy-paste command sequences and one-liners |
| `tasks/` | Self-written scenarios (prompt + your solution path) |

### Cross-cutting areas

| Path | Intended content |
|------|------------------|
| `mock-exams/notes/` | Timed session debriefs, score, time used |
| `mock-exams/tasks/` | Full or partial exam-style prompts you reuse |
| `lab-env/notes/` | VM names, IPs, topology, rebuild steps (no passwords or keys) |
| `resources/notes/` | Bookmarks, doc paths, course and exam links |

## Suggested naming (optional)

- Labs: `labs/2026-06-01-nfs-autofs.md`
- Tasks: `tasks/storage-extend-lv.md`
- Scripts: `scripts/check-disk-usage.sh`
- Commands: `commands/firewalld-rich-rules.md`

## Git and empty folders

Git does not track empty directories. Until you add a file under a folder, only files you create (such as this `README.md`) appear in commits. All directories exist on disk after setup; the first file you add under a path is when that path enters version control.

### Hi, I'm Lakshmipathi

Linux engineer. 20 years of open source — from kernel modules to web platforms to Android apps.

I build tools across **filesystems, infrastructure, and developer platforms**.

#### Awards & press

- [**FOSS India Awards**](http://www.giis.co.in/LFY.png) winner (giis)
- Featured in **Linux For You** (India), [**Linux Format**](http://www.giis.co.in/giis_LXF.jpg) (UK), [**CT Magazine**](https://giis.co.in/ct_pg1_Jan_2014.jpg) (Germany), [**Genbeta**](https://bit.ly/37S64BH) (Spain)
- **Certified Kubernetes Administrator** (CKA)
- Speaker at [**FOSSASIA**](https://www.youtube.com/watch?v=pTxi-APR3J4)

#### Filesystem tools

- **[dduper](https://github.com/Lakshmipathi/dduper)** — Fastest way to deduplicate files on BTRFS. Uses filesystem checksums instead of userspace hashing. Written in Rust and Python.
- **[giis](https://github.com/Lakshmipathi/giis)** — Undelete files from ext3 filesystems. Won [FOSS India Awards](http://www.giis.co.in/LFY.png).
- **[giis-ext4](https://github.com/Lakshmipathi/giis-ext4)** — ext4 file recovery using ext2lib and sqlite3 for inode tracking. [Demo](http://giis.co.in/giis-ext4_recovery.ogv).
- **[extcarve](https://github.com/Lakshmipathi/extcarve)** — Forensic file carving tool. Recovers files using magic byte signatures from damaged filesystems.
- **[ChainsawFS](https://github.com/Lakshmipathi/chainsawfs)** — Linux kernel module that auto-deletes oldest files when disk is full. Custom ext2 filesystem. [Demo](http://giis.co.in/chainsaw.ogv).
- **[expirer](https://github.com/Lakshmipathi/expirer)** — Set expiry dates on files. They get auto-deleted when the time comes.
- **[minili](https://github.com/Lakshmipathi/minili)** — Entire Linux distro in 3.8MB. Built from scratch using Linux From Scratch. [Download ISO](http://giis.co.in/minili.iso).

#### BTRFS kernel work

- **dump-csum** — Patch to btrfs-progs exposing filesystem checksums to userspace. [First posted in 2015](https://stackoverflow.com/a/34163236/246365), powers dduper.
- **btrfs-progs** — Contributed [patches](https://patchwork.kernel.org/project/linux-btrfs/list/?submitter=144071) to BTRFS tools and xfstests.
- **[BTRFS-CI](https://gitlab.com/giis/btrfs-progs/pipelines)** — Built GitLab CI pipeline for kernel image creation and automated testing with QEMU.
- **[Scrub test cases](https://btrfs.wiki.kernel.org/index.php/Scrub_corruption_cases)** — Developed corruption test scenarios for BTRFS scrub verification.

#### Web & infrastructure

- **[webminal.org](https://www.webminal.org)** — Learn Linux in your browser. Full platform with Flask backend, Docker/LXC containers, multiple editors, and eBPF monitoring. Running for 15 years. [IDE demo](https://www.youtube.com/watch?v=GW72o6E6Lbg).
- **[DistroQA](https://gitlab.com/giis/distroQA)** — Automated Linux ISO testing using containers. [FOSSASIA talk](https://www.youtube.com/watch?v=pTxi-APR3J4).

#### Android apps

- **Parted4Android** — Ported GNU parted to Android with custom UI for partition management. [Demo](https://www.youtube.com/watch?v=PtHSiNQ-9z4).
- **SpaceMachine** — Use SD card as internal storage on Android. [Demo](https://www.youtube.com/watch?v=Ze9CnCwrfbA).
- **Link2Cloud** — Run apps directly from cloud storage via sshfs. [Demo](https://www.youtube.com/watch?v=KpmVVDBpsCE).
- **[Optimising App Fixer](https://play.google.com/store/apps/details?id=in.co.giis.optimisingappfixer)** — Fixed the infamous "Optimising App" boot loop by debugging Zygote process.

#### Skills

```
Filesystems    BTRFS, ext2/3/4, XFS, OneFS
Languages      C, Python, Rust, Go, Bash
Infra          Kubernetes (CKA), Docker, AWS, GCP, Ansible, Pulumi
Kernel         eBPF, xfstests, QEMU, KernelCI
```

#### Get in touch

- Blog: [giis.co.in](https://giis.co.in)
- Email: lakshmipathi.g@gmail.com

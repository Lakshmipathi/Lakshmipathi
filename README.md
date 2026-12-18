### Hi, I'm Lakshmipathi

Linux engineer. 21 years of open source — from kernel modules to web platforms to Android apps. Creator and Co-founder www.webminal.org

I build tools across **filesystems, infrastructure, and developer platforms**.

#### Awards & press

- [**FOSS India Awards**](http://www.giis.co.in/LFY.png) winner (giis)
- Featured in **Linux For You** (India), [**Linux Format**](http://www.giis.co.in/giis_LXF.jpg) (UK), [**CT Magazine**](https://giis.co.in/ct_pg1_Jan_2014.jpg) (Germany), [**Genbeta**](https://bit.ly/37S64BH) (Spain)
- Speaker at
  [**FOSSUnited**](https://www.youtube.com/live/7ChxYYjlvpc?t=8610)
  [**OpenSourceIndia**](https://www.opensourceindia.in/osi-speakers-2026/lakshmipathi-ganapathi/)
  [**FOSSASIA**](https://www.youtube.com/watch?v=pTxi-APR3J4)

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

## 📱 My Android apps on Google Play

**639 user reviews** across **7 apps** · **27 languages** · **476 different device models** · 2016–2020
### 💬 Top user comments

**Optimizing Apps fix**

> "This is the only REAL answer to the problem i could find on the whole internet. Many people give many advices, like: -rebooting with or without the recharging cable connected -rebooting with or without the SD card in its slot -many many more else. Almost everybody advices to do a factory reset if all of their methods have proven uneffective. They just don't work, because they don't address the problem. Moreover, a factory reset wouldn't work for me for just one simple reason: i have no app installed on my phone. The apps involved are ALL system apps. That means that a factory reset would not solve the problem, or at least it would just temporarily. Thank you so much, such a comprehension of how things work, and such a capacity of creating a solution so easy for the everyday user. Thanks to you so my reboot now only lasts less than 1 min, before it was more than 20 minutes. 5 stars are just not enough." — ★★★★★, 2019

> "This app actually worked on the first attempt. To say that i was surprised is an understatement. The 'App optimization x of xx' problem is pervasive and solutions range from intermediate to advanced … This app bypassed those potential solutions and solved the problem immediately. Well done app developers." — ★★★★★, 2020

> "Ever since rooting it with SU it's been doing the optimizing apps and taking 20 mins to start, downloaded this, hit fix it and Wham, starts straight away, much thanks." — ★★★★★, 2018 (Nexus 4)

> "Brilliant ! One click fix instead of waiting for 114 apps to optimize on every boot. Saved me a lot of hassle." — ★★★★★, 2017

> "Amazingly worked Nexus 10! Thanks! I think it even reduced boot time by 50%!!!" — ★★★★★, 2017

> "A life saver 😍, thanks for this app and your great support" — ★★★★★

> "Developer replied back within 12 hours. My tab is up now … Thanks also to the developer!!" — ★★★★★, 2018

**parted4Android**

> "Best alternative to AParted apps. … Good partitioning and SD card repair tool. In my opinion it's the second best out there! Root required!" — ★★★★★, 2021

> "Super!!! It was the only one that managed to format my GPT SD card into multiple partitions and mount them all!!!" — ★★★★★, 2017 (translated from Portuguese)

> "Worked perfectly using a custom ROM of marshmallow (lineage)." — ★★★★★, 2019

> "Honestly not sure why it has such low ratings. Always works a charm for me!" — ★★★★★, 2018

**Eraser**

> "The best of the best… no need to use a PC. I had partitioned my SD card and then tried in vain to recover it with several apps on PC and Android, but with this app I got the full size of my card back… thank you so much, developer." — ★★★★★, 2016 (translated from French)

**Root Protector**

> "Works great on my Nexus 6 running cm13. Right on!" — ★★★★★, 2016

**RAM Cleanup**

> "About as straight forward as a app can get." — ★★★★★, 2016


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

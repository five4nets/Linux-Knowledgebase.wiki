<html><head></head><body><p>Cool — here’s a project-based learning guide for <strong>Topic 102.1: Design Hard Disk Layout</strong>, pulled from the LPIC-1 Exam 101 Objectives. (<a href="https://www.lpi.org/our-certifications/exam-101-102-objectives/?utm_source=chatgpt.com" title="LPIC-1 Exam 101 and 102 Objectives">Linux Professional Institute (LPI)</a>)</p>
<p>You can use this as a standalone mini-project, or slot it into your roadmap as a focused week. It will give you deep hands-on exposure to disk partitioning, filesystems, layout trade-offs, etc.</p>
<hr>
<h1>🎯 LPIC-1 Topic 102.1 – “Design Hard Disk Layout”</h1>
<p><strong>What you should know/do to satisfy this objective:</strong></p>
<ul>
<li>
<p>Allocate filesystems and swap space. (<a href="https://en.wikibooks.org/wiki/LPI_Linux_Certification/LPIC1_Exam_101/Detailed_Objectives?utm_source=chatgpt.com" title="LPI Linux Certification/LPIC1 Exam 101/Detailed Objectives">Wikibooks</a>)</p>
</li>
<li>
<p>Use separate partitions/disks for different mount points (e.g. <code inline="">/</code>, <code inline="">/home</code>, <code inline="">/var</code>) as necessary. (<a href="https://en.wikibooks.org/wiki/LPI_Linux_Certification/LPIC1_Exam_101/Detailed_Objectives?utm_source=chatgpt.com" title="LPI Linux Certification/LPIC1 Exam 101/Detailed Objectives">Wikibooks</a>)</p>
</li>
<li>
<p>Ensure <code inline="">/boot</code> is placed on a partition that works with the hardware/firmware (BIOS, UEFI, etc.). (<a href="https://en.wikibooks.org/wiki/LPI_Linux_Certification/LPIC1_Exam_101/Detailed_Objectives?utm_source=chatgpt.com" title="LPI Linux Certification/LPIC1 Exam 101/Detailed Objectives">Wikibooks</a>)</p>
</li>
<li>
<p>Understand swap space, its purpose, and sizing. (<a href="https://certblaster.com/exam-objectives-for-lpic-1-exam-101/?utm_source=chatgpt.com" title="Exam Objectives for LPIC-1 Exam 101">certblaster.com</a>)</p>
</li>
<li>
<p>Use or optionally understand LVM (Logical Volume Management) in designing flexibility. (<a href="https://certblaster.com/exam-objectives-for-lpic-1-exam-101/?utm_source=chatgpt.com" title="Exam Objectives for LPIC-1 Exam 101">certblaster.com</a>)</p>
</li>
</ul>
<hr>
<h1>🛠️ Project-Based Learning Guide</h1>
<p>Here’s how to learn and practice this topic step by step, via hands-on project work.</p>

Stage | Tasks | Why It Matters / What You’ll Learn
-- | -- | --
Setup & prep | 1. Create one or more virtual machines (e.g. in VirtualBox, KVM, VMware). Use two or more virtual disks per VM (e.g. Disk A: 20 GB, Disk B: 10 GB). 2. Install a Linux distribution you like (Ubuntu, CentOS, Debian, etc.) but don’t partition everything automatically — do manual partitioning. | Gives you safe labs to experiment without risking your main system. Using multiple disks mimics different scenarios (e.g. /home on separate physical volume).
Experiment with static partitions | 1. During installation or using tools (fdisk, parted), partition as follows: - /boot partition (e.g. 1 GB) - root / (e.g. 15 GB) - swap (size per your RAM) - /home on separate partition 2. Format with different filesystem types (ext4, xfs, btrfs) for different partitions. 3. Mount them and put test data in each to verify correct mounts. | Helps understand filesystem types, mount points, how separate partitions help with organization, performance, security (e.g. separate /var prevents log files from filling root).
Include /var or other special mount points | Simulate a system with high write activity: logs, databases. Move /var to its own partition (or disk). Perhaps put /tmp in one, /srv in another. | Shows trade-offs: isolation, performance, backup strategy, easier recovery, preventing single partition from filling and crashing system.
/boot with firmware constraints | If your VM supports UEFI, use an EFI System Partition (ESP). If BIOS, ensure you have a BIOS Boot partition or /boot in the right place. Try installing with both firmware types to see differences. | Teaches awareness of real hardware constraints: UEFI vs BIOS, alignment, special partitions.
Swap space sizing | Research and test different swap sizes. For example: - small system (RAM 2-4 GB) vs large (RAM 16+ GB). - try swapfile vs swap partition. - simulate out-of-memory by using stress tool to force swap usage. | Understand how swap works, performance implications, whether swap is still relevant with lots of RAM, etc.
Use of LVM / flexible layout | Create a VM with LVM: - physical volumes (PVs) using disks or partitions - volume groups (VGs) - create logical volumes (LVs) for /, /home, maybe /var - experiment resizing LVs, adding new PVs - snapshot (if your distro supports) - possibly migrate data from old partition to LVM volumes. | Shows flexibility: ease of resizing, rollback, manage space more dynamically. Very useful in production.
Backup & recovery scenario | Simulate a failure: e.g. root partition full, or /var partition corrupt. Practice recovering (e.g. booting rescue mode, using fsck, mounting partitions manually, restoring from backups). | Deepens understanding of partitioning consequences; gives confidence you can recover when things go wrong.


<hr>
<p>If you want, I can turn this into a <strong>full lab guide</strong> (with step-by-step commands, scripts, Vagrantfile or VM templates) for Topic 102.1 that you can just run through.</p></body></html>Cool — here’s a project-based learning guide for **Topic 102.1: Design Hard Disk Layout**, pulled from the LPIC-1 Exam 101 Objectives. ([[Linux Professional Institute (LPI)](https://www.lpi.org/our-certifications/exam-101-102-objectives/?utm_source=chatgpt.com)][1])

You can use this as a standalone mini-project, or slot it into your roadmap as a focused week. It will give you deep hands-on exposure to disk partitioning, filesystems, layout trade-offs, etc.

---

# 🎯 LPIC-1 Topic 102.1 – “Design Hard Disk Layout”

**What you should know/do to satisfy this objective:**

* Allocate filesystems and swap space. ([[Wikibooks](https://en.wikibooks.org/wiki/LPI_Linux_Certification/LPIC1_Exam_101/Detailed_Objectives?utm_source=chatgpt.com)][2])
* Use separate partitions/disks for different mount points (e.g. `/`, `/home`, `/var`) as necessary. ([[Wikibooks](https://en.wikibooks.org/wiki/LPI_Linux_Certification/LPIC1_Exam_101/Detailed_Objectives?utm_source=chatgpt.com)][2])
* Ensure `/boot` is placed on a partition that works with the hardware/firmware (BIOS, UEFI, etc.). ([[Wikibooks](https://en.wikibooks.org/wiki/LPI_Linux_Certification/LPIC1_Exam_101/Detailed_Objectives?utm_source=chatgpt.com)][2])
* Understand swap space, its purpose, and sizing. ([[certblaster.com](https://certblaster.com/exam-objectives-for-lpic-1-exam-101/?utm_source=chatgpt.com)][3])
* Use or optionally understand LVM (Logical Volume Management) in designing flexibility. ([[certblaster.com](https://certblaster.com/exam-objectives-for-lpic-1-exam-101/?utm_source=chatgpt.com)][3])

---

# 🛠️ Project-Based Learning Guide

Here’s how to learn and practice this topic step by step, via hands-on project work.

| Stage                                            | Tasks                                                                                                                                                                                                                                                                                                                                                                            | Why It Matters / What You’ll Learn                                                                                                                                                  |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Setup & prep**                                 | 1. Create one or more virtual machines (e.g. in VirtualBox, KVM, VMware). Use two or more virtual disks per VM (e.g. Disk A: 20 GB, Disk B: 10 GB). <br>2. Install a Linux distribution you like (Ubuntu, CentOS, Debian, etc.) but don’t partition everything automatically — do manual partitioning.                                                                           | Gives you safe labs to experiment without risking your main system. Using multiple disks mimics different scenarios (e.g. /home on separate physical volume).                       |
| **Experiment with static partitions**            | 1. During installation or using tools (fdisk, parted), partition as follows: <br>- `/boot` partition (e.g. 1 GB) <br>- root `/` (e.g. 15 GB) <br>- swap (size per your RAM) <br>- `/home` on separate partition <br>2. Format with different filesystem types (ext4, xfs, btrfs) for different partitions. <br>3. Mount them and put test data in each to verify correct mounts. | Helps understand filesystem types, mount points, how separate partitions help with organization, performance, security (e.g. separate `/var` prevents log files from filling root). |
| **Include `/var` or other special mount points** | Simulate a system with high write activity: logs, databases. Move `/var` to its own partition (or disk). Perhaps put `/tmp` in one, `/srv` in another.                                                                                                                                                                                                                           | Shows trade-offs: isolation, performance, backup strategy, easier recovery, preventing single partition from filling and crashing system.                                           |
| **/boot with firmware constraints**              | If your VM supports UEFI, use an EFI System Partition (ESP). If BIOS, ensure you have a BIOS Boot partition or `/boot` in the right place. Try installing with both firmware types to see differences.                                                                                                                                                                           | Teaches awareness of real hardware constraints: UEFI vs BIOS, alignment, special partitions.                                                                                        |
| **Swap space sizing**                            | Research and test different swap sizes. For example: <br>- small system (RAM 2-4 GB) vs large (RAM 16+ GB). <br>- try swapfile vs swap partition. <br>- simulate out-of-memory by using `stress` tool to force swap usage.                                                                                                                                                       | Understand how swap works, performance implications, whether swap is still relevant with lots of RAM, etc.                                                                          |
| **Use of LVM / flexible layout**                 | Create a VM with LVM: <br>- physical volumes (PVs) using disks or partitions <br>- volume groups (VGs) <br>- create logical volumes (LVs) for `/`, `/home`, maybe `/var` <br>- experiment resizing LVs, adding new PVs <br>- snapshot (if your distro supports) <br>- possibly migrate data from old partition to LVM volumes.                                                   | Shows flexibility: ease of resizing, rollback, manage space more dynamically. Very useful in production.                                                                            |
| **Backup & recovery scenario**                   | Simulate a failure: e.g. root partition full, or `/var` partition corrupt. Practice recovering (e.g. booting rescue mode, using `fsck`, mounting partitions manually, restoring from backups).                                                                                                                                                                                   | Deepens understanding of partitioning consequences; gives confidence you can recover when things go wrong.                                                                          |

---

# 📆 Sample Week Plan

If you do this in one week, here’s a schedule:

* **Day 1:** Setup VMs, plan partition layouts, install OS manually with custom layout.
* **Day 2:** Create and test separate partitions like `/home`, `/var`, filesystem types.
* **Day 3:** Work on swap: experiment size, swapfile vs partition.
* **Day 4:** Install dual-firmware (UEFI + BIOS) VM or test; ensure `/boot` placement correctly.
* **Day 5:** Set up LVM, practice resizing, add new disk.
* **Day 6:** Simulate failures / backup and recovery.
* **Day 7:** Review: write up your design choices and trade-offs + compare with sample layouts & best practices.

---

# 🧪 Deliverables / What To Produce

* A document (`README` or lab write-up) describing several disk layout designs (at least 3) for different situations (e.g. desktop, database server, web server).
* Screenshots or commands showing partitions, filesystems, mount points.
* A VM image or at least configuration scripts/`parted`/`fdisk` commands used.
* A working LVM layout example, with resizing or addition of a PV.
* Swap usage experiments and observations.
* Recovery notes (what went wrong, how you fixed).

---

# 🤔 Common Pitfalls & Best Practices

| Pitfall / Mistake                                                                                                             | Solution / Avoidance                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Putting everything into `/` and no separate partitions — leads to messy backups, harder recovery.                             | Always consider which directories are likely to grow (logs, user data) and separate them. |
| Ignoring firmware / boot requirements — e.g., installing in UEFI without proper ESP, or BIOS without compatible partitioning. | Know whether your system is booted via BIOS or UEFI and design accordingly.               |
| Over- or under-allocating swap (or using swap incorrectly).                                                                   | Use RAM size, workload type, and swap recommendation as guides; test under load.          |
| Not planning for growth — designing tight partitions that fill up.                                                            | Leave free space, use LVM if possible, plan for expansion.                                |

---

If you want, I can turn this into a **full lab guide** (with step-by-step commands, scripts, Vagrantfile or VM templates) for Topic 102.1 that you can just run through.

[1]: https://www.lpi.org/our-certifications/exam-101-102-objectives/?utm_source=chatgpt.com "LPIC-1 Exam 101 and 102 Objectives"
[2]: https://en.wikibooks.org/wiki/LPI_Linux_Certification/LPIC1_Exam_101/Detailed_Objectives?utm_source=chatgpt.com "LPI Linux Certification/LPIC1 Exam 101/Detailed Objectives"
[3]: https://certblaster.com/exam-objectives-for-lpic-1-exam-101/?utm_source=chatgpt.com "Exam Objectives for LPIC-1 Exam 101"
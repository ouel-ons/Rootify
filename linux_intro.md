# Chapter 01 — Introduction to Linux

> Part I — Understanding Linux | Beginner → Intermediate

Before learning Linux commands, understand what Linux is, why it exists and how it powers modern computing.

## Table of contents

1. [Operating systems](#01--what-is-an-operating-system)
2. [OS responsibilities](#02--why-do-computers-need-operating-systems)
3. [History](#03--history-of-linux)
4. [Unix philosophy](#04--unix-and-its-philosophy)
5. [GNU](#05--the-gnu-project-and-free-software)
6. [Kernel](#06--linus-torvalds-and-the-linux-kernel)
7. [Open source](#07--open-source-versus-proprietary-software)
8. [OS comparison](#08--linux-versus-windows-versus-macos)
9. [Distributions](#09--linux-distributions)
10. [Desktop environments](#10--desktop-environments)
11. [Real-world uses](#11--where-linux-is-used)
12. [Running Linux](#12--how-to-run-linux)
13. [Practical lab](#13--practical-lab-system-detective)
14. [Misconceptions](#14--common-misconceptions)
15. [Quiz](#15--knowledge-assessment)
16. [Resources](#16--learning-resources)

## 01 — What is an operating system?

An operating system (OS) is system software that manages hardware resources and provides services and an execution environment for applications. A computer contains a CPU, RAM, storage, network interfaces and other devices. The OS abstracts these resources so applications do not need to implement hardware management themselves.

```mermaid
graph TD
 U[User] <--> A[Applications: Browser, Editor, Terminal]
 A <--> O[Operating system]
 O <--> H[Hardware: CPU, RAM, Storage, Network]
```

Examples include Windows, macOS, GNU/Linux, Android, iOS and FreeBSD.

**Linux is technically a kernel**, not an entire operating system. A distribution combines it with libraries, utilities, services and applications.

## 02 — Why do computers need operating systems?

Without an OS, applications may need to manage hardware directly. An OS provides common abstractions and coordinates competing applications.

| Responsibility | Description | Example |
|---|---|---|
| Process management | Schedules running programs and allocates CPU time | Listening to music while coding |
| Memory management | Allocates memory, manages virtual memory and isolates processes | A browser cannot normally read another process's private memory |
| File systems | Organizes, stores and protects data | Opening a document |
| Device management | Communicates with devices through drivers | Using a keyboard or printer |
| Security | Enforces permissions and isolation | Protecting system files |
| Networking | Provides communication mechanisms | Connecting to a website |

### Example: opening a text file

```mermaid
graph TD
 A[User opens a file] --> B[Desktop launches editor if needed]
 B --> C[OS creates process and allocates memory if needed]
 C --> D[Kernel checks file access permissions]
 D --> E[Read data from storage or cache]
 E --> F[Editor displays document]
```

> Fun fact: microcontrollers can run software without a traditional OS. This is called bare-metal programming.

## 03 — History of Linux

| Year | Event |
|---|---|
| 1969 | Unix originates at Bell Labs, with Ken Thompson and Dennis Ritchie among its developers. |
| 1973 | Unix is rewritten largely in C, improving portability. |
| 1983 | Richard Stallman announces the GNU Project. |
| 1985 | Free Software Foundation is established. |
| 1991 | Linus Torvalds announces his kernel project. |
| 1992 | Linux adopts the GNU GPL. |
| 1993 | Debian and Slackware emerge. |
| 1994 | Linux 1.0 is released. |
| 2004 | Ubuntu launches. |
| 2008 | Android reaches the smartphone market. |
| Today | Linux supports cloud computing, servers, embedded devices and supercomputers. |

## 04 — Unix and its philosophy

Unix originated at Bell Labs. Linux is Unix-like: it follows many Unix interfaces and conventions but was independently developed.

| Principle | Meaning |
|---|---|
| Do one thing well | Small tools with focused responsibilities |
| Composability | Combine tools to solve larger problems |
| Simplicity | Avoid unnecessary complexity |
| Text streams | Use text as a common interface |
| Everything is a file | Many resources expose file-like interfaces |
| Automation | Script repetitive tasks |

### Small tools

`ls` lists files; `cat` reads and concatenates files; `grep` searches text; `sort` sorts lines; `wc` counts lines, words or bytes; `head` and `tail` display the beginning and end of input.

### Composability in practice

Create a sample file:

```bash
printf 'Ahmed\nSara\nAhmed\nYoussef\nSara\n' > students.txt
cat students.txt | sort | uniq -c
```

```text
2 Ahmed
2 Sara
1 Youssef
```

```mermaid
graph LR
 A[students.txt] --> B[cat: read] --> C[sort: group] --> D[uniq -c: count]
```

The pipe `|` connects one program's standard output to another's standard input.

### Everything is a file

| Resource | Example |
|---|---|
| Document | `/home/user/document.txt` |
| Storage device | `/dev/sda` |
| Random data | `/dev/urandom` |
| CPU information | `/proc/cpuinfo` |
| Memory information | `/proc/meminfo` |
| Process information | `/proc/PID/` |
| Terminal device | `/dev/pts/0` |

```bash
cat /proc/cpuinfo
```

Many resources have file-like interfaces, although not everything is literally a regular file.

## 05 — The GNU Project and free software

GNU stands for **GNU's Not Unix**, a recursive acronym. Richard Stallman announced GNU in 1983 to build a free Unix-like operating system.

| Component | Purpose |
|---|---|
| GCC | Compiler collection |
| Bash | Shell |
| GNU Coreutils | Basic utilities |
| GDB | Debugger |
| GNU Make | Build automation |
| glibc | C library |
| GNU Binutils | Binary tools |
| Emacs | Text editor |

By the early 1990s, GNU had developed many essential components, but its kernel was not ready for widespread practical use. Linux helped fill that gap.

```mermaid
graph TD
 G[GNU tools and libraries] --> O[GNU/Linux system]
 L[Linux kernel] --> O
 S[Other software and services] --> O
```

### Four freedoms

| Freedom | Meaning |
|---|---|
| 0 | Run the program for any purpose |
| 1 | Study and modify the program |
| 2 | Redistribute copies |
| 3 | Distribute modified versions |

Source access is necessary for freedoms 1 and 3. Free software refers to freedom, not necessarily price. It can legally be sold.

## 06 — Linus Torvalds and the Linux kernel

Linus Torvalds began Linux in 1991 while studying at the University of Helsinki. He also created Git in 2005 to support kernel development.

The kernel is the privileged core of an OS. It manages CPU scheduling, memory, devices, file systems, networking and security mechanisms.

```mermaid
graph TD
 subgraph U[User space]
 A[Applications: Bash, Python, Browser]
 B[System libraries and services]
 A <--> B
 end
 B <--> C[System call interface]
 subgraph K[Kernel space]
 D[Linux kernel: Scheduler, Memory, Drivers, Networking, File systems]
 end
 C <--> D
 D <--> H[Physical hardware]
```

| User space | Kernel space |
|---|---|
| Restricted privileges | Elevated privileges |
| Ordinary applications | Kernel components |
| Isolated process memory | Manages system resources |
| Application crashes usually isolated | Kernel failures may crash system |
| Requests services | Implements system calls |

### System calls

A system call is a controlled request for a kernel service.

| Call | Purpose |
|---|---|
| `read()` | Read data |
| `write()` | Write data |
| `openat()` | Open a file |
| `close()` | Close a descriptor |
| `fork()` | Create a process |
| `execve()` | Replace a process's program |
| `mmap()` | Map memory |
| `socket()` | Create a communication endpoint |

```c
#include <unistd.h>

int main(void)
{
    write(1, "Hello Linux\n", 12);
    return 0;
}
```

The C library invokes the kernel's write system call. Descriptor 1 is normally standard output.

```mermaid
graph LR
 A[C application] --> B[C library] --> C[Kernel system call] --> D[Standard output]
```

Try `uname -s` for the kernel name, `uname -r` for the kernel release and `uname -a` for additional system information. Example kernel release: `6.8.0-45-generic` (your result will differ).

## 07 — Open source versus proprietary software

Open-source software provides source code under a license permitting use, modification and redistribution. Proprietary software restricts these rights.

| Feature | Open source | Proprietary |
|---|---|---|
| Source code | Available | Usually restricted |
| Modification | Permitted by license | Usually restricted |
| Redistribution | Subject to license | Usually restricted |
| Development | Community or company | Usually owner-controlled |
| Price | Free or paid | Free or paid |
| Security | Depends on maintenance | Depends on maintenance |
| Customization | Often extensive | Vendor-dependent |
| Examples | Linux, Python, Git, Firefox, VLC | Windows, Photoshop, Microsoft Office |

### Licenses

| License | Characteristic |
|---|---|
| GPL | Copyleft obligations when distributing covered derivatives |
| MIT | Permissive with minimal conditions |
| Apache 2.0 | Permissive with explicit patent grant |
| BSD | Permissive with limited conditions |
| Proprietary | Rights determined by owner |

The Linux kernel is primarily GPL-2.0-only. Free software emphasizes user freedoms; open source often emphasizes collaborative development and practical benefits. Neither guarantees security: auditing, testing and updates remain essential.

## 08 — Linux versus Windows versus macOS

| Feature | GNU/Linux | Windows | macOS |
|---|---|---|---|
| Kernel | Linux | NT | XNU |
| Architecture | Modular monolithic | Hybrid | Hybrid |
| Source model | Mostly open | Mostly proprietary | Mixed |
| Unix-like | Yes | Not natively | Yes |
| Common shell | Bash | PowerShell | Zsh |
| File systems | ext4, XFS, Btrfs | NTFS | APFS |
| Customization | Extensive | Moderate | More controlled |
| Installation | Package managers | Installers, Store, winget | App Store, installers, Homebrew |
| Server ecosystem | Extensive | Extensive | Limited |
| Gaming | Broad but compatibility varies | Extensive | More limited |

### File hierarchy

```text
Linux                  Windows
/                      C:\\
├── home               ├── Users
├── etc                ├── Windows
├── usr                ├── Program Files
├── var                └── ProgramData
├── dev                D:\\
└── tmp
```

Linux uses a unified directory tree. Windows commonly uses drive letters.

| Operation | Linux/macOS | PowerShell |
|---|---|---|
| List files | `ls` | `Get-ChildItem` |
| Current directory | `pwd` | `Get-Location` |
| Copy | `cp` | `Copy-Item` |
| Read file | `cat` | `Get-Content` |
| Processes | `ps` | `Get-Process` |
| Clear screen | `clear` | `Clear-Host` |

PowerShell also provides aliases for several Unix-style commands. No OS is universally best; Linux is especially useful for development, administration, cloud computing and networking.

## 09 — Linux distributions

A distribution (distro) packages Linux with libraries, utilities, services, package management and optional graphical software.

```mermaid
graph TD
 A[Applications] --> B[Optional desktop environment]
 B --> C[Package management and system utilities]
 C --> D[System libraries]
 D --> E[Linux kernel]
```

This is a conceptual component diagram, not a strict execution hierarchy.

| Distribution | Strength | Package manager | Level |
|---|---|---|---|
| [Ubuntu](https://ubuntu.com/) | Accessible desktop and cloud | APT | Beginner |
| [Debian](https://www.debian.org/) | Stable releases and servers | APT | Beginner–Intermediate |
| [Arch](https://archlinux.org/) | Rolling releases and customization | Pacman | Advanced |
| [Fedora](https://fedoraproject.org/) | Modern open-source technologies | DNF | Beginner–Intermediate |
| [Kali](https://www.kali.org/) | Authorized security education and forensics | APT | Intermediate–Advanced |
| [Mint](https://linuxmint.com/) | Desktop usability | APT | Beginner |

```mermaid
graph TD
 L[Linux ecosystem] --> D[Debian]
 L --> F[Fedora / RHEL ecosystem]
 L --> A[Arch]
 D --> U[Ubuntu]
 D --> K[Kali]
 U --> M[Linux Mint: main edition]
 F --> C[CentOS Stream]
 C --> R[RHEL]
 A --> J[Manjaro]
 A --> E[EndeavourOS]
```

### Choosing a distro

Ubuntu or Mint for beginners; Debian or Ubuntu Server for administration; Fedora or Ubuntu for development; Arch for deep configuration; RHEL or Rocky Linux for enterprise environments; Alpine for lightweight containers; Kali for authorized security labs. Ubuntu LTS is a practical workshop default.

```bash
cat /etc/os-release
uname -s
```

Example distribution information:

```ini
NAME="Ubuntu"
VERSION="24.04 LTS (Noble Numbat)"
ID=ubuntu
ID_LIKE=debian
```

The first command identifies the distribution; the second identifies the kernel name.

## 10 — Desktop environments

A desktop environment provides windows, menus, panels, settings, launchers and file managers. It is distinct from the distribution.

| Environment | Characteristic |
|---|---|
| [GNOME](https://www.gnome.org/) | Streamlined modern interface |
| [KDE Plasma](https://kde.org/plasma-desktop/) | Highly customizable |
| [XFCE](https://www.xfce.org/) | Lightweight and traditional |
| Cinnamon | Familiar desktop experience |

A distribution can support multiple desktop environments. Servers frequently run without a graphical desktop.

## 11 — Where Linux is used

| Area | Examples |
|---|---|
| Servers and cloud | Nginx, Apache, AWS, Azure, Google Cloud |
| Supercomputing | Scientific simulations, weather prediction |
| Smartphones | Android uses Linux with a different user space |
| Embedded systems | Routers, TVs, Raspberry Pi, industrial equipment |
| DevOps | Docker, Kubernetes, CI/CD; namespaces and cgroups |
| AI | PyTorch, CUDA, inference and training infrastructure |
| Cybersecurity | Monitoring, forensics and authorized assessments |
| Aerospace and research | Scientific instruments and research infrastructure |

### Example web architecture

```mermaid
graph TD
 A[Your computer] <--> I[Internet]
 I <--> W[Linux web server: Nginx or Apache]
 W <--> B[Backend: Python, Java, Go or Node.js]
 B <--> D[Database: PostgreSQL or MySQL]
```

Even Windows and macOS users may interact with Linux servers every day.

## 12 — How to run Linux

| Method | Description |
|---|---|
| Native installation | Runs directly on physical hardware |
| Virtual machine | Runs as a guest OS inside a host |
| WSL 2 | Linux kernel in a managed lightweight VM on Windows |
| Dual boot | Choose an installed OS at startup |
| Live USB | Run Linux from removable storage without necessarily installing |
| Remote server | Access a Linux machine over a network, typically through SSH |

For a workshop, a preconfigured Ubuntu VM or WSL 2 avoids replacing students' existing systems.

## 13 — Practical lab: System Detective

**Mission:** Discover the identity and resources of your Linux environment. These informational commands do not require administrator privileges.

| Command | Purpose |
|---|---|
| `whoami` | Username |
| `hostname` | Hostname |
| `uname -s` | Kernel name |
| `uname -r` | Kernel release |
| `uname -m` | Machine architecture |
| `cat /etc/os-release` | Distribution |
| `lscpu` | CPU information |
| `free -h` | Memory usage |
| `df -h` | File system usage |
| `uptime` | Uptime and load |
| `echo "$SHELL"` | Configured login shell |

Example session (illustrative output):

```console
student@linux-workshop:~$ whoami
student
student@linux-workshop:~$ uname -s
Linux
student@linux-workshop:~$ uname -m
x86_64
student@linux-workshop:~$ echo "$SHELL"
/bin/bash
```

### Student checklist

- [ ] Find your username and hostname.
- [ ] Identify your distribution and version.
- [ ] Find your kernel release and CPU architecture.
- [ ] Determine available RAM and storage.
- [ ] Identify your configured login shell.
- [ ] Explain the difference between kernel and distribution.

## 14 — Common misconceptions

| Myth | Reality |
|---|---|
| Linux is technically a complete OS | Linux is the kernel; distributions provide complete systems |
| Linux has no GUI | Many graphical desktops exist |
| Linux is only for hackers | It is used across modern computing |
| Linux requires programming | Many distros are accessible to ordinary users |
| All distros are identical | Software, configuration and management differ |
| Open source means zero cost | Open-source software can be sold |
| Linux cannot get malware | Linux can be compromised |
| Kali is best for beginners | General-purpose distros are usually better for fundamentals |
| Unix and Linux are identical | Linux is independently developed and Unix-like |
| Android is Ubuntu | They use Linux kernels but different user spaces |

## 15 — Knowledge assessment

### 1. What is Linux technically?

<details>
<summary>Show answer</summary>

A kernel.

</details>

### 2. Who created Linux?

<details>
<summary>Show answer</summary>

Linus Torvalds, in 1991.

</details>

### 3. What was GNU’s goal?

<details>
<summary>Show answer</summary>

To create a free Unix-like operating system.

</details>

### 4. What manages CPU scheduling and memory?

<details>
<summary>Show answer</summary>

The kernel.

</details>

### 5. Which command displays the kernel release?

<details>
<summary>Show answer</summary>

`uname -r`.

</details>

### 6. What is a distribution?

<details>
<summary>Show answer</summary>

A packaged OS built around Linux with libraries, utilities and other software.

</details>

### 7. What does free software mean?

<details>
<summary>Show answer</summary>

User freedom, not necessarily zero price.

</details>

### 8. Which mobile OS uses Linux?

<details>
<summary>Show answer</summary>

Android.

</details>

### 9. What is the Unix philosophy?

<details>
<summary>Show answer</summary>

Build focused tools and combine them to solve problems.

</details>

### 10. Which distro is suitable for beginners?

<details>
<summary>Show answer</summary>

Ubuntu or Linux Mint.

</details>

## 16 — Learning resources

| Resource | Purpose |
|---|---|
| [Linux Journey](https://linuxjourney.com/) | Interactive fundamentals |
| [Linux Foundation](https://www.linuxfoundation.org/) | Linux ecosystem and education |
| [GNU Project](https://www.gnu.org/) | History and philosophy |
| [Kernel documentation](https://docs.kernel.org/) | Technical kernel reference |
| [Ubuntu documentation](https://documentation.ubuntu.com/) | Ubuntu guides |
| [ArchWiki](https://wiki.archlinux.org/) | Extensive Linux reference |
| [Linux From Scratch](https://www.linuxfromscratch.org/) | How systems are assembled |
| [The Linux Command Line](https://linuxcommand.org/tlcl.php) | William Shotts' book |

## Chapter summary

```mermaid
mindmap
 root((Linux ecosystem))
  Unix
   Philosophy
   Composability
  GNU
   Tools and libraries
   Software freedom
  Kernel
   Hardware management
   System calls
  Distributions
   Package managers
   Desktop environments
  Applications
   User space
  Real world
   Cloud
   Android
   Embedded systems
```

By the end of this chapter, students should be able to explain the purpose of an OS, distinguish Linux from a distribution, describe Unix and GNU history, explain user and kernel space, compare software licenses and operating systems, identify desktop environments and discover system information through the terminal.

**Suggested teaching duration:** 20–25 minutes for an overview; 60–90 minutes for the full chapter with demonstrations and exercises.

---

**Next chapter:** Linux System Architecture — hardware, kernel, system calls, libraries, shell, terminal, services and boot process.

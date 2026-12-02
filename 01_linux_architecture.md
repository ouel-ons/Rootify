# Chapter 02 — Linux System Architecture

> From pressing the power button to executing your first command: understand what happens inside a Linux system.

**Part I — Understanding Linux** · **Level:** Beginner → Intermediate

**Prerequisites:** Chapter 01 — Introduction to Linux.

## Learning objectives

- Understand how hardware, the kernel and user-space software cooperate.
- Distinguish a shell, a terminal, a library and a system call.
- Explain how commands become running processes.
- Understand the boot sequence, services and virtual file systems.
- Explore a running Linux system using read-only commands.

---

## 01 — Linux system architecture

A Linux system is a collection of cooperating components, not a single program. Applications perform useful work; libraries provide reusable interfaces; the kernel manages protected resources; hardware executes instructions and stores data.

```mermaid
flowchart TD
    U[User] --> A[Applications and shell]
    A --> L[System libraries]
    A --> S[System call interface]
    L --> S
    S --> K[Linux kernel]
    K --> P[CPU and memory]
    K --> D[Storage and devices]
    K --> N[Network hardware]
```

| Component | Responsibility | Example |
|---|---|---|
| Hardware | Physical computation and storage | CPU, RAM, SSD |
| Kernel | Protected resource management | Linux |
| Libraries | Reusable programming interfaces | glibc |
| System services | Background functionality | NetworkManager |
| Shell | Command interpretation | Bash, Zsh |
| Terminal | Text input and output interface | GNOME Terminal |
| Applications | User tasks | Firefox, Python, editors |

This is a conceptual diagram, not a mandatory path for every operation. Applications can invoke system calls directly, and many library functions need no kernel interaction.

**Example:** A text editor requests file contents through an OS interface. The kernel checks access rights and retrieves the data from cache or storage. The editor then renders the text.

---

## 02 — Hardware and CPU privilege levels

The CPU executes machine instructions. RAM stores active code and data. Storage preserves data across shutdowns. Devices communicate with the CPU through hardware interfaces, interrupts and drivers.

```mermaid
flowchart LR
    CPU[CPU] <--> RAM[RAM]
    CPU <--> IO[Device controllers]
    IO <--> SSD[SSD]
    IO <--> NIC[Network interface]
    IO <--> USB[USB devices]
```

Modern CPUs support different execution privilege levels. On x86-64, Linux normally runs the kernel in ring 0 and ordinary applications in ring 3. Other architectures use different terminology, such as exception levels on ARM.

| User mode | Kernel mode |
|---|---|
| Restricted instructions | Privileged instructions |
| Process-specific virtual address space | Access to protected kernel resources |
| Ordinary application code | Kernel code |
| Requests protected services | Implements protected services |

The memory management unit (MMU) helps translate virtual addresses and enforce memory permissions. Interrupts notify the CPU about events; exceptions report conditions arising during instruction execution.

```bash
uname -m
lscpu
```

`x86_64` and `aarch64` are common architecture names. CPU privilege is not the same as Linux user identity: even a root-owned application normally executes in user mode.

**Fun fact:** A single CPU core can switch between processes rapidly enough to create the appearance of simultaneous execution.

---

## 03 — The Linux kernel

The kernel is the privileged core of the operating system. Linux uses a monolithic, modular kernel architecture: major subsystems operate in kernel space, and many components can be built as loadable modules.

```mermaid
flowchart TD
    K[Linux kernel] --> S[Scheduler]
    K --> M[Memory manager]
    K --> V[Virtual file system]
    K --> N[Networking stack]
    K --> D[Device drivers]
    K --> A[Access control]
```

| Subsystem | Role |
|---|---|
| Scheduler | Selects runnable tasks for CPU execution |
| Memory manager | Manages virtual memory, mappings and physical pages |
| VFS | Provides a common interface to different file systems |
| Networking | Implements protocols and socket operations |
| Drivers | Communicate with devices |
| Security | Enforces permissions and other security policies |

```bash
uname -s
uname -r
cat /proc/version
```

Example: `6.8.0-45-generic` is a kernel release identifier, not an Ubuntu version number. Actual output depends on the running system.

---

## 04 — User space versus kernel space

User space contains ordinary programs and their private virtual memory mappings. Kernel space contains privileged kernel code and data. The distinction provides isolation and controlled access to resources.

```mermaid
flowchart TD
    subgraph US[User space]
        A[Python process]
        B[Browser process]
        C[Shell process]
    end
    A --> I[System call interface]
    B --> I
    C --> I
    subgraph KS[Kernel space]
        I --> K[Kernel subsystems]
    end
    K --> H[Hardware]
```

A segmentation fault can occur when a program accesses memory in a way that violates its mappings or permissions. The kernel can deliver a signal to the offending process without normally crashing the whole machine.

A mode switch is a change in CPU privilege level. A context switch changes the executing task. A system call can involve a mode switch without requiring a context switch.

**Key idea:** Running as root does not mean running in kernel mode.

---

## 05 — System calls

A system call is a controlled entry point through which a user-space program requests a kernel service. The exact calling convention depends on the CPU architecture and operating system ABI.

| Interface | Purpose |
|---|---|
| `read` | Read bytes from a file descriptor |
| `write` | Write bytes to a file descriptor |
| `openat` | Open a file relative to a directory descriptor |
| `close` | Release a file descriptor |
| `execve` | Replace a process image |
| `mmap` | Establish a memory mapping |
| `socket` | Create a communication endpoint |
| `getpid` | Obtain the process ID |

### C demonstration

Save as `hello.c`:

```c
#include <unistd.h>

int main(void)
{
    const char msg[] = "Hello Linux!\n";
    return write(STDOUT_FILENO, msg, sizeof(msg) - 1) < 0;
}
```

```bash
cc hello.c -o hello
./hello
```

The C library's `write()` wrapper requests the kernel's write service. File descriptor 1 conventionally represents standard output. This short teaching example does not handle partial writes.

### Python demonstration

```python
import os

os.write(1, b"Hello Linux!\n")
```

Python provides a high-level interface to the same kind of operating-system operation.

### Observe system calls

If `strace` is already installed, trace your own example program:

```bash
strace -e trace=write ./hello
```

Illustrative output:

```text
write(1, "Hello Linux!\n", 13) = 13
+++ exited with 0 +++
```

The program's actual output may appear interleaved with the trace. The return value is the number of bytes written. A failed call generally produces an error indication; libc commonly exposes the error through `errno`.

---

## 06 — System libraries and glibc

A library contains reusable code. The GNU C Library (glibc) provides standard C functions, POSIX interfaces and Linux-specific wrappers on many distributions. Some distributions, such as Alpine, use musl instead.

| Function | Typical behavior |
|---|---|
| `strlen()` | Counts characters entirely in user space |
| `printf()` | Formats and buffers output; may eventually write to the kernel |
| `malloc()` | Allocates memory using an allocator; may request additional mappings |
| `write()` | Wraps a kernel service |

```mermaid
flowchart LR
    A[C application] --> B[libc]
    B --> C[User-space computation]
    B --> D[System call interface]
    D --> E[Kernel]
```

Not every function is a system call. For example, `malloc()` can reuse previously allocated memory without entering the kernel.

### Static versus dynamic linking

Static linking incorporates selected library code into an executable. Dynamic linking loads shared libraries at program startup or during execution.

```bash
file ./hello
readelf -d ./hello
```

Look for `NEEDED` entries in the dynamic section. These tools may need to be installed. Use your own compiled executable for this demonstration.

**Fun fact:** Multiple processes can share physical pages containing read-only library code while maintaining separate virtual address spaces.

---

## 07 — Shell versus terminal

A terminal provides a text-based input/output interface. A terminal emulator is an application that implements that interface, usually in a graphical window. A shell is a program that interprets commands.

```mermaid
flowchart LR
    U[User] --> T[Terminal emulator]
    T <--> P[Pseudoterminal]
    P <--> S[Shell]
    S --> A[Programs]
```

| Term | Meaning | Examples |
|---|---|---|
| Terminal emulator | Text interface application | GNOME Terminal, Konsole |
| Shell | Command interpreter | Bash, Zsh, Fish |
| Console | System console interface | Linux virtual console |
| CLI | Text-command interaction style | Shell commands |
| GUI | Graphical interaction style | Desktop environment |

```bash
echo "$SHELL"
ps -p $$ -o comm=
tty
```

`$SHELL` usually identifies the configured login shell, not necessarily the shell currently executing. The `ps` example is intended for Bash or Zsh. `tty` reports the terminal associated with standard input, if one exists.

**Analogy:** The terminal is the communication channel; the shell is the interpreter receiving the instructions.

---

## 08 — How Linux executes commands

Consider this command in Bash:

```bash
ls -l /tmp
```

The shell parses the command, performs applicable expansions, determines how to resolve the command, prepares arguments and redirections, and runs it. For an external foreground command, a typical shell creates a child process, executes the program and waits for completion.

```mermaid
flowchart TD
    A[Enter command] --> B[Shell parses and expands]
    B --> C{Command type}
    C -->|Builtin| D[Shell executes builtin]
    C -->|External| E[Resolve executable using PATH]
    E --> F[Create child process]
    F --> G[execve loads program]
    G --> H[Program requests kernel services]
    H --> I[Exit status returned]
    D --> I
    I --> J[Shell continues]
```

This is a typical flow; shells may optimize process creation, and functions, aliases, pipelines and background jobs introduce variations.

```bash
type cd
type ls
command -v ls
printf '%s\n' "$PATH"
```

`cd` is normally a shell builtin because changing a child process's working directory would not change the parent shell's directory. `PATH` is a colon-separated search list for executable commands.

### Exit status

```bash
true
echo $?
false
echo $?
```

Expected output: `0`, then `1`. Zero conventionally means success; nonzero values indicate failure or another program-defined condition. `$?` is the status of the most recent pipeline in Bash.

---

## 09 — Processes and system services

A program is stored code; a process is a running instance of a program. Processes have identifiers, memory mappings, open descriptors and execution state.

| Term | Meaning |
|---|---|
| PID | Process identifier |
| PPID | Parent process identifier |
| Thread | Execution unit within a process |
| Scheduler | Chooses runnable tasks |
| Daemon | Background service process |
| Service | Managed functionality, often backed by processes |

```bash
ps -ef
ps -p $$ -o pid,ppid,comm
pstree -p
```

`pstree` is optional and may not be installed.

### Observe a short-lived process

```bash
sleep 5 &
child=$!
ps -p "$child" -o pid,ppid,stat,comm
wait "$child"
```

The shell starts `sleep` in the background, stores its PID and waits for it to finish naturally.

```mermaid
flowchart TD
    I[PID 1 / init] --> S[System services]
    I --> L[Login session]
    L --> B[Shell]
    B --> P[Child process]
```

This is an illustrative process tree, not a guarantee of the exact parent relationships on every machine.

---

## 10 — The Linux boot process

Booting is the process of initializing the machine and starting the operating environment.

```mermaid
flowchart TD
    A[Power on] --> B[Firmware: BIOS or UEFI]
    B --> C[Bootloader or EFI kernel loader]
    C --> D[Linux kernel]
    D --> E[Early userspace / initramfs if used]
    E --> F[Real root file system]
    F --> G[Init process: PID 1]
    G --> H[System services]
    H --> I[Login or desktop]
```

| Stage | Responsibility |
|---|---|
| Firmware | Initializes hardware and selects boot target |
| Bootloader | Loads kernel and optionally an initramfs |
| Kernel | Initializes memory, scheduler and drivers |
| Initramfs | Optional temporary root environment to locate and mount the real root |
| Init | Starts and supervises system functionality |
| Login | Provides access to the operating environment |

GRUB is a common bootloader, but not the only one. Some systems boot a kernel directly through UEFI. WSL and containers do not follow the full physical-machine boot sequence inside their environments.

```bash
cat /proc/cmdline
uptime
ps -p 1 -o pid,comm,args
```

On a systemd-based machine, `systemd-analyze` can report boot timing. Do not change boot configuration during this introductory lab.

---

## 11 — Init systems and systemd

An init system is responsible for bringing user space into operation. On many Linux distributions, systemd runs as PID 1 and manages units and dependencies. Other systems use OpenRC, runit or other init implementations.

| Unit type | Purpose |
|---|---|
| `.service` | Managed service |
| `.socket` | Socket-based activation |
| `.timer` | Scheduled activation |
| `.mount` | Mount point |
| `.target` | Groups units and synchronization points |

Read-only exploration on a systemd machine:

```bash
systemctl list-units --type=service --no-pager
systemctl --failed --no-pager
systemctl get-default
systemctl status --no-pager
```

The system journal stores logs from services and other sources:

```bash
journalctl -b -n 20 --no-pager
```

Access to some logs depends on permissions. These commands may not work in containers or WSL environments without systemd. Do not start, stop or disable services during this lab.

---

## 12 — Kernel modules and device drivers

A driver enables the operating system to communicate with a device or device class. A kernel module is a component that can be loaded into the running kernel when supported. Not all modules are drivers, and not all drivers are modules: some are built into the kernel.

```mermaid
flowchart LR
    A[Application] --> K[Kernel subsystem]
    K --> D[Device driver]
    D <--> H[Hardware]
```

```bash
lsmod
ls /sys/class
lspci
lsusb
```

`lsmod` lists loaded modules; `lspci` and `lsusb` enumerate relevant buses when the tools and hardware interfaces are available. Virtual environments may expose limited hardware information.

**Fun fact:** Linux supports an enormous range of hardware because drivers are maintained across the kernel ecosystem. Loading or unloading kernel modules is an administrative operation and is outside this introductory lab.

---

## 13 — Virtual file systems: /proc, /sys and /dev

Linux exposes many system resources through file-like interfaces. These paths are not all ordinary files stored on disk.

| Path | Purpose | Example |
|---|---|---|
| `/proc` | Process and kernel information | `/proc/cpuinfo` |
| `/sys` | Kernel objects, devices and attributes | `/sys/class/net` |
| `/dev` | Device nodes and special interfaces | `/dev/null` |

```bash
head -n 10 /proc/cpuinfo
head -n 5 /proc/meminfo
cat /proc/self/status | head -n 10
ls /sys/class/net
ls -l /dev/null /dev/zero
```

`/proc/self` refers to the process accessing it. `/dev/null` discards written data and returns end-of-file when read. `/dev/zero` supplies zero bytes when read; use bounded reads if experimenting with it.

```bash
printf 'discard this\n' > /dev/null
head -c 8 /dev/zero | od -An -tx1
```

Expected second output: eight `00` bytes. These examples illustrate the file-like interface without accessing physical disks or modifying system configuration.

---

## 14 — Practical lab: Linux System Explorer

**Mission:** Build a report describing your own Linux environment. Use an Ubuntu VM, WSL or another Linux environment. No administrator privileges are required for the core exercises.

| Task | Suggested command |
|---|---|
| Identify the distribution | `cat /etc/os-release` |
| Identify the kernel | `uname -r` |
| Identify CPU architecture | `uname -m` |
| Identify login shell | `echo "$SHELL"` |
| Identify current shell | `ps -p $$ -o comm=` |
| Identify PID 1 | `ps -p 1 -o comm=` |
| Find an executable | `command -v ls` |
| Examine memory | `free -h` |
| Examine network interface names | `ls /sys/class/net` |
| Examine process information | `head /proc/self/status` |

### Final mini-project: System information script

Save as `system-info.sh`:

```bash
#!/usr/bin/env bash

printf '=== Linux System Report ===\n'
printf 'User: %s\n' "$(whoami)"
printf 'Kernel: %s\n' "$(uname -r)"
printf 'Architecture: %s\n' "$(uname -m)"
printf 'Init: %s\n' "$(ps -p 1 -o comm=)"
printf '\n--- Distribution ---\n'
cat /etc/os-release
printf '\n--- Memory ---\n'
free -h
printf '\n--- Uptime ---\n'
uptime
```

Run it with Bash:

```bash
bash system-info.sh
```

Optional extension: add a storage summary using `df -h` and save the report with `bash system-info.sh > system-report.txt`. Review the report before sharing it publicly because system information can contain identifying details.

### Completion checklist

- [ ] I can distinguish the kernel from the distribution.
- [ ] I can identify my CPU architecture and running kernel.
- [ ] I can distinguish the terminal from the shell.
- [ ] I can explain a system call using `write()`.
- [ ] I can identify PID 1 and describe the boot sequence.
- [ ] I can explain the purpose of `/proc`, `/sys` and `/dev`.
- [ ] I generated my system report.

---

## 15 — Knowledge assessment

<details>
<summary>1. What is the difference between user space and kernel space?</summary>

User space runs ordinary applications with restricted privileges; kernel space runs privileged OS code.
</details>

<details>
<summary>2. Does root execute ordinary programs in kernel mode?</summary>

No. Root is a user identity; ordinary root-owned applications still execute in user mode.
</details>

<details>
<summary>3. Is every C library function a system call?</summary>

No. strlen is a user-space computation, while write normally wraps a kernel service.
</details>

<details>
<summary>4. What is the difference between a terminal and a shell?</summary>

The terminal provides the text interface; the shell interprets commands.
</details>

<details>
<summary>5. Why is cd normally a shell builtin?</summary>

It must change the working directory of the shell itself, not a separate child process.
</details>

<details>
<summary>6. What does execve do?</summary>

It replaces the current process image with a new program. It does not itself create a new process.
</details>

<details>
<summary>7. What is PID 1?</summary>

The initial user-space process in a PID namespace, commonly an init or service manager on a full Linux system.
</details>

<details>
<summary>8. What is an initramfs?</summary>

An optional early user-space environment that helps initialize the system and locate the real root file system.
</details>

<details>
<summary>9. Are all device drivers loadable modules?</summary>

No. Drivers may be built into the kernel or implemented as modules; some device support also involves user-space software.
</details>

<details>
<summary>10. What is /proc?</summary>

A virtual file system exposing process and kernel information.
</details>

---

## 16 — Summary and learning resources

```mermaid
flowchart TD
    U[User] --> T[Terminal]
    T --> S[Shell]
    S --> P[Process]
    P --> L[Libraries]
    L --> C[System calls]
    C --> K[Kernel]
    K --> H[Hardware]
    K --> V[Virtual file systems]
```

The essential mental model is that applications execute in user space, request protected services through kernel interfaces, and interact with hardware through kernel-managed resources. Shells and terminals provide convenient ways to interact with this architecture. The boot process establishes the environment before users start applications.

### Resources

| Resource | Focus |
|---|---|
| [Linux kernel documentation](https://docs.kernel.org/) | Kernel architecture and subsystems |
| [Linux man-pages](https://man7.org/linux/man-pages/) | System calls and library interfaces |
| [GNU C Library manual](https://www.gnu.org/software/libc/manual/) | C library behavior |
| [GNU Bash manual](https://www.gnu.org/software/bash/manual/) | Shell execution and expansion |
| [systemd documentation](https://systemd.io/) | Init and service management |
| [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Processes, memory and persistence |
| [The Linux Command Line](https://linuxcommand.org/tlcl.php) | Practical command-line learning |
| [ArchWiki](https://wiki.archlinux.org/) | Linux system configuration |

### Suggested teaching plan

For a two-hour introductory workshop, spend 15–20 minutes on the architecture overview and demonstrate the terminal, shell and system calls. Reserve the full chapter for a separate 60–90 minute session or independent study. Commands and illustrative outputs assume a typical GNU/Linux environment; optional tools and systemd features may be absent in WSL, containers or minimal installations.

---

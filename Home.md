# Welcome to the JabberrKernel Wiki! 🚀

**JabberrKernel** is a bare-metal, lightweight x86 operating system built from scratch in C and Assembly. It features a built-in Forth interpreter, a block file system, and core kernel games.

---

## 🧭 Quick Links
- [Getting Started & Building](#getting-started--building)
- [Forth Command Reference](#forth-command-reference)
- [Kernel Architecture](#kernel-architecture)
- [Contributing a Graphical Distro](#contributing-a-graphical-distro)

---

## 🛠️ Getting Started & Building

Clone the repository and build the kernel using standard tools (GCC, NASM, Make, and QEMU):

```bash
git clone [https://github.com/jabber403/JabberrKernel.git](https://github.com/jabber403/JabberrKernel.git)
cd JabberrKernel
make
qemu-system-x86_64 -kernel kernel.bin
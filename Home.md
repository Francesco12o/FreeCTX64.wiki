# Welcome To FreeCTX Wiki!

Welcome to the **FreeCTX64 Wiki**.

**FreeCTX64 — Free Coding To System 64** is a lightweight Linux-based development operating system built around a simple idea:

> 🐧 **Boot Linux directly into your application.**

---

## 🚀 What is FreeCTX64?

FreeCTX64 combines:

- 🐧 Linux
- 📦 An initramfs
- ⚙️ A C-based runtime
- 🛠️ A development SDK
- 🌐 Networking tools
- 🔧 Lightweight system utilities
- 💻 ARM64 support

The system is designed around a very small boot chain:

```text
Linux Kernel
     │
     ▼
   /init
     │
     ▼
FreeCTX64 Application
```

Unlike a traditional Linux installation, FreeCTX64 does not need a complete desktop environment or a conventional userspace to start an application.

---

# 📚 Wiki Contents

## 🏁 Getting Started

- **Installation** — Set up a FreeCTX64 development environment
- **Quick Start** — Build and boot your first application
- **Building FreeCTX64** — Understand the build process
- **Booting with QEMU** — Test FreeCTX64 without physical hardware
- **Raspberry Pi** — Run FreeCTX64 on ARM hardware

## 🧠 Architecture

- **Architecture Overview** — How FreeCTX64 works
- **The `/init` Process** — Why `/init` is the application
- **Initramfs** — The FreeCTX64 filesystem
- **Boot Process** — From Linux kernel to application
- **PID 1** — Understanding the FreeCTX64 runtime
- **Runtime Layout** — Structure of the FreeCTX64 filesystem

## 🛠️ SDK

- **SDK Overview**
- **Console API**
- **Math API**
- **Tasks API**
- **Timers API**
- **Execution API**
- **System API**
- **Web Server API**

## 🌐 Networking

- **ctxweb**
- **Web Server SDK**
- **Creating a C Web Server**
- **HTML Applications**
- **Port Configuration**

## 🔧 Development

- **Writing Applications**
- **Compiling Applications**
- **Creating `/init`**
- **Packaging an Initramfs**
- **Testing Applications**
- **Cross-Compilation**
- **ARM64 Development**

## 🥧 Hardware

- **Raspberry Pi**
- **ARM64 Systems**
- **Embedded Development**
- **SD Card Deployment**
- **Hardware Testing**

## 🐚 Tools

- **ctxsh**
- **ctx**
- **ctxcat**
- **ctxdel**
- **ctxinfo**
- **ctxls**
- **ctxrun**
- **ctxver**
- **ctxwrite**
- **ctxweb**

---

# ⚡ Core Concept

The fundamental FreeCTX64 workflow is:

```text
       C Source Code
             │
             ▼
          GCC/Clang
             │
             ▼
       initramfs/init
             │
             ▼
       initramfs-pack
             │
             ▼
       initramfs.img
             │
             ▼
        Linux Kernel
             │
             ▼
            /init
             │
             ▼
       Your Application
```

🔥 **Write → Build → Pack → Boot**

---

# 🐧 Why Linux?

FreeCTX64 uses Linux as its kernel while keeping the userspace intentionally focused.

This provides access to Linux functionality while allowing the resulting system to remain small and application-oriented.

FreeCTX64 is therefore useful for experimenting with:

- ⚙️ System programming
- 💻 C applications
- 🥧 ARM development
- 🌐 Small network services
- 🔧 Embedded Linux
- 🧪 Operating-system development
- 📦 Custom initramfs systems

---

# 🥧 ARM & Embedded Development

FreeCTX64 is particularly interesting for ARM-based systems.

A typical deployment can look like:

```text
             FreeCTX64
                 │
                 ▼
          initramfs.img
                 │
                 ▼
             SD Card
                 │
                 ▼
          Raspberry Pi
                 │
                 ▼
          Linux Kernel
                 │
                 ▼
               /init
                 │
                 ▼
          C Application
```

The result is an application-focused Linux system that can boot directly into the software being developed.

---

# 🧩 FreeCTX64 Philosophy

FreeCTX64 follows a few simple principles:

### ⚡ Keep it small

Only include what the application needs.

### 🛠️ Keep it programmable

C is at the center of the development environment.

### 🐧 Keep Linux

Use Linux capabilities without requiring a conventional Linux userspace.

### 🚀 Boot directly

The application can become `/init` and run as PID 1.

### 🔧 Keep it practical

FreeCTX64 is intended to be usable for real ARM hardware as well as virtual machines and development environments.

---

# 📖 Documentation

This wiki contains the deeper documentation that complements the main project README.

Start here:

➡️ **[Getting Started](Getting-Started)**

or explore the architecture:

➡️ **[Architecture Overview](Architecture-Overview)**

---

# 🌟 Welcome to FreeCTX64

```text
Linux
  +
C
  +
initramfs
  +
ARM
  +
Your application
  =
FreeCTX64
```

🐧⚡ **Build it. Pack it. Boot it.**
<div align="center">
  <h1>REACT</h1>
  <b>A Windows red-team research framework for studying EDR evasion, privilege escalation, and encrypted command-and-control.</b>
  <p><em>Remote Elevation and Persistence Access Control Technique. A from-scratch look at how Windows malware hides from security tools, escalates to the highest privilege on the system, and talks to a control server over an encrypted channel.</em></p>

  <img src="https://img.shields.io/badge/platform-Windows%20x64-blue" alt="Platform">
  <img src="https://img.shields.io/badge/language-C%2B%2B%20%7C%20MASM-blue" alt="Language">
  <img src="https://img.shields.io/badge/crypto-OpenSSL-green" alt="Crypto">
  <img src="https://img.shields.io/badge/license-MIT-purple" alt="License">

  <a href="#about">About</a>
  ·
  <a href="https://provrb.github.io/Logicgate-Rootkit/">Write-up</a>
  ·
  <a href="#what-it-does">Techniques</a>
  ·
  <a href="#how-the-pieces-fit-together">Architecture</a>
  ·
  <a href="#ethical-use">Ethical Use</a>
</div>

> **Read this first**
> REACT is offensive-security research code. I wrote it and tested it only in an isolated lab I own, to learn how these techniques work. It is not packaged or obfuscated for real delivery, and it is not meant for use against any system you do not own. See [Ethical Use](#ethical-use).

## Table of Contents

- [About](#about)
- [Start with the write-up](#start-with-the-write-up)
- [What it does](#what-it-does)
- [How the pieces fit together](#how-the-pieces-fit-together)
- [Building](#building)
- [How a defender catches it](#how-a-defender-catches-it)
- [Ethical Use](#ethical-use)

## About

REACT is a research project I built in C++ to learn how Windows malware actually works at a low level. I wanted to understand the techniques by building them and getting them to run, not just by reading about them.

There are two parts. A **client DLL** runs on the target, and a **command-and-control server** sends it commands. The client starts as a normal user and works its way up to TrustedInstaller, the highest practical privilege on Windows. It avoids the usual Windows API calls that antivirus and EDR products watch, and everything it sends to the server is encrypted.

I picked each technique in here because it taught me something specific, such as how the PE file format lays out its exports, or how Windows turns an API call into a kernel syscall. The goal was never a usable tool. It was to understand the whole chain well enough to explain how a defender would stop each step.

## Start with the write-up

This was my first long-form technical write-up, and it is the best way into the project. It walks through the design, the problems I hit and how I worked them out in x64dbg, why each technique works, and how a user or a defender can spot and block each step.

**[Read the full write-up here.](https://provrb.github.io/Logicgate-Rootkit/)**

## What it does

Each of these is built by hand, not pulled from a library.

**Direct syscalls.** Security tools watch the Windows API by hooking the functions inside `ntdll`. REACT skips those functions. It runs the `syscall` instruction itself from a small piece of hand-written assembly (`Syscalls.asm`), so the call goes straight to the kernel and the userland hooks never see it.

**Finding the syscall number at runtime.** Every `Nt*` function has a number the kernel uses to identify it, and that number changes between Windows versions. REACT reads `ntdll` in memory, finds each function, and scans the start of it for the `mov eax, <number>` instruction to pull the number out live. That keeps it working across Windows builds instead of hard-coding values.

**Resolving functions by hand.** Instead of calling `GetModuleHandle` and `GetProcAddress`, which leave a trail, REACT walks the list of loaded modules in the Process Environment Block and parses the PE export table itself to find the address of a function. Nothing sensitive ends up in the import table for an analyst to read.

**Hiding its strings.** Every sensitive function name and path is wrapped in a `HIDE()` macro, so they are not sitting in plaintext in the file where a quick `strings` scan would find them.

**Getting past UAC.** The client DLL pretends to be Windows' own `mlang.dll` by forwarding its exports, and gets loaded by `ComputerDefaults.exe`, a trusted program that elevates on its own. Paired with a fake System32 directory, this runs the payload at high integrity without a UAC prompt.

**Stealing a token.** Using the direct-syscall layer, the client opens `winlogon.exe` and copies its SYSTEM token, then starts the TrustedInstaller service and copies its token too, ending up with the highest privilege Windows hands out.

**Staying out of analysis.** It checks the debugger flag in the PEB and does a basic check for whether it is running in a virtual machine, so it is harder to study in a sandbox.

**Encrypted control channel.** The client and server trade RSA-2048 public keys and agree on an AES-256 session key, so every command and reply is encrypted (OpenSSL). The server saves each client's keys by machine GUID, so a client that reconnects keeps the same identity.

**Moving the server without touching the client.** Before connecting, the client asks a UDP endpoint where the live server is. That way the server's address and port can change without rebuilding the client.

**Ransomware module.** To follow the attack all the way through, the client can encrypt files with an AES key that is itself locked by a unique RSA-2048 keypair, stored on the server by machine GUID. It is here to show how ransomware handles its keys, nothing more. See [Ethical Use](#ethical-use).

## How the pieces fit together

```
                 UDP: client asks "where is the server right now?"
   Client DLL  ===========================================>  C2 Server
 (mlang proxy)                                               (ServerInterface)
      |                                                             |
      |   TCP: trade RSA-2048 keys, then an AES-256 session         |
      |        encrypted commands, replies, and file transfer       |
      |                                                             |
      v                                                             v
 ProcessManager        LGCrypto            NetworkManager     per-client state
 (syscalls, tokens,   (RSA and AES        (handles data        (JSON, saved by
  PEB walk, numbers)   via OpenSSL)        bigger than the      machine GUID)
                                           TCP packet size)
```

- **`ProcessManager`** does the syscalls, token work, PEB and PE parsing, and anti-analysis checks.
- **`LGCrypto`** generates the RSA keypairs and AES keys and does the encryption.
- **`NetworkManager`** handles the sockets, and splits up data too big for one TCP packet.
- **`Client`** and **`ServerInterface`** are the two ends of the control channel.
- **`Syscalls.asm`** and **`Helpers.asm`** are the hand-written syscall stubs.

## Building

You need Windows and Visual Studio. The project uses MSVC, MASM, and the Windows SDK.

1. Open `DLL.sln` in Visual Studio.
2. Pick a configuration. **Client** builds the payload DLL, and **Server** builds the control executable.
3. Go to Build, then Build Solution.

The client ends up in `out/x64/Client/` and the server in `out/x64/Server/`. Server settings such as the ports and DDNS live in `ServerInterface.h` and `ServerMain.cpp`.

## How a defender catches it

I built REACT to make the defender's side clearer, not harder, and the write-up has a full section on it. The short version:

- **Sideloading and fake directories.** Watch for DLLs loaded from odd paths by programs that elevate on their own, and check signatures and load paths.
- **Direct syscalls.** Userland hooks miss these, so you have to watch from the kernel instead, using ETW and kernel callbacks, and look for call stacks that do not add up.
- **Token theft.** Watch for a process opening `winlogon.exe` or copying a TrustedInstaller token when it has no reason to.

## Ethical Use

I wrote this for research and tested it only in isolated labs I own. It demonstrates privilege escalation, DLL hijacking, EDR evasion, and remote access so that engineers and defenders can understand these techniques and stop them.

Do not run this, or anything built from it, on a system you do not own or have written permission to test. Using it on systems that are not yours is illegal. I take no responsibility for misuse. Released under the MIT License.

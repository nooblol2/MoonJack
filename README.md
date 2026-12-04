<div align="center">

# MoonJack
**Hijack the runtime. Deny the reverse-engineer. MoonJack.**

![Lua](https://shields.io)
![Luau](https://shields.io)
![License](https://shields.io)
[![Discord](https://shields.io)](https://discord.gg)

Developed by **Team Entropy**

</div>

---

## 🛡️ About Team Entropy

### Mission
> **To stand as the ultimate shield for all creators through uncompromising technology.**

We formed Team Entropy to put an end to the reality where existing obfuscators are repeatedly cracked and bypassed. Our mission is to protect our own code—and the intellectual property poured into scripts by creators worldwide—from any form of reverse engineering or theft.

### Vision
> **Rendering code analysis obsolete through unpredictable entropy.**

We strive to build a world where every developer—except crackers—can focus purely on creation without fearing code leaks or malicious exploitation.

### Core Values
1. **Unbeatable Against Analysis**  
   Our single most non-negotiable rule is to never lose to reverse-engineers or AI. By eliminating static templates and hardcoded keys, and shifting code structures on every single build, we neutralize static and automated deobfuscation.
2. **Zero Compromise**  
   "Good enough" is not in our vocabulary. Born out of disappointment with existing tools, we stack only genuine engineering—cryptographic rigor, domain separation, and custom virtualization.
3. **Shield for Creators, Wall for Crackers**  
   MoonJack is an open, impenetrable shield for every legitimate developer. At the same time, we show zero tolerance toward malicious use or attempts to analyze our runtime.

---

## ⚡ About MoonJack

**MoonJack** is a next-generation **Lua 5.1 / Luau** obfuscation engine developed by **Team Entropy**.  
Built from the ground up to eliminate the structural weaknesses of traditional obfuscators—such as static signatures and fixed keys—MoonJack combines per-build structural polymorphism with multi-layered defense to transform your code into an impenetrable black box.

### Key Features
- **Multi-Dialect Support (Lua 5.1 & Luau)**  
  Native lexing, parsing, and generation for both standard Lua 5.1 and Roblox Luau. All emitted code is 100% self-contained with zero external runtime dependencies.
- **Zero Hardcoded Keys**  
  No master keys, encryption keys, or seed constants are ever embedded in the tool or the generated output. Keys are injected externally at runtime under a strict zero-trust model.
- **Polymorphic Code Generation**  
  Beyond simple identifier renaming, MoonJack mutates the underlying code skeleton—control flow, AST shapes, and decoder structures—on every run, defeating static signatures and AI pattern matching.
- **Multi-Family String Encryption**  
  Instead of relying on a single cipher algorithm, MoonJack dynamically selects from multiple distinct cipher families per build to protect string literals.
- **Custom Bytecode & Virtual Machine**  
  Compiles source code into a compact, custom bytecode format executed on a modular virtual machine, drastically raising the bar against static and dynamic analysis.
- **Multi-Layered Anti-Tamper**  
  Interleaves cross-chained integrity checks directly with program execution. Any attempt to tamper with constants, hook helpers, or inspect the environment triggers immediate, randomized fault responses.

---

## 🚀 Usage

MoonJack's core engine is **closed-source**.  
You can access the obfuscation service through our official Discord server.

- **Official Discord**: https://discord.gg

*(Note: This repository serves solely as public documentation and terms of service. No engine source code is hosted here.)*

---

## 📜 Terms of Use & License

**Copyright (c) 2026 Team Entropy. All Rights Reserved.**

1. **Grant of Use**  
   You are granted a limited, non-exclusive, non-transferable right to use the MoonJack obfuscation service solely to obfuscate Lua / Luau source code that you own or have explicit authorization to modify.
2. **Restrictions**  
   You may NOT reverse-engineer, decompile, disassemble, or attempt to extract the source code, algorithms, virtual machine (VM), or runtime templates of MoonJack.
3. **Acceptable Use**  
   Only obfuscate legitimate code that you have the legal right to modify. Using MoonJack to obfuscate malware, exploits, or malicious scripts is strictly prohibited and will result in an immediate ban.
4. **Disclaimer**  
   THE SERVICE AND GENERATED OUTPUT ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND. Team Entropy shall not be held liable for any damages, bugs, performance overhead, or account actions resulting from the use of this tool.

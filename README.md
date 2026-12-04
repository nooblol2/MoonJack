# MoonJack
**Hijack the runtime. Deny the reverse-engineer. MoonJack.**

`Lua 5.1` | `Luau Supported` | `Closed Source` | [Join Euphoria Discord]([https://discord.gg](https://discord.gg/f7YbMYJdAJ))  
Developed by **Team Entropy**

---

## 🛡️ About Team Entropy

### Mission & Vision
- **Mission**: **To stand as the ultimate shield for all creators through uncompromising technology.** Built to protect intellectual property from reverse engineering.
- **Vision**: **Rendering code analysis obsolete through unpredictable entropy.** Enabling developers to focus purely on creation without fear of code leaks.

### Core Values
1. **Unbeatable Against Analysis**: Neutralizes static and automated deobfuscation.
2. **Zero Compromise**: Built with high security standards.
3. **Shield for Creators, Wall for Crackers**: Impenetrable protection for legitimate code.

---

## ⚡ Why MoonJack?

**MoonJack** is a next-generation **Lua 5.1 / Luau** obfuscation engine by **Team Entropy**, engineered to protect your scripts.

- **Lua 5.1 & Luau Compatible**: Full support for standard Lua 5.1 and Roblox Luau environments.
- **Strong Protection**: Designed to resist automated pattern-matching and analysis.
- **Active Tamper Resistance**: Built-in mechanisms verify runtime integrity.
- **High Performance & Stability**: Preserves original script semantics.

---

## 🔍 Output Sample (Preview)

A small excerpt demonstrating how MoonJack transforms a single line of code into a protected runtime:

**Original Source:**
```lua
print("Hello, World!")
```

**MoonJack Output (Excerpt):**
```lua
-- MoonJack Obfuscator v1 BETA
return ((function(...) local _sjyXT = {["_ffLnc"] = {}, ["_gMTW"] = nil, ["_riuHL"] = {}, ["_tcVAu"] = 0} _sjyXT["_obQUx"] = function(...) local _fcPfK = {[4] = {94}, [2] = {72}, [3] = {214}, [1] = {191}, [5] = {226}} local _mtfwrq4 = {633179 * 2394 + 2059, 540251 * 2394 + 2197, 193581 * 2394 + 1670, 100653 * 2394 + 1808, 589405 * 2394 + 1013} local _dbDIE = (3413 * 1258414 + 314) local _srdy = 2922695307 local _nbMMI = 5 local function _mdNev(a, b) local m = _dbDIE a = a % m b = b % m local lo16 = b % (34951 + 30585) local hi16 = (b - lo16) / (34951 + 30585) return (((a * hi16) % m) * (34951 + 30585) + (a * lo16)) % m end local function _kjhCy(x) x = x % _dbDIE local y = ((695 * 2394 + 695) * x + (36343602 + 977560621)) % _dbDIE y = ((695 * 2394 + 695) * y + (36343602 + 977560621)) % _dbDIE local lo = y % (34951 + 30585) x = (y - lo) + math.floor(lo * (0 * 2394 + 31)) % (34951 + 30585) x = x % _dbDIE return x end local function _ykbLh(fragIdx, byteIdx) local x = (_srdy + fragIdx * (5181 * 512340 + 2229) + byteIdx * (_mtfwrq4[1] - _mtfwrq4[2] + 2024353013)) % _dbDIE x = _kjhCy(x) x = (x + _srdy) % _dbDIE x = _kjhCy(x) return x % 256 end local _ggRSRD = {179, 152, 125, 98, 71, 44, 17, 246} local _ggRSRDL = 8 local function _ggRSR(material) local h = (181850279 + 1984285982) % _dbDIE local ml = #material for i = 1, --[[ ... truncated ... ]],{4114251, 594744, 1447076, 2221405}}, {}, {}}}}, 1108104243, 305004, 0) local _eveXur = setmetatable({_brhKKp = _brhKKp, _brhKKph = _brhKKph, _cbfVmd = _cbfVmd}, {__index = (getfenv and getfenv(1)) or _ENV or _G}) return _vmgAdd(_bybZDi, _eveXur, _sjyXT) end return _sjyXT end)(...))["_obQUx"](...) 
```
*(Note: Actual output varies structurally on every single build.)*

---

## 🚀 Usage & Access

MoonJack is **closed-source**. You can access the obfuscation service through the **Euphoria** Discord server:

- **Euphoria Discord**: https://discord.gg

*(Note: This repository serves solely as public documentation and terms of service.)*

---

## 📜 Terms of Use & License

**Copyright (c) 2026 Team Entropy. All Rights Reserved.**

1. **Grant of Use**: Limited right to use the MoonJack service for your own Lua / Luau source code.
2. **Restrictions**: You may NOT reverse-engineer or attempt to extract the source code or logic of MoonJack.
3. **Acceptable Use**: Do not use MoonJack for malicious scripts or malware.
4. **Disclaimer**: Provided "AS IS", without warranty of any kind.

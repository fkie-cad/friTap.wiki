# Debugging friTap

This page explains how to debug friTap’s TypeScript agent using Frida’s V8 Inspector integration (Chrome DevTools).

## 1) Compile the agent (`_ssl_log.js`)

When debugging friTap, you typically modify the TypeScript agent (e.g., `agent/ssl_log.ts`). Before running friTap, compile your changes into the JavaScript bundle that friTap loads (`friTap/_ssl_log.js`).

### Recommended: local build via `frida-tools`

Install/update Frida and the CLI tooling, then compile using `frida-compile`:

```bash
python -m pip install -U frida frida-tools
frida-compile agent/ssl_log.ts -o friTap/_ssl_log.js -S
```

**Tip:** `-S` embeds source maps, which makes stack traces and debugging in DevTools less painful.

### Deprecated: Docker-based compiler

> **Deprecated:** The Docker-based compile flow is kept for compatibility only and may be removed in a future release.
> Prefer the local `frida-compile` workflow above.

From the repo root:

```bash
./compile_agent.sh
```

## 2) Start friTap in debug mode

Run friTap with the `-d` flag (debug mode). This enables:

- printing debug messages from TypeScript via `devlog()`
- a Chrome DevTools Inspector server listening on `127.0.0.1:1337`

Example: debugging the agent while hooking Thunderbird:

```bash
sudo -E ./friTap.py -d -v -p mypthunderpcap.pcap 18813
```

Example output:

```text
Start logging
Press Ctrl+C to stop logging.
[*] Running Script

[!] running in debug mode
[!] Chrome Inspector server listening on port 1337

[*] libnspr4.so found & will be hooked on Linux!
[***] Found PR_Write 0x7f20710cd450
[***] Found PR_Read 0x7f20710cd440
...
[*] Linux dynamic loader hooked.
[*] Logging TLS plaintext as pcap to mypthunderpcap.pcap
```

## 3) Attach Chrome DevTools

Open Chrome and go to:

```text
chrome://inspect
```

Depending on your Chrome version, you will see **“Configure…”** or **“Discover network targets”**.

1. Click **Configure…** / **Discover network targets**
2. Add the target: `127.0.0.1:1337`
3. You should now see a new “target” appear (Frida/Node-style inspector endpoint)
4. Click **Inspect** / **Open dedicated DevTools for Node**

The following screenshots show the general flow (UI labels may differ across Chrome versions):

![](https://github.com/fkie-cad/friTap/blob/main/images/debugging/before_set_port.png)

Set it to `127.0.0.1:1337`:

![](https://github.com/fkie-cad/friTap/blob/main/images/debugging/set_debug_port.png)

After that, you should see a new target and be able to open DevTools:

![](https://github.com/fkie-cad/friTap/blob/main/images/debugging/after_setting_the_port.png)

Once DevTools is open, you can set breakpoints, step through execution, and inspect variables:

![](https://github.com/fkie-cad/friTap/blob/main/images/debugging/start_Debugging.png)

## 4) Known quirks and workarounds

### Breakpoints hit, but “file not found” / wrong path

Chrome DevTools may fail to resolve the original source path when a breakpoint is hit:

![](https://github.com/fkie-cad/friTap/blob/main/images/debugging/error_file_not_found.png)

Even when this happens, breakpoints are usually still hit—watch for the paused state and the call stack/locals:

![](https://github.com/fkie-cad/friTap/blob/main/images/debugging/debugging_2.png)

A practical workaround is to add your local repo folder to the DevTools workspace (Sources panel):

![](https://github.com/fkie-cad/friTap/blob/main/images/debugging/nodes.png)

## 5) Frida 17+ bridge note (Java / ObjC)

Starting with **Frida 17.0.0**, language-specific bridges are no longer bundled with the GumJS runtime.  
If your scripts rely on `Java.*` or `ObjC.*`, you must install the bridges explicitly and import them in TypeScript.

Install bridges using `frida-pm`:

```bash
frida-pm install frida-objc-bridge frida-java-bridge
```

For a general introduction to debugging with Chrome DevTools, see:
https://javascript.info/debugging-chrome

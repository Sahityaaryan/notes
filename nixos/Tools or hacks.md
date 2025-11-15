
# `LOG_LEVEL=TRACE` 
- LOG_LEVEL=TRACE [the-command-to-start-the-app]
- by this you're telling the app itself to be more verbose (tell more about how you are working what error do you face)

# `journalctl` (The System's Diary)
- This is your most important tool. It's the central log for **everything** that happens on your system, from systemd services to app crashes.
- **Key commands**
	- **Follow all logs live:** `journalctl -f` (this is like a live feed of your entire computer. Run this is a separate terminal while you start your app.)
	- **See logs for a specific app:** `journalctl /path/to/the/app/binary` (e.g., `journalctl /run/current-system/sw/bin/riseup-vpn`)
	- **See logs for a system service:** `journalctl -u NetworkManager.service`

# `strace` (The ultimate trace tool)
- This is the big brother of `LOG_LEVEL=TRACE`. It logs **every single system call** an app makes.
- `strace [the-command-to-start-the-app]`
- It will print _thousands_ of lines. Don't worry. Just look at the last 20-30 lines before it crashed.

# `ss` (The Network Spy)
- It shows you all the network sockets (ports) on your system.
- **Key Commands:**
	- `ss -tulpn`
	- `-t` (tcp), `-u` (udp), `-l` (listening), `-p` (processes), `-n` (numeric ports)
	- This command answers: "What programs are listening on what ports?"

# `ldd` (The Library detective)
- This is a special one, extremely useful on NixOS. It tells you what "dynamic libraries" (.so files) a program needs to run.
- On NixOS, many non-Nix apps fail because they look for libraries in `/usr/lib` (which is empty on NixOS) instead of the Nix store. `ldd` shows you this.
- **Key Command:**
	- `ldd /path/to/the/app/binary`
	- Example: `ldd /run/current-system/sw/bin/riseup-vpn`
	- If you see any lines that say "not found," you've found your problem!

# Volatility 3 Cheatsheet (CTF Edition)

> Tested against: `Volatility 3 Framework 2.28.2`
> Memory forensics = analyzing a **RAM dump** to see what a computer was doing at the moment it was captured: running programs, network connections, typed commands, passwords, open files, malware, and more.

---

## 0. TL;DR - The 60-Second Version

```bash
# 1. What OS is this dump?
vol -f mem.raw windows.info

# 2. What was running?
vol -f mem.raw windows.pstree

# 3. What commands were run?
vol -f mem.raw windows.cmdline
vol -f mem.raw windows.consoles

# 4. Any network connections?
vol -f mem.raw windows.netscan

# 5. Any suspicious injected code?
vol -f mem.raw windows.malfind

# 6. Hunt for the flag in files
vol -f mem.raw windows.filescan | grep -iE "flag|secret|pass|\.txt|\.zip"

# 7. Dump credentials
vol -f mem.raw windows.hashdump
```

---

## 1. How Volatility 3 Commands Are Built

```
vol  [GLOBAL OPTIONS]  -f <dumpfile>  <PLUGIN>  [PLUGIN OPTIONS]
```

| Part | Meaning | Example |
|------|---------|---------|
| `vol` | The program (may be `vol.py` or `python3 vol.py` depending on install) | `vol` |
| Global options | Go **before** the plugin name | `-r json`, `-o ./out`, `-q` |
| `-f` | The memory image file | `-f mem.raw` |
| Plugin | What you want to know | `windows.pslist` |
| Plugin options | Go **after** the plugin name | `--pid 1234`, `--dump` |

**Golden rule:** global options **before** the plugin, plugin options **after**.

```bash
vol -f mem.raw -o ./dumps windows.pslist --pid 1234 --dump
#   ^global^   ^global^    ^plugin^     ^plugin options^
```

### Plugin naming

Plugins are prefixed by the OS they target:

| Prefix | Targets |
|--------|---------|
| `windows.` | Windows dumps |
| `linux.` | Linux dumps |
| `mac.` | macOS dumps |
| *(no prefix)* | Generic tools (`banners.Banners`, `yarascan.YaraScan`, `timeliner.Timeliner`) |

> **Different from Volatility 2:** there is **no `--profile`**. Vol3 auto-detects Windows from the dump and downloads symbols. For Linux/Mac you provide symbol tables (see Section 8).

---

## 2. Global Options Explained

These are the options from your `vol -h` output, translated.

| Option | What it does | When to use it |
|--------|--------------|----------------|
| `-f FILE` | The memory image to analyze | **Always** |
| `-o DIR` | Output directory for **dumped files** (processes, DLLs, files) | Any time you use `--dump` |
| `-r RENDERER` | Output format: `quick` (default), `pretty`, `json`, `jsonl`, `csv`, `none` | Use `csv` or `json` to process results with scripts |
| `-q` | Quiet - hide the progress bar | Cleaner output when piping to `grep` |
| `-v` / `-vv` / `-vvv` | Verbose logging (more `v` = more detail) | Debugging when a plugin fails |
| `-l LOG` | Save log output to a file | Keeping a record |
| `-s DIR` | Extra **symbol table** directories | Linux/Mac dumps, offline Windows |
| `-p DIR` | Extra **plugin** directories | Using community plugins |
| `-c FILE` | Load a config file (JSON) | Reusing settings |
| `--save-config FILE` | Save the settings that were used | Reproducibility |
| `--write-config` | Write config to `config.json` | Same idea |
| `--parallelism {processes,threads,off}` | Speed up scanning | Large dumps (`off` helps if it crashes) |
| `--clear-cache` | Wipe cached scan results | Weird/stale results |
| `--cache-path PATH` | Where the cache lives | Custom disk location |
| `--offline` | **Don't** try to download symbols | No internet; symbols already available |
| `-u URL` | URL to download symbol packs from | Custom symbol server |
| `--filters` | Filter output rows (advanced) | Check `vol -h` for the syntax |
| `--hide-columns` | Hide specific output columns | Narrowing wide tables |
| `--single-location`, `--stackers`, `--single-swap-locations` | Control how the dump layer is built | Rare: unusual dump formats, swap files |

### Quick output tricks

```bash
# Save results to a file
vol -q -f mem.raw windows.pslist > pslist.txt

# Search results
vol -q -f mem.raw windows.filescan | grep -i flag

# JSON for scripting (works great with jq)
vol -q -r json -f mem.raw windows.netscan | jq '.[] | select(.State=="ESTABLISHED")'

# CSV for spreadsheets
vol -q -r csv -f mem.raw windows.pslist > pslist.csv

# List every available plugin
vol -h | less
```

---

## 3. Recommended CTF Workflow

```
1. IDENTIFY   ->  windows.info / banners.Banners
2. PROCESSES  ->  pslist, pstree, psscan (compare them!)
3. ACTIVITY   ->  cmdline, consoles, cmdscan
4. NETWORK    ->  netscan, netstat
5. FILES      ->  filescan, dumpfiles
6. SUSPICIOUS ->  malfind, dlllist, handles
7. SECRETS    ->  hashdump, lsadump, strings, registry
8. FLAG       ->  grep EVERYTHING for flag{, CTF{, HTB{, etc.
```

**Mindset:** CTF memory challenges nearly always revolve around **one weird process**. Find the process that doesn't belong (misspelled name, wrong parent, running from `Temp`, `notepad.exe` with no reason to exist), then dig into it.

---

## 4. Windows Plugins

### 4.1 Identify the dump

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.info` | Shows OS version, build, architecture, kernel base, system time of capture | **Run first.** Confirms it's a valid Windows dump and gives the capture time (useful for timelines and "what date was this taken?" questions) |
| `banners.Banners` | Searches for OS banner strings in the dump | Helps identify unknown dumps (especially Linux/Mac kernels) |
| `windows.verinfo` | Shows version info (file/product version) of loaded modules | Sometimes asked about a specific DLL/EXE version |

```bash
vol -f mem.raw windows.info
```

---

### 4.2 Processes: "What was running?"

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.pslist` | Lists processes by walking the OS's **official process list**: PID, PPID, name, threads, start/exit time | The baseline view. Quick overview |
| `windows.psscan` | Scans raw memory for process structures. Finds **hidden and terminated** processes | If it's in `psscan` but NOT `pslist`, it's hidden or exited (rootkit / malware behaviour) |
| `windows.pstree` | Same as pslist but as a **parent/child tree** | Spot weird parents (e.g. `cmd.exe` spawned by `winword.exe` = malicious macro) |
| `windows.psxview` | Cross-compares multiple process sources *(newer versions)* | Another way to find hidden processes |
| `windows.cmdline` | Shows the **full command line** that launched each process | Reveals arguments, file paths, URLs, sometimes flags or passwords |
| `windows.envars` | Shows **environment variables** per process | Flags and secrets sometimes hide in custom env vars |
| `windows.getsids` | Shows which user/SID owns each process | "Which user ran the malware?" |
| `windows.privileges` | Shows process privileges | Detecting privilege escalation (e.g. `SeDebugPrivilege`) |
| `windows.sessions` | Shows login sessions and their processes | Multi-user / RDP scenarios |

```bash
vol -f mem.raw windows.pslist
vol -f mem.raw windows.psscan
vol -f mem.raw windows.pstree
vol -f mem.raw windows.cmdline
vol -f mem.raw windows.cmdline --pid 1234
```

**Red flags to look for:**
- Names that are almost right: `scvhost.exe`, `svch0st.exe`, `lsasss.exe`
- `svchost.exe` whose parent isn't `services.exe`
- Executables running from `\Temp\`, `\AppData\`, `\Downloads\`, `\Users\Public\`
- `cmd.exe` / `powershell.exe` launched by Office apps or browsers
- Multiple copies of programs that should only run once (`lsass.exe`)

---

### 4.3 Command history: "What did the user/attacker type?"

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.cmdscan` | Recovers **command history** from `conhost`/`csrss` memory | Typed commands (e.g. `echo flag{...}`) |
| `windows.consoles` | Recovers **console input AND output**, including what was printed | Often better than cmdscan: shows output of commands too. **Frequent flag source** |

```bash
vol -f mem.raw windows.consoles
vol -f mem.raw windows.cmdscan
```

---

### 4.4 Network: "Who was it talking to?"

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.netscan` | Scans memory for network connections and listening sockets (TCP/UDP, IPs, ports, state, owning PID) | Find C2 servers, attacker IPs, reverse-shell ports. "What IP did the malware connect to?" |
| `windows.netstat` | Walks live network structures (like `netstat` on the machine) | Works best on newer Windows; may miss closed connections |

```bash
vol -f mem.raw windows.netscan
vol -q -f mem.raw windows.netscan | grep -E "ESTABLISHED|LISTENING"
```

> Tip: In CTFs the answer is often `IP:PORT` of an `ESTABLISHED` connection owned by a suspicious PID. Match the **PID** from `netscan` to your process list.

---

### 4.5 Files: "What files existed or were open?"

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.filescan` | Scans memory for **file objects**: file paths, with their memory offsets | Find documents, flag files, secrets, archives, even deleted ones still cached |
| `windows.dumpfiles` | **Extracts** a file from memory to disk | After `filescan` finds an interesting file, pull it out |
| `windows.handles` | Lists everything a process has **open**: files, registry keys, mutexes, etc. | See what a suspicious process was touching |
| `windows.mftscan.MFTScan` | Finds **NTFS Master File Table** records in memory | Recover filenames and even small file contents (resident data) |
| `windows.symlinkscan` | Finds symbolic links | Rare |

```bash
# Step 1: find it
vol -q -f mem.raw windows.filescan | grep -i "flag"

# Step 2: dump it, using the offset (first column) from filescan
vol -f mem.raw -o ./dumps windows.dumpfiles --physaddr 0x3e8a1230

# Or dump everything belonging to one process
vol -f mem.raw -o ./dumps windows.dumpfiles --pid 1234
```

**Handy grep patterns for filescan:**

```bash
grep -iE "flag|secret|password|key|\.txt|\.docx|\.zip|\.kdbx|\.pdf|\.png|Desktop|Documents|Downloads"
```

---

### 4.6 Malware hunting

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.malfind` | Finds memory regions that are **executable + writable** and not backed by a file, a classic sign of **injected code**. Shows a hex preview | "Which process has injected code?" Look for `MZ` header (`4d 5a`) = a hidden Windows executable |
| `windows.dlllist` | Lists DLLs loaded by each process | Spot odd/unsigned DLLs, DLLs loaded from weird paths |
| `windows.ldrmodules` | Detects DLLs unlinked from the normal module lists | DLL hiding / injection |
| `windows.hollowprocesses` | Detects **process hollowing** *(newer versions)* | Legit-looking process with malware inside |
| `windows.svcscan` | Lists **Windows services** and their binary paths | Persistence via malicious services |
| `windows.modules` / `windows.modscan` | Lists kernel drivers (loaded / scanned) | Rootkit drivers |
| `windows.driverscan` | Scans for driver objects | Rootkit detection |
| `windows.ssdt` | Shows the System Service Descriptor Table | Detect hooked system calls (rootkits) |
| `windows.callbacks` | Lists registered kernel callbacks | Rootkit persistence |
| `windows.vadinfo` | Memory region (VAD) details for a process | Deep dive into suspicious memory |
| `windows.mutantscan` | Finds **mutexes** | Malware often uses a known mutex name as an "I'm already running" marker. Handy for identifying malware families |

```bash
# Find injected code and extract it to disk
vol -f mem.raw -o ./dumps windows.malfind --dump

# Dump a suspicious process's executable
vol -f mem.raw -o ./dumps windows.pslist --pid 1234 --dump

# Dump a process's DLLs
vol -f mem.raw -o ./dumps windows.dlllist --pid 1234 --dump
```

After dumping, analyze the file outside Volatility:

```bash
file dumps/*
strings -a dumps/pid.1234.*.dmp | less
sha256sum dumps/*          # then check on VirusTotal
```

---

### 4.7 Passwords and credentials

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.hashdump` | Extracts local account **NTLM password hashes** (SAM) | Crack with `hashcat -m 1000` or `john --format=NT`. Common "what's the user's password?" challenge |
| `windows.lsadump` | Extracts **LSA secrets** (service passwords, auto-logon passwords, etc.) | Sometimes contains plaintext passwords |
| `windows.cachedump` | Extracts **cached domain credentials** | Crack with `hashcat -m 2100` (MS-Cache v2) |
| `windows.registry.userassist` | Shows programs the user ran via GUI, with run counts and timestamps | "Which programs did the user launch?" |

```bash
vol -f mem.raw windows.hashdump

# Crack the NT hash portion (the last long hex string)
hashcat -m 1000 hashes.txt /usr/share/wordlists/rockyou.txt
# or
john --format=NT hashes.txt --wordlist=/usr/share/wordlists/rockyou.txt
```

Hash format reminder: `username:RID:LMhash:NThash:::` - you crack the **NT hash**.
Also try the NT hash on [crackstation.net](https://crackstation.net) for easy ones.

---

### 4.8 Registry

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `windows.registry.hivelist` | Lists registry hives loaded in memory with their offsets | Starting point for registry work |
| `windows.registry.printkey` | Prints a registry key and its values | Read specific keys (persistence, settings, installed software) |
| `windows.registry.userassist` | Decodes UserAssist (program execution history) | Execution evidence |
| `windows.registry.certificates` | Lists certificates in the registry | Rare |

```bash
vol -f mem.raw windows.registry.hivelist

# Persistence locations (very common CTF questions)
vol -f mem.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run"
vol -f mem.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\RunOnce"
vol -f mem.raw windows.registry.printkey --key "SYSTEM\CurrentControlSet\Services"

# Recursively dump a key tree
vol -f mem.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run" --recurse
```

**Common registry spots:**

| Key | Why check it |
|-----|--------------|
| `...\CurrentVersion\Run` / `RunOnce` | Programs that auto-start (malware persistence) |
| `SYSTEM\CurrentControlSet\Services` | Installed services |
| `SYSTEM\CurrentControlSet\Control\ComputerName\ComputerName` | The machine's hostname |
| `SOFTWARE\Microsoft\Windows NT\CurrentVersion` | OS info, install date |
| `SAM\Domains\Account\Users` | User accounts |

---

### 4.9 Strings and pattern search (the "grep the whole RAM" approach)

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `yarascan.YaraScan` | Searches memory for strings or **YARA rules** | Search for `flag{` anywhere in RAM |
| `windows.vadyarascan` | YARA scan limited to process memory regions (VADs) | Search inside a single suspicious process |
| `windows.strings` | Maps raw strings (from the `strings` tool) back to **which process** they belong to | "Which process held this URL/password?" |
| `windows.memmap` | Maps a process's memory pages; `--dump` extracts the whole process memory | Then run `strings`/`grep` on it. **Classic trick for notepad/browser/chat apps** |

```bash
# Search the whole dump for a string
vol -f mem.raw yarascan.YaraScan --yara-rules "flag{"

# Search inside one process only
vol -f mem.raw windows.vadyarascan --pid 1234 --yara-rules "password"

# Dump all memory of a process, then search it
vol -f mem.raw -o ./dumps windows.memmap --pid 1234 --dump
strings -a ./dumps/pid.1234.dmp | grep -i "flag"
strings -a -el ./dumps/pid.1234.dmp | grep -i "flag"   # -el = UTF-16 (Windows loves UTF-16)
```

> **Pro tip:** Windows stores lots of text as **UTF-16 little-endian**. Always run `strings` **twice**: once normal (`-a`) and once with `-el`.

#### Whole-image strings (no Volatility needed)

```bash
strings -a mem.raw | grep -iE "flag\{|ctf\{"
strings -a -el mem.raw | grep -iE "flag\{|ctf\{"
```

---

### 4.10 Timeline

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `timeliner.Timeliner` | Builds a **timeline** of events from many plugins | "What happened first?" / ordering attacker actions |
| `windows.thrdscan` | Scans thread objects with creation times | Fine-grained timing, finding hidden threads |

```bash
vol -f mem.raw timeliner.Timeliner --create-bodyfile
```

---

## 5. Linux Plugins

> Linux dumps need a **matching symbol table (ISF)**. See Section 8.

| Plugin | What it does / shows | CTF relevance |
|--------|----------------------|---------------|
| `banners.Banners` | Finds the kernel version string | **Run first**: tells you which symbols you need |
| `linux.pslist` | Lists processes | Baseline |
| `linux.pstree` | Process tree | Parent/child relationships |
| `linux.psaux` | Processes with full command-line arguments | Like `ps aux`: shows arguments and passwords passed on the command line |
| `linux.bash` | Recovers **bash command history** from memory | **Top CTF plugin**: what commands were run (including `echo flag`, `wget`, `nc`, `ssh`) |
| `linux.lsof` | Open files per process | What a process was touching |
| `linux.sockstat` | Network sockets | C2 connections, listening backdoors |
| `linux.ip.Addr` | Network interface addresses | Machine IP info |
| `linux.lsmod` | Loaded kernel modules | Rootkit detection |
| `linux.hidden_modules` | Finds hidden kernel modules | Rootkits |
| `linux.check_syscall` | Checks the syscall table for hooks | Rootkits |
| `linux.malfind` | Finds injected/suspicious memory regions | Malware |
| `linux.proc.Maps` | Memory maps for each process | Locate interesting regions |
| `linux.elfs` | Lists ELF binaries in process memory | Finding injected/loaded binaries |
| `linux.envars` | Environment variables | Secrets/flags hidden in env |
| `linux.mountinfo` | Mounted filesystems | Where was data stored |
| `linux.pagecache.Files` | Files cached in memory (can extract with `--dump` in newer versions) | Recover file contents |
| `linux.boottime` | When the system booted | Timeline |

```bash
vol -f linux.mem banners.Banners
vol -f linux.mem linux.pslist
vol -f linux.mem linux.bash
vol -f linux.mem linux.psaux
vol -f linux.mem linux.sockstat
```

---

## 6. macOS Plugins (rare in CTFs)

| Plugin | What it does |
|--------|--------------|
| `mac.pslist` / `mac.pstree` | Processes |
| `mac.bash` | Shell history |
| `mac.netstat` | Network connections |
| `mac.ifconfig` | Network interfaces |
| `mac.lsof` | Open files |
| `mac.mount` | Mounted filesystems |
| `mac.malfind` | Injected code |

---

## 7. Cross-Platform / Utility Plugins

| Plugin | What it does | CTF relevance |
|--------|--------------|---------------|
| `banners.Banners` | Finds OS banners | Identify unknown dumps |
| `yarascan.YaraScan` | YARA/string search through memory | Search for flags, URLs, keys |
| `timeliner.Timeliner` | Combined timeline | Ordering events |
| `layerwriter.LayerWriter` | Converts/writes a memory layer to a raw file | Convert odd dump formats |
| `isfinfo.IsfInfo` | Lists the symbol tables Volatility knows about | Debugging "no symbols" errors |
| `configwriter.ConfigWriter` | Writes the config for the dump | Reusing settings |

---

## 8. Symbols (the thing that breaks most often)

Volatility needs **symbol tables** to understand a dump's internal structures.

### Windows
- Symbols are **downloaded automatically** from Microsoft (internet required the first time) and cached.
- No internet? Use `--offline` and place the Windows ISF packs in the `symbols/` folder:

```bash
# Put windows.zip (symbol pack) into the symbols folder, or point to it
vol -s /path/to/symbols -f mem.raw windows.info
```

### Linux
You need an ISF that matches the **exact kernel**.

```bash
# 1. Get the kernel version
vol -f linux.mem banners.Banners

# 2. Find or build a matching ISF
#    - Check community packs (e.g. Abyss-W4tcher's linux-symbols repo on GitHub)
#    - Or build one with dwarf2json from the matching debug kernel

# 3. Put the .json / .json.xz file in the symbols/linux/ folder, or use -s
vol -s ./symbols -f linux.mem linux.pslist
```

> In CTFs the challenge **often includes** the matching symbols, or the kernel is a common distro whose symbols are available online.

### Common errors

| Error | Meaning | Fix |
|-------|---------|-----|
| `Unable to validate the plugin requirements` | No symbols found / wrong OS | Check the OS with `banners.Banners`; add symbols with `-s` |
| `Unsatisfied requirement ... symbol_table_name` | Missing symbol table | Provide ISF / allow internet for Windows |
| Output is empty | Wrong plugin for that OS, or paged-out memory | Try `psscan`, `netscan`, other plugins |
| Very slow | Large dump + big scan | Be patient; try `--parallelism processes` |
| Stale/odd results | Cache issue | `vol --clear-cache` |

---

## 9. CTF Scenario Playbook

### "Find the flag"
```bash
vol -q -f mem.raw windows.filescan | grep -iE "flag|secret"
vol -f mem.raw windows.consoles
vol -f mem.raw windows.cmdline
strings -a mem.raw | grep -iE "flag\{|ctf\{"
strings -a -el mem.raw | grep -iE "flag\{|ctf\{"
vol -f mem.raw yarascan.YaraScan --yara-rules "flag{"
```

### "What's the user's password?"
```bash
vol -f mem.raw windows.hashdump        # then crack the NT hash
vol -f mem.raw windows.lsadump
```

### "Which process is malicious?"
```bash
vol -f mem.raw windows.pstree          # odd parent/child?
vol -f mem.raw windows.psscan          # hidden processes?
vol -f mem.raw windows.malfind         # injected code?
vol -f mem.raw windows.cmdline         # suspicious arguments?
```

### "What IP did the attacker connect from / to?"
```bash
vol -f mem.raw windows.netscan
```

### "What did the user type in Notepad / see in a browser?"
```bash
vol -f mem.raw windows.pslist | grep -iE "notepad|chrome|firefox|msedge"
vol -f mem.raw -o ./dumps windows.memmap --pid <PID> --dump
strings -a -el ./dumps/pid.<PID>.dmp | grep -iE "flag|password"
```

### "Extract the malware sample"
```bash
vol -f mem.raw -o ./dumps windows.pslist --pid <PID> --dump
# or from injected memory:
vol -f mem.raw -o ./dumps windows.malfind --pid <PID> --dump
sha256sum ./dumps/*      # look up on VirusTotal
```

### "How does the malware survive a reboot?" (persistence)
```bash
vol -f mem.raw windows.registry.printkey --key "Software\Microsoft\Windows\CurrentVersion\Run"
vol -f mem.raw windows.svcscan
```

### "What files did the process open?"
```bash
vol -f mem.raw windows.handles --pid <PID>
```

### "When did this happen?"
```bash
vol -f mem.raw windows.info            # capture time
vol -f mem.raw windows.pslist          # process create/exit times
vol -f mem.raw timeliner.Timeliner
```

### "Linux: what did the attacker run?"
```bash
vol -f linux.mem linux.bash
vol -f linux.mem linux.psaux
vol -f linux.mem linux.sockstat
```

---

## 10. Pitfalls and Pro Tips

- **`pslist` vs `psscan`**: always compare. Differences = hidden or terminated processes.
- **PID is your thread to pull**: once you spot a suspicious PID, run `cmdline`, `handles`, `dlllist`, `netscan`, `malfind` and `memmap --dump` *with that PID*.
- **Parent matters**: `pstree` often tells the whole story (Word -> cmd -> powershell -> payload).
- **Use `--pid`** on most process plugins to cut noise.
- **UTF-16 strings**: run `strings -el` as well as plain `strings`.
- **Not everything is in RAM**: deleted or paged-out data may be missing. If one plugin finds nothing, try another angle.
- **Flags are often encoded**: Base64, hex, ROT13, XOR. Run `echo "..." | base64 -d`, or use CyberChef.
- **Dumped files may be archives/images**: run `file`, `binwalk`, `exiftool`, `7z x` on them.
- **Unknown plugin options?** `vol -f mem.raw <plugin> -h` prints that plugin's specific options.
- **Save output early**: `> output.txt`. Re-running big scans on large dumps is slow.

---

## 11. Handy Companion Tools

| Tool | Use |
|------|-----|
| `strings` | Pull readable text from dumps (use `-a` and `-el`) |
| `grep` / `ripgrep` | Search outputs |
| `jq` | Parse `-r json` output |
| `file`, `binwalk`, `exiftool` | Identify and inspect dumped files |
| `hashcat`, `john` | Crack hashes from `hashdump`/`cachedump` |
| `CyberChef` | Decode Base64/hex/XOR flags |
| `VirusTotal` | Check hashes of dumped malware |
| `foremost` / `photorec` | Carve files from raw dumps |
| `dwarf2json` | Build Linux/Mac symbol tables |
| `LiME` / `WinPmem` / `DumpIt` | Tools that *create* memory dumps (good to recognize in challenge descriptions) |

---

## 12. Printable Mini Reference

```
IDENTIFY    windows.info | banners.Banners
PROCESSES   pslist | psscan | pstree | cmdline | envars
HISTORY     consoles | cmdscan | linux.bash
NETWORK     netscan | netstat | linux.sockstat
FILES       filescan | dumpfiles | handles | mftscan.MFTScan
MALWARE     malfind | dlllist | ldrmodules | svcscan | ssdt
CREDS       hashdump | lsadump | cachedump
REGISTRY    registry.hivelist | registry.printkey | registry.userassist
SEARCH      yarascan.YaraScan | memmap --dump + strings
TIMELINE    timeliner.Timeliner
```

Happy hunting, and may your flags be plaintext.

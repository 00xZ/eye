<div align="center">

# 👁️ EYE
### *See More With an Extra Eye*

**An all-in-one recon & vulnerability automation framework for bug hunters and web security researchers.**

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Kali](https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/status-active-success?style=for-the-badge)

</div>

---

## 📸 Preview

<div align="center">
<img src="https://github.com/00xZ/eye/blob/main/Screenshot_2026-12-05_07-06-49.png?raw=true" width="85%">
</div>

---

## 📖 Table of Contents

- [About](#-about)
- [Installation](#-installation)
- [Output Structure](#-output-structure)
- [Usage](#️-usage)
- [Chaining & `--all`](#-chaining--all-mode)
- [Command Reference](#-command-reference)
- [Required Tools](#-required-tools)
- [Custom Modules](#-custom-modules)
- [Latest Updates](#-latest-updates)
- [Legal Notice](#️-legal-notice)
- [Contributing](#-contributing--support)

---

## 🧠 About

`eye` chains together dozens of industry-standard recon and exploitation tools into a single automated workflow — subdomain enumeration, URL mining, parameter discovery, and vulnerability scanning — so you can skip the manual setup and get straight to analysis.

| | |
|---|---|
| 🔗 **Chained workflows** | Combine multiple scan & exploit modules in one command |
| 🧩 **Custom exploit slots** | Drop your own checks into `vuln3()` — unlimited extensibility |
| 📂 **Organized output** | Every result sorted per-domain, ready for triage |
| ⚡ **Fast by default** | Built on the same tools top bug hunters already use |

---

## ⚡ Installation

```bash
git clone https://github.com/00xZ/eye.git
cd eye
chmod +x *
./setup.sh
```

---

## 📂 Output Structure

Every scan is saved under its own folder, keeping targets isolated and easy to revisit:

```
output/
└── thewebsite.com/
    ├── raw_urls.txt
    ├── subs.txt
    ├── alive.txt
    ├── xss.txt / sqli.txt / lfi.txt / ssti.txt ...
    └── VULN_*.txt   ← confirmed findings land here
```

---

## 🕹️ Usage

### 🔍 Scan Mode
Subdomain enum + URL mining + GF pattern parsing.
```bash
./eye.sh --scan thewebsite.com
```
<img src="https://github.com/00xZ/eye/blob/main/tools/scanning.PNG?raw=true" width="80%">

---

### 💥 Exploit Mode
Full chain: subdomains → alive check → params → vuln scan.
```bash
./eye.sh --exploit thewebsite.com
```

---

### 🧩 Nuclei Mode
CVE and template-based scanning.
```bash
./eye.sh --nuke thewebsite.com
```
<img src="https://github.com/00xZ/eye/blob/main/tools/toolCustom.PNG?raw=true" width="80%">

---

## 🔗 Chaining & `--all` Mode

Flags can be **stacked in any order** — the domain can go anywhere in the command, and each module runs in sequence:

```bash
./eye.sh --scan thewebsite.com --dalfox
./eye.sh --lscan --xss --lfi thewebsite.com
```

Run the **entire** vulnerability suite in one shot with `--all` — this triggers a deep scan followed by every scanner module back-to-back:

```bash
./eye.sh --all thewebsite.com
```

> ⏱️ Heads up: `--all` runs everything serially against a single target. Depending on scope size this can take a while — perfect for a "walk away and come back" scan.

---

## 📋 Command Reference

<table>
<tr><th colspan="2">🔎 Scan Methods</th></tr>
<tr><td><code>--scan</code></td><td>Subdomains / GAU or Waymore / GF parsing</td></tr>
<tr><td><code>--scan-deep</code></td><td>Waymore + deep httpx + subfinder + GF (custom patterns)</td></tr>
<tr><td><code>--scan-file</code></td><td>Scan a list of domains from a file</td></tr>
<tr><td><code>--scope-scan</code></td><td>Scan a list of domains, merged into one output folder</td></tr>
<tr><td><code>--lscan</code></td><td>Lightweight: subdomains / GAU / parsing</td></tr>
<tr><td><code>--odd-scan</code></td><td>Alternate scan flow</td></tr>
<tr><td><code>--ts</code></td><td>FFuF subdomain fuzzing, then directory fuzzing</td></tr>

<tr><th colspan="2">💥 Exploitation</th></tr>
<tr><td><code>--exploit</code></td><td>Subenum + alive check + params + vuln scan</td></tr>
<tr><td><code>--all</code></td><td>Runs <code>--scan-deep</code>, then every scanner below</td></tr>
<tr><td><code>--custom</code></td><td>Custom exploit modules (<code>vuln3()</code>)</td></tr>

<tr><th colspan="2">🎯 Vulnerability Scanners</th></tr>
<tr><td><code>--xss</code></td><td>XSS scan (Dalfox)</td></tr>
<tr><td><code>--dalfox</code></td><td>Dalfox custom-payload chain — open redirect, SSTI, LFI, command injection, XSS</td></tr>
<tr><td><code>--lfi</code></td><td>LFI scan (LFIscanner)</td></tr>
<tr><td><code>--lfi-nuclei</code></td><td>LFI scan (Nuclei templates)</td></tr>
<tr><td><code>--ssti</code></td><td>SSTI scan (TPLmap)</td></tr>
<tr><td><code>--csrf</code></td><td>CRLF injection scan (crlfuzz)</td></tr>
<tr><td><code>--crlf</code></td><td>CRLF injection (crlfuzz)</td></tr>
<tr><td><code>--sqli2</code></td><td>SQL Injection (ScanQLi)</td></tr>
<tr><td><code>--sqli3</code></td><td>SQL Injection (SqliSniper)</td></tr>
<tr><td><code>--nuke-sqli</code></td><td>SQL Injection (Nuclei + error-based probe)</td></tr>
<tr><td><code>--or</code></td><td>Open Redirect (Nuclei)</td></tr>
<tr><td><code>--or-quick</code></td><td>Open Redirect (quick/manual check)</td></tr>
<tr><td><code>--nuke-cve</code></td><td>Nuclei CVE scan</td></tr>
<tr><td><code>--js-secret</code></td><td>SecretFinder scan on JS files</td></tr>
<tr><td><code>--js-secret-patterns</code></td><td>Regex-based secret/credential scan on JS files</td></tr>
<tr><td><code>--keys</code></td><td>Dump API keys from JS files (mantra)</td></tr>
</table>

---

## 🧱 Required Tools

<table>
<tr><th>Tool</th><th>Purpose</th><th>Link</th></tr>
<tr><td><b>gf</b></td><td>Pattern-based URL matching</td><td><a href="https://github.com/tomnomnom/gf">repo</a> · <a href="https://github.com/1ndianl33t/Gf-Patterns">patterns</a></td></tr>
<tr><td><b>Gxss</b></td><td>Reflected parameter detection</td><td><a href="https://github.com/KathanP19/Gxss">repo</a></td></tr>
<tr><td><b>trashcompactor</b></td><td>URL de-duplication / cleanup</td><td><a href="https://github.com/michael1026/trashcompactor">repo</a></td></tr>
<tr><td><b>dalfox</b></td><td>XSS & custom-payload scanning</td><td><a href="https://github.com/hahwul/dalfox">repo</a></td></tr>
<tr><td><b>xray</b></td><td>Multi-vuln active scanning</td><td><a href="https://github.com/chaitin/xray">repo</a></td></tr>
<tr><td><b>anew</b></td><td>Append-if-new output handling</td><td><a href="https://github.com/tomnomnom/anew">repo</a></td></tr>
<tr><td><b>waymore</b></td><td>Historical URL mining</td><td><a href="https://github.com/xnl-h4ck3r/waymore">repo</a></td></tr>
<tr><td><b>dirsearch</b></td><td>Directory/file brute-forcing</td><td><a href="https://github.com/maurosoria/dirsearch">repo</a></td></tr>
<tr><td><b>qsreplace</b></td><td>Query string value replacement</td><td><a href="https://github.com/tomnomnom/qsreplace">repo</a></td></tr>
<tr><td><b>ghauri</b></td><td>SQL injection exploitation</td><td><a href="https://github.com/r0oth3x49/ghauri">repo</a></td></tr>
<tr><td><b>nuclei</b></td><td>Template-based vuln scanning</td><td><a href="https://github.com/projectdiscovery/nuclei">repo</a></td></tr>
<tr><td><b>paramspider</b></td><td>Parameter discovery</td><td><a href="https://github.com/devanshbatham/ParamSpider">repo</a></td></tr>
<tr><td><b>httpx</b></td><td>HTTP probing & metadata</td><td><a href="https://github.com/projectdiscovery/httpx">repo</a></td></tr>
<tr><td><b>parallel</b></td><td>Parallel command execution</td><td><a href="https://github.com/parallel-finance/parallel">repo</a></td></tr>
<tr><td><b>gdn</b></td><td>Domain/asset enumeration helper</td><td><a href="https://github.com/kmskrishna/gdn">repo</a></td></tr>
<tr><td><b>LFIscanner</b></td><td>Local file inclusion scanning</td><td><a href="https://github.com/R3LI4NT/LFIscanner">repo</a></td></tr>
<tr><td><b>TPLmap</b></td><td>Server-side template injection</td><td><a href="https://github.com/epinna/tplmap">repo</a></td></tr>
</table>

---

## 🧩 Custom Modules

Want to bolt on your own checks? Drop them into:

```bash
vuln3() {
    # your custom exploit logic here
}
```

There's no cap on how many custom functions you chain in — wire a new one into the `run_action` dispatcher and it behaves exactly like a built-in module, including support for `--all` chaining.

---

## 🆕 Latest Updates

- ✅ **`--all` flag** — runs `--scan-deep` followed by every vulnerability scanner in sequence
- ✅ **`--dalfox` module** — custom-payload chain for open redirect, SSTI, LFI, command injection, and XSS
- ✅ **JS secret pattern scanner** — regex-based credential/token detection across downloaded JS assets
- ✅ **LFIscanner** integration — [repo](https://github.com/R3LI4NT/LFIscanner)
- ✅ **TPLmap** integration — [repo](https://github.com/epinna/tplmap)

---

## ⚠️ Legal Notice

> This tool is intended for **authorized, ethical security testing only**.
> Do **NOT** scan systems without explicit permission. Unauthorized scanning may be illegal in your jurisdiction.

---

## ⭐ Contributing & Support

Suggestions, bug reports, and pull requests are always welcome.

<div align="center">

**Let's push `eye` to see even more.** 👁️✨

</div>

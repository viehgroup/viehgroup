<p align="center">
  <img src="assets/banner.svg" alt="VIEH Group: open-source security for the AI era" width="100%">
</p>

**VIEH Group** builds free, open-source security tools. Our current focus is the new attack
surface that AI and modern development created: coding agents, hidden prompts, package
registries, editor extensions and dependency updates, plus urgent fixes like the 2026 nginx flaws.

Every tool is MIT-licensed, has no dependencies, and is tested against real-world attacks and real packages.

## 🛡️ Security tools

| Tool | What it stops |
|---|---|
| **[sandboxwatch](https://github.com/viehgroup/sandboxwatch)** | **AI agent sandbox, DevContainer & Docker security auditor.** Checks Docker Sandboxes for `CVE-2026-136998` and audits DevContainers, Compose files & Dockerfiles for breakout and host-key mount risks. |
| **[credwatch](https://github.com/viehgroup/credwatch)** | **Credential, AI token & service-account blast-radius auditor.** Maps your Non-Human Identity (NHI) BOM, wildcard IAM, Kubernetes `cluster-admin`, credential reuse, and exposed AI/MCP secrets. |
| **[ciwatch](https://github.com/viehgroup/ciwatch)** | **GitHub Actions security auditor & CI tampering forensics.** Catches `pull_request_target` PwnRequests, unpinned actions, AI-in-CI leaks, and `wfx`-style reverted CI secret stealers. |
| **[mcpwatch](https://github.com/viehgroup/mcpwatch)** | **Runtime MCP firewall & anti-rug-pull proxy.** Blocks MCP tool-schema mutations (SHA-256 lockfile), live secret exfiltration (DLP), hidden prompt injections, and exposed local/LAN AI ports. |
| **[scriptwatch](https://github.com/viehgroup/scriptwatch)** | Hacked third-party scripts. Watches the scripts your website loads and warns when one is new, changes or starts skimming cards, as in the November 2026 Optimizely attack on Zoom, the BBC and 176 other sites. |
| **[nginxwatch](https://github.com/viehgroup/nginxwatch)** | Exploitable nginx. Checks the version, the configuration and your distribution's patches against every nginx.org advisory, including the November 2026 HTTP/2 remote code execution flaws. |
| **[ghostwatch](https://github.com/viehgroup/ghostwatch)** | Hidden instructions for AI. Finds text people can't see but AI reads (white-on-white, tiny fonts, invisible PDF layers) in documents, web pages and GitHub issues, and flags agent workflows a stranger could hijack. |
| **[bumpwatch](https://github.com/viehgroup/bumpwatch)** | Hijacked package updates. Compares each release with the one it replaces and flags new install scripts, startup hooks, hidden code and missing provenance, right on the Dependabot pull request. |
| **[extwatch](https://github.com/viehgroup/extwatch)** | Backdoored VS Code, Cursor and Windsurf extensions. Checks what extensions do, compares them with the official release, and hunts for leftovers. |
| **[agentscan](https://github.com/viehgroup/agentscan)** | Leaked keys, risky permissions and hidden instructions in AI agent configs for Claude Code, Cursor, Copilot, Windsurf, Gemini CLI and MCP. |
| **[slopwatch](https://github.com/viehgroup/slopwatch)** | Hallucinated and typosquatted packages. Blocks names an AI made up before `pip` or `npm` installs them. |

Try one in a minute:

```
pip install git+https://github.com/viehgroup/bumpwatch
bumpwatch inspect npm axios 1.14.1
```

## 🔍 Earlier projects

| Project | About |
|---|---|
| [Information-Gathering](https://github.com/viehgroup/Information-Gathering) | Reconnaissance toolkit for ethical hacking |
| [NetWatch](https://github.com/viehgroup/NetWatch) | Real-time network monitoring with email alerts |
| [The_Scripter](https://github.com/viehgroup/The_Scripter) | Automation scripts that make pentesting easier |
| [hybrid-encryption](https://github.com/viehgroup/hybrid-encryption) | File protection with hybrid encryption |

## 🌐 Connect

Website: [viehgroup.com](https://www.viehgroup.com)

Found a bug or have an idea? Open an issue on any repository. Contributions are welcome.

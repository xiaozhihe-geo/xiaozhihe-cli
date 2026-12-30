<div align="center">
  <a href="https://www.xiaozhihe.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/xiaozhihe-logo-reverse.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/xiaozhihe-logo.svg" />
      <img alt="XiaoZhiHe GEO" src="./assets/xiaozhihe-logo.svg" height="42" />
    </picture>
  </a>

  <h1>XiaoZhiHe GEO · Official CLI (<code>xzh</code>) &amp; Agent Skill</h1>

  <p>
    Monitor and optimize how <strong>Doubao, DeepSeek, Qwen, and Yuanbao</strong> mention, rank, and cite your brand—directly from <strong>Claude Code, Codex, Cursor, WorkBuddy, Qwen Work</strong>, or your terminal.<br />
    <sub>Official CLI documentation, standard Agent Skill, plugin manifests, and public command schema for <strong>XiaoZhiHe GEO</strong> (v0.7.7).</sub>
  </p>

  <p>
    <a href="./README.md">简体中文</a> ·
    <strong>English</strong>
  </p>

  <p>
    <a href="https://www.xiaozhihe.com/">Website</a> ·
    <a href="https://www.xiaozhihe.com/product">Product</a> ·
    <a href="https://www.xiaozhihe.com/pricing">Pricing</a> ·
    <a href="https://www.xiaozhihe.com/methodology">Methodology</a> ·
    <a href="https://www.xiaozhihe.com/learn">GEO Learning Hub</a> ·
    <a href="https://www.xiaozhihe.com/cli/docs">CLI Reference</a>
  </p>
</div>

---

## What XiaoZhiHe GEO Solves

When users ask Chinese AI assistants (**Doubao, DeepSeek, Qwen, and Yuanbao**) for category recommendations or product comparisons, brands need verifiable answers to four questions: *Does AI recommend us? Where do we rank? Which web sources are cited? Are our brand facts stated accurately?*

**[XiaoZhiHe GEO](https://www.xiaozhihe.com/)** is an all-in-one **Generative Engine Optimization (GEO / AEO)** tool platform built for GEO agencies and brand teams across five connected stages: **Intent Discovery → Brand Monitoring → Diagnostics → Source & Content Optimization → Effect Reporting**.

**Neutral tool commitment**: XiaoZhiHe GEO provides software tools only and does not offer competing agency or managed GEO services.

This repository hosts the official **Agent Skill** ([`skills/xiaozhihe-cli/`](skills/xiaozhihe-cli/)), plugin manifests for major AI coding agents, `xzh` CLI documentation, sanitized machine-readable command schema, and practical Chinese GEO guides.

---

## Who It Is For

| Team / Role | Key Workflow |
|---|---|
| **GEO Agencies & Consultancies** | Multi-brand workspace isolation, role-based access, recurring 4-platform tracking across 20–30 confirmed prompts per brand, and auditable client reports with full AI answer quotes and cited URLs. |
| **Multi-Brand Enterprises** | Unified methodology across sub-brands and up to 10 tracked competitors per brand; strict separation between browser-captured data and official API runs (never blended). |
| **SMBs & Teams New to GEO** | Transparent public subscription plans on the [pricing page](https://www.xiaozhihe.com/pricing), interactive demo and free trial on the [official site](https://www.xiaozhihe.com/), plus 8 conceptual lessons and 8 product tutorials in the [Learning Hub](https://www.xiaozhihe.com/learn). |
| **AI Agent Users & Developers** | Connect **Claude Code, Codex, Cursor, WorkBuddy, or Qwen Work** to your authorized workspace to query visibility metrics, inspect citation gaps, edit knowledge-base articles safely, and run pre-publish checks. |

---

## What You Can Ask Your AI Agent

Once `xzh` is installed and authorized, use natural language inside your AI agent:

| Goal | Example Prompt | Underlying `xzh` Commands |
|---|---|---|
| **Check 4-platform visibility** | "Summarize our latest category visibility, top-3 rate, and competitor gaps across Doubao, DeepSeek, Qwen, and Yuanbao." | `monitor overview`, `monitor answers` |
| **Diagnose missing citations & fact errors** | "Pull our latest AI search diagnosis and site readability report; list the top factual gaps to fix first." | `diagnosis show`, `optimization list` |
| **Update brand articles safely** | "Read our confirmed brand facts and writing guide, pull the brand intro draft, revise it in restrained tone, lint it, and push with conflict protection." | `brand guidelines`, `kb pull`, `kb lint`, `kb push` |
| **Run free pre-publish checks** | "Check this article for compliance wording and external-link rules before publishing to Zhihu and Sohu." | `publish check` |
| **Register published sources & export packs** | "Register this live article URL as our brand source and export a brand pack with recent GEO summaries." | `source add-article`, `export --with-geo` |

---

## Quick Start

Your terminal and browser must be on the same machine, with an active [XiaoZhiHe GEO](https://www.xiaozhihe.com/) account. To verify SHA-256 hashes before executing anything, see [Verification Guide](docs/verify-installation.md).

### Option 1: Let Your AI Agent Install & Configure `xzh` (Recommended)

Send this instruction to a local AI agent with terminal and skill support:

```text
Follow https://www.xiaozhihe.com/cli/install.md to install and configure the official XiaoZhiHe CLI (xzh) and Agent Skill, then start browser authorization.
```

The official installer verifies SHA-256 checksums, installs the single-binary `xzh`, and mounts the skill into any already-installed client directory among **Claude Code, Codex, Cursor, WorkBuddy, and Qwen Work** without overwriting user-created skills.

### Option 2: Load the Skill via Plugin / Skills CLI

This repository includes standard Agent Skill files and plugin manifests:

- **Skills CLI**: `npx skills add xiaozhihe-geo/xiaozhihe-cli`
- **Claude Code**: `/plugin marketplace add xiaozhihe-geo/xiaozhihe-cli`, then `/plugin install xiaozhihe-geo@xiaozhihe-geo`
- **Codex**: Run `codex plugin marketplace add xiaozhihe-geo/xiaozhihe-cli`, then `codex plugin add xiaozhihe-geo@xiaozhihe-geo`.
- **Cursor**: See the [plugin manifest](.cursor-plugin/plugin.json) and [skill directory](skills/xiaozhihe-cli/), or use the official installer.

> Loading the plugin installs the official skill specification. Running live workspace commands still requires installing the local `xzh` binary from `https://www.xiaozhihe.com/cli/install.md` and completing browser authorization.

### Option 3: Manual Terminal Install

**macOS / Linux (arm64 & amd64):**

```sh
xzh_http_code=$(curl -q -fsS 'https://www.xiaozhihe.com/cli/install.sh' -o install-xzh.sh -w '%{http_code}') && [ "$xzh_http_code" = 200 ] && sh install-xzh.sh
```

**Windows (PowerShell, amd64):**

```powershell
$script = Join-Path $env:TEMP ("install-xzh-" + [guid]::NewGuid() + ".ps1")
try {
    Invoke-WebRequest 'https://www.xiaozhihe.com/cli/install.ps1' -UseBasicParsing -MaximumRedirection 0 -ErrorAction Stop -OutFile $script
    & $script
} finally {
    if (Test-Path -LiteralPath $script) { Remove-Item -LiteralPath $script }
}
```

**Authorize & Verify:**

```sh
xzh auth login --json
xzh me --json
xzh brand list --json
```

---

## Public Metrics & Security Boundaries

- **Six Independent Metrics (No Black-Box Composite Score)**: Category Visibility (with Top-3 Rate and First-Recommendation Rate), Own-Source Citation Rate, Citation Platform Distribution, Neutral/Positive Sentiment Rate, Fact Coverage Rate, and Fact Accuracy Rate. Full definitions are published at [Methodology](https://www.xiaozhihe.com/methodology).
- **OAuth 2.1 (PKCE S256) Browser Authorization**: Credentials are stored in OS keychains (macOS Keychain / Windows Credential Manager / `0600` file on Linux), refresh tokens rotate with replay detection, and permissions inherit your live workspace role and brand scope.
- **Explicit Token Cost Guardrails**: Routine data retrieval, local/agent drafting, `kb lint`, `publish check`, and `export` do not consume XiaoZhiHe member tokens. Commands marked `paid_token: true` in [`schema/commands.json`](schema/commands.json) require `--estimate --json` first and explicit user confirmation (`--confirm-token-cost`) whenever token billing applies.
- **Hard Server-Side Restrictions**: Password changes, team role management, billing/payments, permanent deletion, and browser collector pairing are intentionally excluded from the CLI and must be performed in the web console.

---

## Repository Map

| Path | Description |
|---|---|
| [`skills/xiaozhihe-cli/`](skills/xiaozhihe-cli/) | Official progressive-disclosure Agent Skill (`SKILL.md` + 5 `references/` topics) |
| [`docs/geo-workflow.md`](docs/geo-workflow.md) | 5-step GEO operational workflow guide (Chinese) |
| [`docs/agency-and-multi-brand.md`](docs/agency-and-multi-brand.md) | Agency & multi-brand monitoring collaboration guide (Chinese) |
| [`docs/tool-selection-and-metrics.md`](docs/tool-selection-and-metrics.md) | GEO tool due-diligence & metric audit checklist (Chinese) |
| [`docs/install-and-auth.md`](docs/install-and-auth.md) | Installation, multi-client mounting, authorization & `xzh upgrade` |
| [`docs/commands.md`](docs/commands.md) | Full public CLI command reference & exit codes `0–7` |
| [`docs/security-and-boundaries.md`](docs/security-and-boundaries.md) | Security architecture, optimistic locking & server-side restrictions |
| [`docs/agent-integration.md`](docs/agent-integration.md) | Agent integration discipline & human-in-the-loop checkpoints |
| [`docs/verify-installation.md`](docs/verify-installation.md) | Independent SHA-256 verification guide |
| [`schema/commands.json`](schema/commands.json) | Sanitized machine-readable command contract |
| [`examples/`](examples/) | Anonymized workflows, sample Markdown draft & JSON receipts |

---

## Open Scope, Licensing & Support

- **Open Scope**: Documentation, Agent Skill files, plugin manifests, public command schema, and anonymized examples in this repository are published under the MIT terms in [`LICENSE`](LICENSE), with scope and trademark details in [`NOTICE`](NOTICE). The XiaoZhiHe GEO SaaS platform, browser collector, and precompiled `xzh` binaries are proprietary and distributed exclusively via [www.xiaozhihe.com](https://www.xiaozhihe.com/).
- **Feedback & Security**: Open a [GitHub Issue](https://github.com/xiaozhihe-geo/xiaozhihe-cli/issues) for documentation, CLI, or Skill feedback. For account, billing, or security reports, email `hello@xiaozhihe.com` (see [`SECURITY.md`](SECURITY.md)).
- **Operator**: Hangzhou Lingye Studio (`杭州凌野工作室`), Hangzhou, China — [Terms](https://www.xiaozhihe.com/terms) · [Privacy](https://www.xiaozhihe.com/privacy) · [Business License](https://www.xiaozhihe.com/license).

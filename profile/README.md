<div align="center">

<img src="https://raw.githubusercontent.com/Liteasy/.github/main/profile/assets/banner.svg" alt="Liteasy — Read what you came for. Then go deeper like a researcher." width="100%" />

<br/>

[![Website](https://img.shields.io/badge/Website-liteasyclaw.com-0B1B33?style=for-the-badge&logo=googlechrome&logoColor=white)](https://liteasyclaw.com)
[![Community](https://img.shields.io/badge/Community-Forum-1E5B8F?style=for-the-badge&logo=discourse&logoColor=white)](https://community.staging.liteasyclaw.com/)
[![License](https://img.shields.io/badge/License-MPL--2.0-2E8B57?style=for-the-badge)](https://github.com/Liteasy/liteasy-app/blob/main/LICENSE)

**先读懂你最想知道的，再像研究者一样深入探索。**

Liteasy 是一个 AI 原生的文献工作台：把**推荐、阅读、笔记与管理**放进同一个空间，
让新人研究者打开论文就能读，让每一步理解都能追溯到来源。

</div>

---

## What we are building

<table>
<tr>
<td width="33%" valign="top">

### 🧭 像导师一样推荐
帮你开阔视野、关注领域前沿。从引用关系、研究团队与合作网络出发，把一篇论文放回它所属的知识脉络里。

</td>
<td width="33%" valign="top">

### 📖 像慈母一样陪读
从你已经懂的地方讲起：保留排版的全文翻译、选中即问的「速问」、先看全貌再顺着好奇心追问的「薄读」，以及可组合、可检查的科研 Skills。

</td>
<td width="33%" valign="top">

### 🗂️ 像书童一样管理
把论文、批注、笔记、问题与研究成果收进同一个工作空间；每份成果都记录来源、材料覆盖范围与核验状态，并可继续交给外部科研智能体处理。

</td>
</tr>
</table>

## Repositories

| Repository | Visibility | Description |
| --- | --- | --- |
| [`liteasy-app`](https://github.com/Liteasy/liteasy-app) | Public · MPL-2.0 | **Open-source client workspace.** Liteasy Desktop (Tauri + React + TypeScript), Mobile (Android), the Connector browser extension, shared domain packages, the read-only Review MCP server and stable test fixtures. |
| `platform` | Private | **Closed-source cloud services.** Business API, identity and account lifecycle, Intuecho forum backend, operations console, marketing site, local development cloud and deployment infrastructure. |
| [`.github`](https://github.com/Liteasy/.github) | Public | Organization profile and community health files. |

## How the pieces fit together

```mermaid
flowchart LR
    subgraph Device["Your device · open source"]
        D["Liteasy Desktop<br/>Tauri · React · TypeScript"]
        M["Liteasy Mobile<br/>Android"]
        C["Connector<br/>Chrome / Edge extension"]
        R["Review MCP<br/>read-only snapshots"]
    end
    subgraph Cloud["Liteasy Cloud · closed source"]
        G["Gateway"]
        A["Business API"]
        I["Identity · Keycloak"]
        F["Intuecho forum"]
    end
    D -- "HTTPS · your session" --> G
    M -- "HTTPS · your session" --> G
    G --> A
    G --> I
    G --> F
    A --> DB[("PostgreSQL")]
    A --> S3[("Object storage")]
    F --> DB2[("Separate database")]
    C -. "explicit file export" .-> D
    R -. "user-shared snapshots" .-> D
```

- **Local-first.** The desktop app works without an account in an isolated local-only profile;
  your library stays on your device unless you choose to sign in and use cloud features.
- **Open client, open contracts.** Client code, shared domain packages and generated
  schemas live in the open. The open client reaches the cloud only through public HTTPS
  endpoints with the user's own session.
- **Traceable by design.** Sources, coverage and verification status are first-class
  objects in the workspace, not afterthoughts.

## Get involved

- 🐞 **Found a bug or have an idea?** Open an issue in
  [`liteasy-app`](https://github.com/Liteasy/liteasy-app/issues) or start a
  [discussion](https://github.com/Liteasy/liteasy-app/discussions).
- 🛠️ **Want to contribute?** Read
  [`CONTRIBUTING.md`](https://github.com/Liteasy/liteasy-app/blob/main/CONTRIBUTING.md) and
  [`AGENTS.md`](https://github.com/Liteasy/liteasy-app/blob/main/AGENTS.md) — they cover the
  architecture rules, local-only development workflow and verification gates.
- 🔐 **Security issue?** Please report it privately following
  [`SECURITY.md`](https://github.com/Liteasy/liteasy-app/blob/main/SECURITY.md).
- 💬 **Want to try Liteasy?** Visit [liteasyclaw.com](https://liteasyclaw.com) or join the
  [community forum](https://community.staging.liteasyclaw.com/).

## Maintainers

The organization admin team maintains the repositories and handles private reports:

- [@Hash012](https://github.com/Hash012)
- [@Exyeus](https://github.com/Exyeus)
- [@ycl-berserk](https://github.com/ycl-berserk)
- [@Marks-L](https://github.com/Marks-L)

## License and trademarks

Open-source client code is licensed under the
[Mozilla Public License 2.0](https://github.com/Liteasy/liteasy-app/blob/main/LICENSE).
The Liteasy name, logo and other brand assets are covered by the
[trademark policy](https://github.com/Liteasy/liteasy-app/blob/main/TRADEMARKS.md); forks
intended for public distribution should use a distinct name and icon.

<div align="center">
<br/>
<sub>Built with care by the Liteasy team and contributors.</sub>
</div>

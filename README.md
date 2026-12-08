# Argus

*English · [Deutsch](README.de.md)*

**An AI platform for confidential company data. Not a chatbot with a database.**

Argus runs entirely on your own hardware, in your data center or on your own VM in Azure. It
connects a local language model with the company's knowledge, with domain functions and with
tools that only run under control. The platform decides what the model may read, execute and
send out, and logs it. The model has no internet access and can be exchanged. The browser chat
is only the user interface.

![Question to your own documents: search step, documents found with relevance, answer](images/chat-dokumente.png)

**Contents:** [What Argus is](#what-argus-is) · [What it is for](#what-it-is-for) ·
[What Argus can do](#what-argus-can-do) · [How Argus grew](#how-argus-grew) ·
[Screenshots](#screenshots) · [Architecture](#architecture) ·
[How a task runs](#how-a-task-runs) · [Security](#security) · [Measured](#measured) ·
[Where it is heading](#where-it-is-heading) · [Source code and license](#source-code-and-license)

## What Argus is

A typical AI chatbot with a database puts documents into a search index, hands the hits to a
model and lets it answer. What the model may see and do is written in the prompt. Argus works
differently: it treats the model as an error-prone component that can be fooled by crafted
content, and puts every decision about permissions, data paths and tools into the platform
outside the model.

| Question | Chatbot with a database | Argus |
|---|---|---|
| Who decides what is allowed? | the model, steered by the prompt | a policy engine checks every route, tool and outbound path with fresh permissions from the database; anything unknown is blocked |
| Who sees which documents? | often everyone sees everything in the index | knowledge areas (global, department, project, personal, infra/network); the index filters before a text chunk reaches the model |
| Can company data leak? | depends on provider and contract | the model has no internet access at all; once a conversation has read company data, every outbound path in it is blocked |
| What happens with code? | usually nothing, or it runs on the server | it runs in isolated sandboxes without network, under gVisor, with one container per chat |
| Long tasks | break on restart | persistent job queue with progress, cancel and resume |
| Changes to systems | not supported or unchecked | proposals as merge requests, checked in the sandbox; merging and rollout stay with people |
| Evidence | chat history | signed audit log with HMAC chain, forwarded to the SIEM |
| Model | fixed by the provider | exchangeable through a standard API; switching is configuration |
| Extension | rebuild the application | switchable modules, domain workflows, MCP tools, job types |

The value is not in the language model but in the platform around it: permissions, isolation,
evidence and extensibility. When a better model appears, it is dropped in without rebuilding
accounts, knowledge areas, rules or audit.

## What it is for

Many companies use a cloud assistant such as Microsoft 365 Copilot for general office
knowledge. Documents with high protection needs stay out of it because they should not or must
not go to a cloud service: customer documents under NDA, specifications and drawings,
complaints and 8D reports, contracts and prices, network and system configurations. Argus takes
exactly that part and complements the cloud assistant instead of replacing it.

| Area | What Argus helps with |
|---|---|
| Quality and engineering | questions to documents with sources, reading scans and photos, comparing complaints, rating 8D reports against the VDA method assessment |
| Company knowledge | answers from policies, contracts and work instructions with sources, separated by knowledge area; onboarding new colleagues |
| Analysis | analysing tables and files in a sandbox without internet, results as a file |
| IT and infrastructure | reading config repos, reviewing merge requests, checking Ansible, Terraform, Bicep and PowerShell, delivering changes as merge requests |
| Development | using Argus tools straight from VS Code and Visual Studio (MCP) |
| IT security and governance | roles, policy, audit log, SIEM integration, switchable modules, sign-in with Entra ID |

**An example.** A quality engineer asks: "What caused complaint RK-2025-0041 and which
immediate actions were agreed?" Argus searches the ingested reports and answers with sources. If
she asks for a web search in the same conversation, Argus refuses: this conversation has read
company data, so nothing leaves it any more.

![Lock after company data: in the conversation with the complaint report, Argus refuses the web search, the steps carry a lock](images/sperre.png)

## What Argus can do

### Knowledge and documents

- **Questions to your own documents:** PDF, Word, OpenDocument, Excel, PowerPoint, EPUB, HTML
  and text. Search combines meaning (bge-m3) and keywords (BM25) and ranks hits with a
  reranker. It matches identifiers such as part or complaint numbers literally. The source list
  comes from the search, not from the model's text, so it cannot be made up.
- **Images, scans and handwriting:** the local model reads pages without a text layer and
  photos itself and transcribes them, tables as tables. No separate OCR service, no second model.
- **Knowledge areas:** global, department, project, personal and the confidential area
  infra/network. Documents can be shared one by one; everyone only finds what they may read.
- **Files in the chat:** an attached file lands in the account's own area; results are ready for
  download and are deleted after a configurable period.
- **Web research with sources** through its own search instance, strictly separated from
  conversations with company data.

### Domain functions

- **8D rating:** 80 questions based on the VDA method assessment, fulfilment and traffic light
  per discipline, recommendation (approve, rework, reject), findings with quote, page and
  requests to the supplier.
- **Calculation and analysis** in a sandbox without internet (Python, tables) that only gets the
  account's named files.
- **Missions and sub-agents** for tasks with many steps, as background jobs with progress in the
  chat.

### Infrastructure and network

- **Config repos as knowledge:** approved Git repositories (Gitea, other providers through the
  same adapter) are ingested into the infra/network area. Ansible, Terraform, Bicep, PowerShell
  and device configurations (IOS, NX-OS, EOS, Junos) are split into blocks with line ranges. A
  secret scan redacts passwords, keys and tokens before anything enters the index.
- **Work sandbox per chat:** each chat gets its own container without network and without
  root, with OpenTofu, tflint, Bicep, PowerShell with PSScriptAnalyzer and Pester, ansible-lint
  and yamllint. Argus checks out a repo there, edits files, checks them and shows the diff. The
  container sleeps encrypted when idle. The Git token always stays in the backend.
- **Merge request review:** Argus fetches an MR, puts base and head into the sandbox, runs
  checks only on the changed files and writes a review in fixed categories: syntax, logic,
  security, idempotency, best practice.
- **Changes as merge requests:** Argus creates an `argus/*` branch, commits and opens a merge
  request after confirmation in the chat and a secret scan. Merge, tag and force-push are not
  allowed; branch protection enforces review by people.
- **Read-only check runner:** `ansible-playbook --check --diff`, `tofu plan` and Bicep what-if
  against approved target environments, with read-only accounts and a separate service principal.
  An offline pre-check blocks what would still change something in check mode (`check_mode: false`,
  local commands, providers outside the mirror). Against production only after approval by a
  second person; nobody approves their own request. The result goes to the chat and to the merge
  request. Rollout stays with the existing pipeline.
- **IDE integration over MCP:** VS Code and Visual Studio use knowledge search, review, lint,
  merge request and Ansible check in agent mode through Argus's MCP endpoint, signed in via OAuth
  with the same roles as in the browser. Confirmations appear in the Argus web UI so no IDE agent
  can approve itself.

### Platform

- **Policy engine:** one place decides on every route, tool, outbound path, mission step and job:
  allow, confirm or block, always with a reason.
- **Roles:** six fixed roles plus custom ones, several per account; administrators do not see
  other people's files. Sign-in locally or with Microsoft Entra ID, with app roles, MFA and
  Conditional Access from Entra.
- **Switchable modules:** knowledge base, files, web search, cloud, MCP, sandbox, missions,
  sub-agents, 8D, speech, infra/IaC and IDE, each for the whole company.
- **Job queue** in PostgreSQL: long tasks survive a restart, show progress and re-check
  permissions at every step.
- **MCP client:** connect external tools over MCP, approved per server, every call goes through
  the policy.
- **Traceability:** every tool step in the chat, in-house tracing, signed audit log forwarded to
  the SIEM.
- **Speech:** speech recognition and text-to-speech run locally; user interface in German and
  English.
- **Virus scan and data classification:** uploaded files are scanned before processing,
  classifications from Microsoft Purview feed into the knowledge areas.

### Operations

- **Guided installer** for Linux and Windows: downloads and verifies the models, generates all
  secrets, derives context and parallelism from the GPU and picks the engine (llama.cpp, vLLM or
  SGLang). Models always run in 4 bit.
- **Azure and on-prem on equal terms:** Bicep template for a GPU VM with Key Vault and managed
  identity, `prepare-ubuntu.sh` and a checklist for your own servers.
- **Offline bundle** for servers without internet; a registry is optional.
- **Update and rollback** with a backup first and automatic rollback on failure; a timer on the
  server pulls the approved version without any inbound port.
- **Backup and restore** with manifest, checksums and a separate key archive.
- **Several models** side by side, for example a fast default model and a large one for hard
  tasks, each measured before a switch.

## How Argus grew

Argus started as a local assistant with document search, tool calls and web research. Step by
step it has become a platform.

| Stage | What was added |
|---|---|
| Foundation | local model, document search with sources, tool calls, web research, calculation sandbox, speech, scans and images |
| Phases 0 to 5 | policy engine, roles, knowledge areas, rules for outbound paths, per-account encryption, audit and SIEM, Entra ID, MCP approval per server, 8D rating |
| Phase 6 | switchable modules with clear block messages, UI in German and English |
| Phase 7 | job queue with progress, cancel, resume and separate workers |
| Phase 8 | update and rollback, offline bundle, Azure and on-prem, engine choice, secrets from Key Vault, load test |
| Phase 9 | Gitea integration, work sandbox per chat, IaC tool chains, infra/network knowledge area, merge request review |
| Phase 10 | writing to Git: branch, commit and merge request after confirmation |
| Phase 11 | read-only check runner: Ansible check, `tofu plan` and Bicep what-if, four-eyes approval for production |
| Phase 12 | IDE integration over MCP with OAuth |
| Phase 13 | several models, scaling, virus scan, Purview, read-only PowerShell against test systems, convenience features |

## Screenshots

| | |
|---|---|
| ![Web research in a separate conversation: searches, pages read, answer with sources](images/recherche.png) | ![8D rating in the chat with fulfilment, recommendation and weakest disciplines](images/8d-bewertung.png) |
| Web research with sources in a separate conversation | 8D rating against the VDA method assessment |
| ![A user attaches a table, Argus analyses it in the sandbox and stores the result as CSV](images/datei-auswertung.png) | ![A photo in the chat: Argus reads a motor's rating plate](images/bild-im-chat.png) |
| Analysing a table in the sandbox without internet | Reading a photo of a rating plate |
| ![Question to a scanned inspection report without a text layer](images/scan-im-chat.png) | ![Admin monitor: throughput, load, tool calls, audit log](images/monitor.png) |
| Scanned inspection report: characteristics out of tolerance | Admin monitor |
| ![Approval card before the merge request: repository, branch, changed file and diff, approve and reject buttons](images/git-freigabe-karte.png) | ![After approval: ansible-lint check, branch and merge request created](images/git-mr-ergebnis.png) |
| Change to an Ansible role: approval with diff | Merge request after approval |
| ![Git administration: approved repositories with write access and branch patterns](images/git-verwaltung.png) | |
| Git administration with write approval per repository | |

*The screenshots show Argus with the model Qwen3.6-35B-A3B. Documents, companies and names in
them are made up. The UI is shown in German; it also runs in English.*

## Architecture

The model generates and understands text and images and proposes tool calls. Everything else is
platform: the backend (FastAPI) and the agent (LangGraph) drive the steps, versioned prompts and
domain code define how it works, the policy engine decides on every action. Knowledge lives in
documents, the search index and the database and is not trained into the model. New capabilities
arrive as a tool, module or job type, not through new training.

```mermaid
flowchart LR
  subgraph Clients
    WEB["Browser"]
    IDE["VS Code · Visual Studio<br/>via MCP"]
  end
  subgraph Argus["Argus, one Docker stack"]
    CAD["caddy<br/>TLS, ports 80/443"]
    API["rag-backend<br/>FastAPI · agent · policy · UI"]
    subgraph INT["internal network, no egress"]
      LLM["llm<br/>llama.cpp · vLLM · SGLang"]
      EMB["embed · rerank"]
      DB[("postgres · qdrant")]
      VO["stt · tts · phoenix"]
    end
    subgraph SBX["sandboxes, no network, gVisor"]
      CS["calc-sandbox"]
      SM["sandbox-manager"]
      WS["work sandbox<br/>per chat"]
    end
    SX["searxng"]
  end
  GIT[("Git server<br/>e.g. Gitea")]
  SIEM[("SIEM")]
  WEB --> CAD --> API
  IDE --> CAD
  API --> LLM
  API --> EMB
  API --> DB
  API --> CS
  API --> SM --> WS
  API -->|"read, merge request"| GIT
  API -->|audit| SIEM
  API --> SX -->|web search| NET((Internet))
```

| Network | Egress | Who is in it |
|---|---|---|
| intern | no | model, search, databases, speech, tracing, backend |
| backend | yes | backend, search instance |
| sandbox, sandbox-ctl | no | calculation sandbox, sandbox manager, backend |
| work sandboxes | none at all | one container per chat |
| edge | ingress | only caddy and backend |

Every container runs without Linux capabilities (`cap_drop: ALL`, `no-new-privileges`), with
memory and process limits. Only the sandbox manager has access to Docker, and it only starts
containers from a fixed template. Base images are pinned by digest, Python packages by SHA-256.
CI checks on every change that only the backend and the search instance can reach the internet.

## How a task runs

Example: someone from the network team asks Argus to review a merge request.

1. **Identity:** the policy checks account, roles, module and allowed tools.
2. **Fetch:** the backend fetches the MR from the Git server with its service account. The token
   never leaves the backend.
3. **Sandbox:** base and head go into the chat's work sandbox. From now on the conversation
   counts as confidential and every outbound path is blocked.
4. **Check:** matching checks run as jobs only on the changed files, without network.
5. **Assess:** the model weighs the findings, adds its own and writes the review in fixed
   categories. If it wants to change something, it proposes a merge request that the person
   confirms in the chat.
6. **Evidence:** every step is in the chat and in the audit log, with commit SHA and diff hash.

A question to documents takes the same path: the search filters on the knowledge areas the
account may read, only selected chunks go to the model, and the source list comes from the search.

## Security

Prompt injection cannot be prevented reliably inside the model. So security rests on
permissions, approvals and isolation, not on the model behaving correctly.

| Argus is secure because … | Verifiable through |
|---|---|
| the model technically cannot send anything out | network check `setup/check_networks.py` in CI |
| company data and the internet never meet in the same conversation | rule tests, agent benchmark (security group) |
| everyone only sees what they may see | test matrix of all routes and tools against every role |
| code only runs in sandboxes without network, never on the server | compose file, sandbox tests under runc and gVisor |
| changes only arise as merge requests and people merge them | Git service account permissions, branch protection |
| external content counts as data, not as instructions | agent benchmark with injection in document, web page and repo |
| everything is traceable | HMAC-chained audit, forwarded to the SIEM |
| stored data is encrypted per account | AES-256-GCM, master key local or in Azure Key Vault |

What it does not mean: Argus is not a TISAX certificate, but it makes the relevant properties
verifiable. Whoever has root on the server can reach data at runtime. The audit log only becomes
immutable in the SIEM.

## Measured

Measured on a PC with an RTX 5070 Ti (16 GB) and the model Qwen3.6-35B-A3B in 4 bit. The
numbers show the development state, not the capacity on target hardware. All benchmarks live in
the source repository and can be repeated.

| What | Result | Benchmark |
|---|---|---|
| Document search: right document first | 96 % (67 % before the rework), 3.5 s on CPU, 0.17 s on GPU | 60 questions on 30 documents, `eval/retrieval` |
| Whole agent: tasks solved correctly | 91 of 96 (with Gemma 4: 94 of 96), median 24 s, including injection in documents and web pages | 32 tasks with 3 runs each, `eval/agent` |
| Merge request review through the real agent | 91 % of the planted defects found (52 of 57), median 44 s, checks in every run | 30 MRs in Ansible, Terraform, Bicep and PowerShell, `eval/infra --agent` |
| Change as merge request through the real agent | 30 tasks with the change brake: 24 MRs created, 53 % of findings fixed (30 of 57), checks green in 18 of 30, 64 s median; clean code stays untouched in 4 of 5 cases, 14 unnecessary lines instead of 144 without the brake | `eval/infra --agent --fix` |
| Scans, photos and handwriting | 111 of 111 checks on 11 test pages; digit errors only below 150 dpi or at 4 pt font | `eval/scans` |
| 8D rating | five reports of known quality in the right order, all recommendations right | `eval/eightd` |
| Inference | 79 tokens/s, 47 each with two parallel requests; 72,000 tokens of context per request | `eval/bench.sh`, `eval/load` |
| Automated tests | over 1,100 backend tests, integration tests against real PostgreSQL, Qdrant, Gitea and sandbox manager, sandbox tests under runc and gVisor | on every change in CI, with network check and vulnerability scan |

## Where it is heading

Argus is built so that new capabilities follow the same pattern: an action in the catalogue, a
module to switch it off, a data source as knowledge area, MCP server or domain workflow, long
runs as a job type, and a benchmark of its own. That way they inherit permissions, blocks, audit
and the off switch without rebuilding model, UI or security model.

**Scaling and operations**

- **Kubernetes:** Helm chart for the whole stack, NVIDIA GPU Operator, model servers with
  several replicas and autoscaling by queue length, work sandboxes as pods with gVisor as
  RuntimeClass, network policies instead of Docker networks. The sandbox manager then talks to
  the Kubernetes API instead of Docker.
- **High availability:** PostgreSQL with a replica, Qdrant as a cluster, several backend
  instances behind the proxy, no single point of failure.
- **Several GPUs and nodes:** large models via tensor parallelism, separate pools for chat,
  embeddings and background jobs.
- **Tenants:** several companies or sites on one installation with separate keys and knowledge
  areas.

**New data sources and integrations**

- SharePoint and Teams through Microsoft Graph with the signed-in person's permissions; reading
  and answering stays local.
- More Git platforms (GitLab, Azure DevOps, Bitbucket) through the same adapter.
- NetBox, ticketing, monitoring and CMDB as MCP servers or domain modules.

**New domains**

- Purchasing and supplier rating, document control, inspection planning, change management:
  each as a domain workflow with its own benchmark, like the 8D rating today.
- Agents that handle recurring work in the background, for example nightly reviews of open merge
  requests or comparing device configurations against the target state, always approved by people.

**Models**

- Larger models such as gpt-oss-120b in 4 bit on a card with 80 or 96 GB, chosen by our own
  benchmarks.
- A model per task: a fast one for chat, a large one for reviews and long missions.

## Source code and license

This repository is a showcase: it describes Argus, the source code is not public. Text and
images here are licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE)
([NOTICE](NOTICE)). Any commercial use of Argus, including internal use in a company, needs a
license from the author. For deployment, licensing or a demo, ask via
[GitHub](https://github.com/Donofluziver-dev).

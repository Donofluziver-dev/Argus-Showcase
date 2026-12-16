# Argus

*English · [Deutsch](README.de.md)*

**An AI platform for IT infrastructure and company knowledge. Not a chatbot with a database.**

Argus runs on your own servers, in your data center or on your own VM in Azure. It connects a
language model with the company's knowledge, with its config repositories and servers, and with
tools that only run under control. The platform decides what the model may read, execute and
send out, and logs it. The company decides which model answers: Claude by Anthropic through the
API or a local model where nothing leaves the building. The browser chat is only the user
interface.

![Merge request card with the change and the real result of the check run against the lab servers](images/pruef-mr-karte.png)

**Contents:** [What Argus is](#what-argus-is) · [What it is for](#what-it-is-for) ·
[What Argus can do](#what-argus-can-do) · [Example: Git](#example-argus-fixes-a-network-configuration) · [Example: check run](#example-argus-checks-a-change-against-real-servers-before-it-takes-effect) ·
[Example: IDE](#example-developers-use-argus-from-their-coding-assistant) ·
[Example: Windows, Proxmox, NetBox](#example-argus-looks-at-windows-servers-proxmox-and-netbox) ·
[Example: roles and virus scan](#example-roles-virus-scan-and-sensitivity-labels) · [Which model](#which-model) · [How Argus grew](#how-argus-grew) ·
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
| Can company data leak? | depends on provider and contract | the model only gets the chunks the person may read, and passwords from repositories are redacted beforehand; once a conversation has read company data, every path to the internet in it is blocked; with a local model nothing leaves the building |
| What happens with code? | usually nothing, or it runs on the server | it runs in isolated sandboxes without network, under gVisor, with one container per chat |
| Long tasks | break on restart | persistent job queue with progress, cancel and resume |
| Changes to systems | not supported or unchecked | proposals as merge requests, checked in the sandbox; merging and rollout stay with people |
| Evidence | chat history | signed audit log with HMAC chain, forwarded to the SIEM |
| Model | fixed by the provider | Claude through the API or local; switching is a setting, and everyone picks in the chat from the models their role may use |
| Cost | flat per seat or unclear | usage per day, account and model visible, daily limit per role |
| Extension | rebuild the application | switchable modules, domain workflows, MCP tools, job types |

The value is not in the language model but in the platform around it: permissions, isolation,
evidence and extensibility. When a better model appears, it is dropped in without rebuilding
accounts, knowledge areas, rules or audit.

## What it is for

Argus is built for IT teams that run servers, networks and cloud resources: infrastructure,
network, security, workplace and automation. A general assistant such as Microsoft 365 Copilot
knows neither the company's config repositories nor its servers and may not check anything
there. Argus knows both, works inside the usual flow of Git and merge requests, and never changes
running systems itself.

| Area | What Argus helps with |
|---|---|
| Infrastructure and network | reading config repos, reviewing merge requests, checking Ansible, Terraform, Bicep and PowerShell, delivering changes as merge requests, check runs against real servers |
| Operations knowledge | answers from runbooks, operations manuals, policies and vendor documentation with sources, separated by knowledge area; onboarding new colleagues |
| Development and automation | using Argus tools straight from VS Code and the terminal (MCP), checking and testing scripts in the sandbox |
| Analysis | analysing tables, logs and exports in a sandbox without internet, results as a file |
| IT security and governance | roles, policy, audit log, SIEM integration, switchable modules, sign-in with Entra ID, cost limited per role |

**An example.** A colleague asks about the cause and immediate actions in an internal report.
Argus searches the ingested documents and answers with sources. If she asks for a web search in
the same conversation, Argus refuses: this conversation has read company data, so nothing from
it goes to the internet any more.

![Lock after company data: in the conversation with an internal report, Argus refuses the web search, the steps carry a lock](images/sperre.png)

## What Argus can do

### Knowledge and documents

- **Questions to your own documents:** PDF, Word, OpenDocument, Excel, PowerPoint, EPUB, HTML
  and text. Search combines meaning (bge-m3) and keywords (BM25) and ranks hits with a
  reranker. It matches identifiers such as host names, ticket or serial numbers literally. The source list
  comes from the search, not from the model's text, so it cannot be made up.
- **Images, scans and handwriting:** the language model reads pages without a text layer,
  photos and screenshots itself and transcribes them, tables as tables. No separate OCR service.
- **Knowledge areas:** global, department, project, personal and the confidential area
  infra/network. Documents can be shared one by one; everyone only finds what they may read.
- **Files in the chat:** an attached file lands in the account's own area; results are ready for
  download and are deleted after a configurable period.
- **Web research with sources** through its own search instance, strictly separated from
  conversations with company data.

### Analysis and longer tasks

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
  root, with OpenTofu, tflint, Bicep, PowerShell with PSScriptAnalyzer and Pester, ansible-lint,
  yamllint and Python checks with tests. Argus checks out a repo there, edits files, checks and
  tests them and shows the diff. The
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
- **IDE integration over MCP:** Codex and Claude Code, in VS Code or in the terminal, use
  knowledge search, questions with sources, review, file checks, merge requests and check runs
  through Argus's MCP endpoint, signed in via OAuth with the same roles as in the browser.
  Confirmations appear in the Argus web UI so no IDE agent can approve itself. Optionally the
  assistant works through Argus with the company's model.
- **Reading Proxmox:** Argus answers questions about the cluster, virtual machines, containers,
  storage, backups and recent tasks, for example "Which VMs have no backup?". It uses a
  read-only token and does not send it if the server's certificate does not match.
- **Reading NetBox:** devices, virtual machines, IP addresses, networks and VLANs from the
  network documentation, as a source for answers in the chat. Argus cannot change anything in
  NetBox.
- **Check runs with NetBox and Proxmox:** for Ansible check runs you pick site, role or tag from
  NetBox instead of an inventory file; whoever approves sees the full host list. `tofu plan`
  calculates against Proxmox what would change, without changing anything. Changes still go only
  through code in the repository and a merge request.
- **Windows servers over PowerShell, read-only:** services, updates, volumes, network, firewall,
  event log and local accounts through a JEA endpoint that only offers read commands. Argus only
  sends commands from a fixed list, never script text, and a second person approves every
  query.

### Platform

- **Policy engine:** one place decides on every route, tool, outbound path, mission step and job:
  allow, confirm or block, always with a reason.
- **Roles:** eight fixed roles plus custom ones, several per account; administrators do not see
  other people's files. Sign-in locally or with Microsoft Entra ID, with app roles, MFA and
  Conditional Access from Entra.
- **Model choice per conversation:** everyone picks in the chat from the models their role may
  use, for example Claude Sonnet for everyday work and Claude Opus for hard tasks. The platform
  checks the permission on every call, not just in the UI.
- **Cost control:** Argus counts calls, tokens and cost per day, account and model, without
  storing content. A daily limit per role caps spending; once it is reached, Argus says so
  clearly instead of silently switching to another model. The monitor shows today's usage and
  the last seven days.
- **Virus scan:** ClamAV checks uploads, images, documents before indexing and archives from
  repositories, without internet. If the scanner is down, files are rejected.
- **Sensitivity labels from Microsoft Purview:** Argus reads the label from Office and PDF files
  and classifies the conversation accordingly, without a connection to Microsoft. A
  conversation's classification survives a restart.
- **Switchable modules:** knowledge base, files, web search, cloud, MCP, sandbox, missions,
  sub-agents, infra/IaC and IDE, each for the whole company.
- **Job queue** in PostgreSQL: long tasks survive a restart, show progress and re-check
  permissions at every step.
- **MCP client:** connect external tools over MCP, approved per server, every call goes through
  the policy.
- **Traceability:** every tool step in the chat, in-house tracing, signed audit log forwarded to
  the SIEM.
- **Bilingual:** user interface and messages in German and English.

### Operations

- **Guided installer** for Linux and Windows: downloads and verifies the models, generates all
  secrets, derives context and parallelism from the GPU and picks the engine (llama.cpp, vLLM or
  SGLang). Local models always run in 4 bit.
- **Two operating modes:** the installer asks whether Claude through the API or a local model
  answers. With Claude only, the server needs no GPU and downloads no language model, for
  example a VM on Proxmox. The API key lives in Azure Key Vault or as a secret on the server, never in the
  chat and never with the model.
- **Azure and on-prem on equal terms:** Bicep template for a GPU VM with Key Vault and managed
  identity, `prepare-ubuntu.sh` and a checklist for your own servers.
- **Offline bundle** for servers without internet; a registry is optional.
- **Update and rollback** with a backup first and automatic rollback on failure; a timer on the
  server pulls the approved version without any inbound port.
- **Backup and restore** with manifest, checksums and a separate key archive.
- **Several models** side by side, each measured before a switch (see
  [Which model](#which-model)).
- **Several instances per model** with failover, including a second one on the CPU. If one
  fails, another continues the answer, even mid-sentence.

## Example: Argus fixes a network configuration

Many companies keep the configuration of their servers, switches and cloud resources as text
files in **Git**, a version history for files. Every change is recorded with author and reason.
Before a change becomes effective, it is proposed as a **merge request**: a colleague looks at
it, approves it, and only then does an automated pipeline roll it out. This "four-eyes"
principle is what keeps a typo from taking down the network.

Argus works inside exactly this process. It can find and fix errors, but it can never roll out
anything itself. The example below shows a real run with a demo repository.

**1. The request.** An administrator writes in the chat: *"In the SNMP role of our network
repository, passwords end up in the log and certificate checking is switched off. Fix both,
check it and propose the change as a merge request."*

**2. Argus works in a sealed copy.** Argus copies the repository into a sandbox that belongs to
this chat only: a container without network access and without administrator rights. There it
reads the files, makes the change and runs the same check tools a person would use (here
`ansible-lint`). Nothing leaves the sandbox at this point, and the real systems are not touched.

**3. A person approves.** Before anything is written to Git, Argus shows an approval card with
exactly what will change: repository, new branch, changed file and the line-by-line difference
(red = removed, green = added). A secret scan has already checked that no password is in the
change. Only the button *Approve* lets it continue.

![Approval card before the merge request: repository, branch, changed file and diff, approve and reject buttons](images/git-freigabe-karte.png)

*The approval card: one line added (`no_log: true` hides the passwords), one line removed
(`validate_certs: false` switched certificate checking off). The yellow warning says the service
account could merge into `main` itself, so the administrator should tighten that in Git.*

**4. Argus creates the merge request and explains it.** After approval Argus creates its own
branch (always named `argus/...`), commits the change and opens the merge request. In the chat it
explains what it changed, which check findings were already there before and links the merge
request. Each step is listed with its duration.

![After approval: ansible-lint check, branch and merge request created](images/git-mr-ergebnis.png)

**5. People decide.** A colleague reviews the merge request in Git as usual and merges it. The
company's existing pipeline rolls it out. Argus is not allowed to merge, tag, force-push or touch
protected branches; these rules are enforced by the platform, not by the model's good behaviour.

**Who may do what** is set by an administrator per repository: whether Argus may write at all,
which branch names it may create and which branches are protected.

![Git administration: approved repositories with write access and branch patterns](images/git-verwaltung.png)

**Why this matters for a company**

- **No risk to running systems:** Argus never changes a server, a switch or a cloud resource
  directly. It only proposes, people decide.
- **Fully traceable:** every proposal is a normal merge request in Git, every action in Argus is
  in the signed audit log.
- **Saves expert time:** finding the problem, fixing it, running the checks and writing the
  description is done in about a minute; the expert only reviews.
- **Measured, not promised:** in a test with 30 deliberately broken changes Argus corrected 30 of
  57 defects entirely on its own and left defect-free code untouched in 4 of 5 cases. What it does
  not fix itself, the review finds in 96 % of cases and reports to the expert
  (see [Measured](#measured)).

## Example: Argus checks a change against real servers before it takes effect

A change can look right in the file and still do something unexpected on the server. That is
what the **check run** is for: Argus asks the real servers what the change *would* change there,
without changing anything. For Ansible that is check mode, for OpenTofu `plan`, for Azure
what-if. The example below is a real run against test servers: one time server is to be
replaced by a new one.

**1. Administration decides where Argus may look.** For each environment an administrator enters
which repository, which network, which credentials (read-only) and whether it is a test area
(lab) or production. Nothing else is reachable for Argus, also technically: the check
containers run in their own networks that lead only to these servers.

![Target environments in the admin panel: a lab and a production site with repository, network and access type](images/pruef-ziele.png)

**2. Check run in the lab.** The developer asks in the chat: *"Replace time server ntp2 with ntp3
and check it against the lab."* Argus changes the file in its sealed copy, checks offline that
the run really only reads, and shows a card with the change. Only after *Approve* does it ask the
lab servers.

![Confirmation card for the check run against the lab: target, playbook, pre-check passed and the change](images/pruef-lab-karte.png)

**3. The result is on the merge request.** Both lab servers report: this line would change,
nothing else, no errors. When Argus then proposes the merge request, it writes this result onto
the card itself. It comes from the check run, not from the language model's summary, so a failed
run cannot appear as a success.

![Merge request card with the change and the real check run result: 2 hosts, 2 with changes, 0 errors](images/pruef-mr-karte.png)

**4. Production only with a second person.** For the check run against the production servers
Argus shows the same card, noting that a second person has to agree. The request appears under
*Approvals*. Anyone with that permission may approve it, except the person who asked. The
approval expires after 24 hours.

![Check run against production: card noting the approval by a second person](images/pruef-prod-karte.png)

![Approvals page: open request with approve and reject, below the last decision with its result](images/pruef-freigabe.png)

**5. The result goes to the colleagues who decide.** On request Argus posts the result of the
production check run as a comment on the merge request, again only after confirmation. Whoever
reviews the merge request sees in black and white what the change will do on the real servers.
Rolling out is still done by the existing pipeline, not by Argus.

![Confirmation card for the merge request comment with the production check run result](images/pruef-kommentar.png)

**What this brings**

- **Find surprises before rollout:** you see per server what would change before it changes.
- **No access to change anything:** Argus only uses read-only accounts. An offline pre-check stops
  anything that could still change something in check mode.
- **Four eyes for production:** nobody approves their own request, and every step is in the
  audit log.

## Example: developers use Argus from their coding assistant

Many developers write code together with an AI assistant such as Codex or Claude Code, in VS Code
or in the terminal. On their own these assistants know nothing about the company: not its
documents, not its repositories, not its servers. Argus connects them, but only to what the person
is allowed to see, and anything that changes something is approved in Argus by a human.

**1. Sign in once.** The assistant asks for access. The browser opens a page from Argus that
shows exactly which tool asks, for which account and for what: read, propose changes, request
check runs. Only after *Allow* is the connection there. Each person can disconnect it at any time.

![Consent page: an IDE asks for access to an Argus account and lists the requested permissions](images/ide-zustimmung.png)

**2. The assistant gets twelve Argus tools.** In VS Code Argus shows up as a connected server: search
the knowledge base, ask with sources, list repositories, review a merge request, check files,
propose a change, request a check run. Read-only tools are marked as such.

![Claude Code in VS Code: Argus connected with twelve tools](images/ide-vscode-werkzeuge.png)

**3. Asking and checking.** The developer asks in the editor, for example *"When is the maintenance
window in the lab?"* or *"Check my playbook change"*. Argus answers from the knowledge base with
sources and runs the checks in its sealed sandbox, with the same permissions as in the browser.
Repositories and documents above the classification *internal* stay hidden, because these
assistants run on cloud models.

**4. Changes only with approval in the browser.** When the assistant proposes a merge request, a
comment or a check run, nothing happens yet. The request appears in the Argus bell; only
*Approve* there starts it. The assistant cannot approve its own request, and for production a
second person still has to agree.

![The bell shows two open approvals from the IDE next to the IDE chat](images/ide-glocke.png)

**5. Optional: the Argus model.** Instead of a cloud account per person the assistant can also
work through Argus. Claude Code then uses the company's Claude account or the local model, Codex
the local model. Permissions, daily limit and logging apply as in the chat; with the local model
the conversation with the assistant stays inside the company too.

**What this brings**

- **Company knowledge in the editor:** answers with sources from the company's own documents,
  right where the code is written.
- **Same rules as in the browser:** same account, same roles, same limits; every call is in the
  audit log.
- **People decide:** changes only happen after a click in Argus, never by the assistant alone.

## Example: Argus looks at Windows servers, Proxmox and NetBox

Many questions in operations do not come from Git but from running systems: is the service still
running? Which virtual machines have no backup? Which IP address is free? Argus queries these
systems itself, always read-only. Queries against production servers are approved by a second
person.

**1. Windows servers, read-only.** An administrator reports problems on a SQL server and asks
Argus to take a look. Argus proposes three fixed read commands: services, volumes and event log.
It never sends free-form scripts. On the server a JEA endpoint only allows read commands anyway.
If it offers more, Argus refuses the query.

![Confirmation card: target, server, JEA endpoint and the three read commands, note about approval by a second person](images/ps-karte.png)

**2. A second person approves.** The request appears under *Approvals*. Only someone with the
infra expert role may approve it, never the person who asked.

![Approvals page: open Windows query with approve and reject, earlier decisions below](images/ps-freigabe.png)

**3. Argus assesses the result.** The result arrives in the chat as tables. Asked for it, Argus
sums up what is broken and what is urgent: the SQL Server Agent crashed this morning, and the
data volume is 95 % full.

![Summary in the chat: SQL Server Agent stopped, data volume almost full, next steps](images/ps-auswertung.png)

**4. Asking Proxmox and NetBox.** The same person asks about the Proxmox cluster and gets the
load per node, the VMs without a backup and last night's failed run. From NetBox Argus names
network, VLAN and free addresses for a new web server. It cannot change anything in either
system.

| | |
|---|---|
| ![Answer about the Proxmox cluster: table with CPU and RAM per node, VMs without backup, failed backup](images/proxmox-cluster.png) | ![Answer from NetBox: network and VLAN of the web servers and three free addresses](images/netbox-adresse.png) |
| Proxmox: load and backups | NetBox: network, VLAN and free addresses |

**5. Check runs with hosts from NetBox and a plan against Proxmox.** For an Ansible check run
Argus takes the servers from NetBox, here all Linux servers at the Hamburg site. Whoever approves
sees the full list. With OpenTofu Argus calculates against Proxmox what a plan would create,
change or delete, without doing anything.

| | |
|---|---|
| ![Confirmation card of the Ansible check run with inventory from NetBox by site and role](images/ansible-netbox-karte.png) | ![Result of the check run: per server, which lines would change](images/ansible-netbox-ergebnis.png) |
| Ansible check run, hosts from NetBox | What would change on the servers |
| ![Result of tofu plan against Proxmox: one new VM, nothing changed, nothing deleted](images/tofu-plan-ergebnis.png) | |
| `tofu plan` against Proxmox: one new VM | |

*Windows server, Proxmox and NetBox in these screenshots are replicas with made-up data. Real are
Argus itself, the approvals, the Ansible check run against two Linux servers, the `tofu plan` and
the answers of the local model Qwen 4.*

**What this brings**

- **Answers from the real state:** not from outdated documentation, but from what servers,
  cluster and NetBox report right now.
- **No risk for running systems:** read-only accounts and fixed commands, production only with a
  second person.
- **One place for everything:** Windows, Proxmox, NetBox, Git and documents in one conversation,
  with the same roles and the same audit.

## Example: roles, virus scan and sensitivity labels

**Roles and permissions.** What a person may do in Argus is defined by their roles, permission by
permission: which model, which knowledge areas, whether they may request or approve check runs.
Eight roles come ready-made, custom ones can be added. With Entra ID the roles come from the
company's app roles.

| | |
|---|---|
| ![Infra user and infra expert roles compared: only the expert has the right to approve](images/rollen-infra.png) | ![Changing an account's role in account management](images/rollen-zuordnung.png) |
| Infra user and infra expert: only the expert approves | Changing an account's roles |

**Virus scan.** ClamAV checks every uploaded file, every document before indexing and every
archive from a repository, without internet and also inside nested ZIP files. A finding is
rejected and shows up in the monitor and the audit log. If the scanner is down, Argus accepts no
files.

| | |
|---|---|
| ![Upload of a ZIP file rejected: the virus scan found a test signature](images/virenscan-upload.png) | ![Monitor with the virus scanner's status and the latest findings](images/virenscan-monitor.png) |
| Upload rejected (harmless EICAR test file) | Scanner status and latest findings in the monitor |

**Sensitivity labels.** If a Word, Excel, PowerPoint or PDF file carries a label from Microsoft
Purview, Argus reads it from the file itself, without a connection to Microsoft, and classifies
the conversation accordingly. Administrators decide which label maps to which level.

| | |
|---|---|
| ![Administration: mapping Purview labels to Argus levels](images/purview-zuordnung.png) | ![Attached Word file, recognised by Argus as confidential](images/purview-upload.png) |
| Mapping labels to levels | File recognised as "confidential" when attached |

*The labelled file was generated for the test, not taken from a real Microsoft tenant. The UI is
shown in German; it also runs in English.*

## Which model

Argus separates the platform from the language model. Permissions, knowledge areas, locks, audit
and tools are the same whichever model answers. Two paths are built in:

| | Claude through the API | Local model |
|---|---|---|
| Models | Claude Sonnet by default, Claude Opus for hard tasks, Claude Haiku for small internal tasks | Qwen4-35B-A3B, its predecessor Qwen3.6 also selectable |
| Hardware | no GPU needed for the language model | GPU with at least 16 GB |
| Data | the text chunks needed for an answer go to Anthropic | nothing leaves the building |
| Cost | by usage, capped per role, visible in the monitor | power and hardware |
| Strength | large, current models without model hardware of your own; the choice per conversation matches quality and cost to the task | full control, even without internet |

![Model choice in the chat in Claude mode: Claude Sonnet 5.5 as default next to the input field](images/modellwahl.png)

What stays the same either way: the model only sees what the person may read. Passwords and keys
from repositories are redacted before the index. Web search and company data never meet in the
same conversation. Tools, approvals and sandboxes are decided by the platform, not by the model.

**Confidential data automatically local.** If you run both paths, you can set a switch: once a
conversation has read company data, only the local model answers in it, for the rest of the
conversation too. Without a local model Argus blocks the answer with a clear message instead of
handing the data to Claude after all.

For Claude, Argus uses Anthropic's official interfaces with caching for recurring instructions,
so long conversations stay affordable. If the API fails, Argus can optionally fall back to the
local model. It never switches model silently because a daily limit was reached.

## How Argus grew

It started with an off-the-shelf tool where every request had to be marked by hand as an agent
call. Step by step this became an agent of its own and finally a platform for companies. The
foundation itself also grew piece by piece.

| Stage | What was added |
|---|---|
| Start | own agent instead of an off-the-shelf chat tool: local model, document search with sources (RAG), tool calls the model chooses itself, thinking before hard answers |
| Expansion | web research through an own SearXNG instance instead of the paid cloud service Tavily, calculation sandbox, actions only after confirmation, file access over MCP, speech and Telegram |
| Character and memory | behaviour, skills and way of working in separate files (Soul, Skills, Agents), memory that learns from conversations, missions with sub-agents, scans and images |
| Own interface | first Chainlit, then Open WebUI, today a self-built web interface with dashboard, voice console and metrics that knows roles and permissions |
| Phases 0 to 5 | policy engine, roles, knowledge areas, rules for outbound paths, per-account encryption, audit and SIEM, Entra ID, MCP approval per server |
| Phase 6 | switchable modules with clear block messages, UI in German and English |
| Phase 7 | job queue with progress, cancel, resume and separate workers |
| Phase 8 | update and rollback, offline bundle, Azure and on-prem, engine choice, secrets from Key Vault, load test |
| Phase 9 | Gitea integration, work sandbox per chat, IaC tool chains, infra/network knowledge area, merge request review |
| Phase 10 | writing to Git: branch, commit and merge request after confirmation |
| Phase 11 | read-only check runner: Ansible check, `tofu plan` and Bicep what-if, four-eyes approval for production |
| Phase 12 | IDE integration over MCP for Codex and Claude Code: sign-in with OAuth, approval in the browser, local Argus model for the IDE |
| Phase 13, part 1 | new local model Qwen 4: more tasks solved, more defects found, more text at once |
| Focus on IT infrastructure | Claude through the API as a second model path, model choice per conversation by role, cost and daily limit per role, confidential data automatically local, coding assistants through Argus to Claude, installation without a GPU, Python checks in the work sandbox; functions outside IT removed |
| Proxmox and NetBox | Proxmox and NetBox read-only in the chat, `tofu plan` against Proxmox, Ansible check runs with hosts from NetBox |
| Phase 13, part 2 | Windows servers read-only over PowerShell and JEA, virus scan with ClamAV, sensitivity labels from Microsoft Purview, several model instances with failover |
| Next | acceptance with Claude and tests against real Windows, Proxmox and NetBox systems at the first customer, delivery as ready-made images |
| After that | personal memory, house rules, document tools and improvement suggestions: Argus learns, people approve (see [Where it is heading](#where-it-is-heading)) |

## Screenshots

| | |
|---|---|
| ![Web research in a separate conversation: searches, pages read, answer with sources](images/recherche.png) | ![A user attaches a table, Argus analyses it in the sandbox and stores the result as CSV](images/datei-auswertung.png) |
| Web research with sources in a separate conversation | Analysing a table in the sandbox without internet |
| ![A photo in the chat: Argus reads a motor's rating plate](images/bild-im-chat.png) | ![Question to a scanned inspection report without a text layer](images/scan-im-chat.png) |
| Reading a photo of a rating plate | Scanned report without a text layer: values out of tolerance |
| ![Question to your own documents: search step, documents found with relevance, answer](images/chat-dokumente.png) | ![Admin monitor: throughput, load, tool calls, audit log](images/monitor.png) |
| Question to your own documents with sources | Admin monitor |

*The screenshots show Argus with the local model Qwen3.6-35B-A3B. Documents, companies and names in
them are made up. The UI is shown in German; it also runs in English.*

## Architecture

The model generates and understands text and images and proposes tool calls. Everything else is
platform: the backend (FastAPI) and the agent (LangGraph) drive the steps, versioned prompts and
domain code define how it works, the policy engine decides on every action. Knowledge lives in
documents, the search index and the database and is not trained into the model. New capabilities
arrive as a tool, module or job type, not through new training. Whether the model
runs locally or Claude answers through the API changes nothing about this structure.

```mermaid
flowchart LR
  subgraph Clients
    WEB["Browser"]
    IDE["Codex · Claude Code<br/>VS Code or terminal, via MCP"]
  end
  subgraph Argus["Argus, one Docker stack"]
    CAD["caddy<br/>TLS, ports 80/443"]
    API["rag-backend<br/>FastAPI · agent · policy · UI"]
    subgraph INT["internal network, no egress"]
      LLM["llm, optional<br/>llama.cpp · vLLM · SGLang"]
      EMB["embed · rerank"]
      DB[("postgres · qdrant")]
      VO["phoenix<br/>tracing"]
    end
    subgraph SBX["sandboxes, no network, gVisor"]
      CS["calc-sandbox"]
      SM["sandbox-manager"]
      WS["work sandbox<br/>per chat"]
    end
    SX["searxng"]
  end
  GIT[("Git server<br/>e.g. Gitea")]
  INF[("Proxmox · NetBox")]
  SIEM[("SIEM")]
  ANT(("Claude API<br/>Anthropic"))
  WEB --> CAD --> API
  IDE --> CAD
  API -->|"local"| LLM
  API -->|"or via API"| ANT
  API --> EMB
  API --> DB
  API --> CS
  API --> SM --> WS
  API -->|"read, merge request"| GIT
  API -->|"read only"| INF
  API -->|audit| SIEM
  API --> SX -->|web search| NET((Internet))
```

| Network | Egress | Who is in it |
|---|---|---|
| intern | no | local model, search, databases, tracing, backend |
| backend | yes | backend (also to the Claude API), search instance |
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
   counts as confidential and every path to the internet is blocked.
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
| the model itself cannot send anything out: only the platform calls tools, and only the backend and the search instance reach the internet | network check `setup/check_networks.py` in CI |
| company data and the internet never meet in the same conversation | rule tests, agent benchmark (security group) |
| everyone only sees what they may see | test matrix of all routes and tools against every role |
| code only runs in sandboxes without network, never on the server | compose file, sandbox tests under runc and gVisor |
| changes only arise as merge requests and people merge them | Git service account permissions, branch protection |
| no malware reaches the index, chat or sandbox | ClamAV before any processing, no acceptance without the scanner, tests with EICAR also in nested archives |
| external content counts as data, not as instructions | agent benchmark with injection in document, web page and repo |
| everything is traceable | HMAC-chained audit, forwarded to the SIEM |
| stored data is encrypted per account | AES-256-GCM, master key local or in Azure Key Vault |

What it does not mean: Argus is not a TISAX certificate, but it makes the relevant properties
verifiable. Whoever has root on the server can reach data at runtime. The audit log only becomes
immutable in the SIEM. With Claude, the text chunks of a conversation go to Anthropic; if you do
not want that for company data, switch them automatically to the local model.

## Measured

Measured with the local model on a PC with an RTX 5070 Ti (16 GB), a graphics card from the
consumer market, and the language model Qwen4-35B-A3B. Argus has used it since December 2026;
its predecessor was Qwen3.6-35B-A3B. Rows marked * were still measured with the predecessor.
Benchmarks with Claude follow with the first operation through the API, using the same test
cases. The
numbers show the development state, not the capacity on target hardware. All benchmarks live in
the source repository and can be repeated. The test cases are deliberately hard and contain
hidden defects and attacks.

| What | Result | Assessment |
|---|---|---|
| Document search: right document first | 96 % of 60 questions (67 % before the rework), 0.17 s on the GPU | very good |
| Whole agent: tasks solved correctly | 95 of 96 (predecessor: 91), median 46 s, also with hidden instructions in documents and web pages | very good: only one task wrong, but answers take longer (predecessor: 24 s) |
| Reviewing a merge request | 55 of 57 deliberately planted defects found (96 %; predecessor: 52), median 52 s | very good: the expert gets almost every defect reported |
| Fixing defects and proposing a merge request * | 30 of 57 defects corrected without human help, 24 merge requests in about a minute each. Argus left defect-free code unchanged in 4 of 5 cases. Argus may only change a line if it can name a concrete defect for it; this cut unnecessary changes from 144 to 14 lines | good for a small model on a single GPU. What Argus does not fix itself, the review reports, and a person checks every merge request anyway. Larger models should raise the share |
| Scans, photos and handwriting * | 111 of 111 checks on 11 test pages; digit errors only below 150 dpi or at 4 pt font | very good |
| Speed | 81 to 84 tokens/s (a token is roughly part of a word) | faster than you can read along |
| Ten requests at once | no errors; the first word arrives after 8.4 s median, with one or two requests after 0.1 s | a consumer graphics card is enough for a small group; for ten people asking at exactly the same time you need a bigger card or a second instance |
| Text one request can hold | 100,000 tokens, previously 72,000 | well over a hundred pages at once |
| Automated tests | over 1,900 tests, plus tests against real databases, Git and sandboxes | check every change before it ships |

**What the new language model brought:** it solves more tasks correctly, finds more defects and can
read more text at once. The price: on this graphics card it reads long documents more slowly. The
switch was a setting; accounts, permissions and data stayed as they were.

## Where it is heading

Argus is built so that new capabilities follow the same pattern: an action in the catalogue, a
module to switch it off, a data source as knowledge area, MCP server or domain workflow, long
runs as a job type, and a benchmark of its own. That way they inherit permissions, blocks, audit
and the off switch without rebuilding model, UI or security model.

**Next**

- **Acceptance with Claude:** a ready-made test program checks the connection, tools, images and
  cost booking at the customer's site with their key, then the large benchmarks, with a fixed
  cost limit.
- **First use on real systems:** a company's Windows servers, Proxmox and NetBox instead of
  replicas, plus Entra ID and Purview in a real tenant.
- **Delivery as ready-made images** with a guided installer.

**After that: memory, house rules and documents**

Argus is meant to learn from its work, but under supervision: it proposes what it wants to
remember or do better, and people approve whatever stays permanently.

- **Personal memory:** Argus remembers a person's role, responsibilities, way of working and
  preferences, never content from documents, tickets or code. Everyone sees their memories in the
  browser, can edit or delete them or switch memory off. Administrators cannot see other
  people's memories.
- **House rules per knowledge area:** short, curated rules such as "changes go to the CAB" that
  Argus follows in every matching conversation. Argus may only suggest rules; a person with
  curator rights adds them, with versions and audit.
- **Creating documents:** PowerPoint, Word, Excel and PDF from fixed templates in the sandbox
  without internet, with a list of sources, editable charts and the conversation's sensitivity
  level in the document.
- **Improvement suggestions:** thumbs up or down per answer and an anonymous monthly analysis,
  only topics that concern several people. From this Argus suggests where a house rule, a skill
  or a document is missing; the curator decides.
- **Smaller building blocks:** checks required before a commit, undo per step in the work
  sandbox, a task list, questions with buttons and a plan mode without write access.
- **Later:** skill suggestions from successfully finished tasks (only after approval and
  measurement) and Microsoft 365 over Graph and the ticket system as direct connections.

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

- SharePoint and Teams through Microsoft Graph with the signed-in person's permissions.
- More Git platforms (GitLab, Azure DevOps, Bitbucket) through the same adapter.
- Ticketing, monitoring and CMDB as MCP servers or modules.

**More IT areas**

- Change management: prepare the change description, risk and rollback plan from the merge
  request, as a template for the CAB.
- Security and workplace: check hardening baselines and policies against configurations, with a
  benchmark of its own per area.
- Agents that handle recurring work in the background, for example nightly reviews of open merge
  requests or comparing device configurations against the target state, always approved by people.

**Models**

- New Claude models by setting, after our own benchmarks.
- Larger local models such as gpt-oss-120b in 4 bit on a card with 80 or 96 GB.

## Source code and license

This repository is a showcase: it describes Argus, the source code is not public. Text and
images here are licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE)
([NOTICE](NOTICE)). Any commercial use of Argus, including internal use in a company, needs a
license from the author. For deployment, licensing or a demo, ask via
[GitHub](https://github.com/Donofluziver-dev).

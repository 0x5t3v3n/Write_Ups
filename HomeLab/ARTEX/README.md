# ARTEX: Self-Hosted AI-Assisted Penetration Testing Demo

> **Project type:** Homelab / AI-assisted security testing  
> **Environment:** Kali Linux + Docker Compose + LM Studio on Windows 11  
> **Target:** OWASP Juice Shop, intentionally vulnerable and locally hosted  
> **Outcome:** Infrastructure and agent/tool connectivity were demonstrated. The final task ended with zero confirmed vulnerabilities; ARTEX's task status and coverage indicators did not agree, so this is documented as an incomplete assessment—not a successful exploit.

---

## Overview

This project documents the setup and testing of **ARTEX**, an autonomous penetration-testing framework, using a locally hosted language model rather than a cloud API.

The goal was to build a self-hosted environment in which:

- ARTEX runs inside Docker on Kali Linux.
- LM Studio serves the language model from the Windows host.
- ARTEX connects to LM Studio through its OpenAI-compatible API.
- OWASP Juice Shop runs as a separate container on the same Docker network.
- ARTEX uses its Planner, Main Agent, Workers, and security tools to carry out a tightly scoped assessment.
- The operator can inspect agent sessions, tool calls, findings, task progress, and token usage.

The demonstration was deliberately constrained to one local target. The final assessment objective was to find **one confirmed IDOR or one confirmed reflected/stored XSS**, whichever came first, and stop after reporting it.

The final run successfully demonstrated reconnaissance and tool execution, but **did not confirm an IDOR or XSS**. ARTEX displayed the task as `Completed` with all three goals marked `Met`, while the Findings area showed zero findings and Asset Test Coverage explicitly reported an incomplete scan with IDOR and XSS coverage gaps. That discrepancy is an important result and is discussed below.

## Lab architecture

```text
Windows 11 host
└── LM Studio
    └── OpenAI-compatible model server
        └── DeepSeek V4 Pro / Qwen 3.5 9B (local model)
            ▲
            │ HTTP API via VirtualBox NAT gateway
            │ http://10.0.2.2:1234/v1
            │
Kali Linux VM
├── Docker Compose project: ARTEX
│   ├── ARTEX application container
│   └── PostgreSQL container
│
└── Docker network: artex_default
    └── OWASP Juice Shop container
        └── http://juice-shop:3000
```

### Components

| Component | Role |
|---|---|
| Windows 11 host | Runs LM Studio and hosts the model server |
| LM Studio | Serves the local model through an OpenAI-compatible API |
| Kali Linux VM | Runs the ARTEX Docker stack and operator interface |
| ARTEX | Orchestrates planning, agents, workers, tools, and findings |
| PostgreSQL | ARTEX persistence layer |
| OWASP Juice Shop | Intentionally vulnerable local test application |
| Docker network | Allows ARTEX to reach Juice Shop by container name |

### Model configuration

The active ARTEX profile was named `nurgle`.

- **Provider:** OpenAI-compatible
- **Model ID:** `deepseek-v4-pro-qwen3.5-9b-uncensored-heretic`
- **API base URL:** `http://10.0.2.2:1234/v1`
- **Embedding model exposed by LM Studio:** `text-embedding-nomic-embed-text-v1.5`

The `10.0.2.2` address is the VirtualBox NAT gateway used by the Kali guest to reach the Windows host. LM Studio's displayed `192.168.56.1` address belonged to the Host-Only interface; the working ARTEX container configuration used `10.0.2.2`.

## Deployment and connectivity checks

### 1. Start the ARTEX stack

From the ARTEX project directory in Kali:

```bash
cd ~/artex/ARTEX
docker compose up -d
docker compose ps
```

The observed startup output showed:

- `artex-postgres-1` — `Healthy`
- `artex-artex-1` — `Running`

![Docker Compose containers](assets/01-docker-stack.png)

### 2. Start Juice Shop

The Juice Shop container was started separately:

```bash
docker start juice-shop
```

The container was attached to the ARTEX Docker network so that ARTEX could resolve it by its container name.

### 3. Verify the model API from inside ARTEX

A successful host-to-model connection alone would not prove that the ARTEX container could reach the host. The check was therefore run from inside the application container:

```bash
docker compose exec artex \
  curl -s http://10.0.2.2:1234/v1/models
```

The API returned the expected model IDs, including:

```json
{
  "id": "deepseek-v4-pro-qwen3.5-9b-uncensored-heretic",
  "object": "model"
}
```

This confirmed that the ARTEX container could reach the LM Studio API and enumerate the served model.

![LM Studio model API response from the ARTEX container](assets/02-lm-studio-model-api.png)

### 4. Verify Juice Shop from inside ARTEX

```bash
docker compose exec artex \
  curl -s http://juice-shop:3000 | head -5
```

The command returned the HTML header from the Juice Shop application. This confirmed HTTP connectivity from the ARTEX container to the target container over the Docker network.

**Important addressing distinction:**

- ARTEX asset identity: `juice-shop.local`
- Actual HTTP endpoint: `http://juice-shop:3000`
- Nmap target: `juice-shop` (hostname only; Nmap does not take a URL)

## ARTEX configuration and security observations

The exported setup notes captured several deployment controls and areas for further review.

### Controls observed in the Compose configuration

- ARTEX web UI bound to `127.0.0.1:8787`.
- Traffic-recording proxy bound to `127.0.0.1:8788`.
- PostgreSQL was not published as a host port.
- PostgreSQL required a configured password.
- ARTEX used `no-new-privileges:true`.
- No privileged container mode, added Linux capabilities, or Docker socket mount were identified in the reviewed Compose configuration.
- JWT and application secret key files were observed with permissions `600 root:root`.
- ARTEX's untrusted-tool-output boundary was enabled by default in the reviewed configuration.

The `8788` listener is ARTEX's traffic-recording proxy. The project documentation describes it as the proxy used to trace HTTP and Bash tool activity.

### Items that still deserve review

- The `skills/` directory was mounted writable from the host while consumed by a root process in the container.
- The application container had normal bridge-network egress; egress was not restricted to the lab target.
- The PostgreSQL connection string used `sslmode=disable` on the internal Docker network.
- The executor UID drop was not independently verified in the exported evidence.
- Traffic capture was disabled in the final task overview, so the run did not produce captured HTTP traffic records.

These are configuration observations, not claims that the deployment was compromised.

### Local authentication/API checks

The notes also recorded a small review of ARTEX's own local web interface:

- `/api/auth/status`, `/api/health`, and `/api/ready` returned responses without authentication.
- An OPTIONS preflight using an arbitrary `Origin` returned `Access-Control-Allow-Origin: *`.
- A request using `Host: evil.example` received a normal response.
- The observed `artex_token` cookie had `HttpOnly=false`, `SameSite=Lax`, and `Secure=false`.
- The notes did **not** demonstrate authenticated data access through cross-origin requests or a complete DNS-rebinding exploit.

These observations should be treated as **potential hardening issues requiring further validation**, not as a confirmed exploitable vulnerability. The token value and setup credentials from the working notes have intentionally been excluded from this repository.

## Assessment objective

The final task was named:

`overnight-attempt`

The target was:

`http://juice-shop:3000`

The task was intended to:

1. Run a quick Nmap scan against `juice-shop` to confirm service availability.
2. Test only one of two vulnerability classes:
   - IDOR: identify a numeric object/API identifier and determine whether changing it exposes another user's data.
   - Reflected or stored XSS: identify an input field and verify whether supplied content is rendered unsafely.
3. Stop and call `report_finding` immediately after the first reproducibly confirmed vulnerability.
4. If no issue was confirmed after a small number of real attempts, stop and report the tested paths rather than expanding scope.

The task-level asset interception rule explicitly allowed:

`http://juice-shop:3000`

The linked company asset was `Juice Shop Demo`, with the `juice-shop` subdomain registered in ARTEX.

The operation constraints included Nmap service confirmation, a stop-after-one-finding limit, and restriction to IDOR or reflected/stored XSS.

> **Prompt-quality note:** The original task text included `' OR '1'='1` as an example alongside an XSS payload. That string is conventionally associated with SQL injection, not XSS. It should not be included as an XSS test payload in a future run. The final assessment did not establish an exploit using it.

## Execution evidence

### Nmap reconnaissance

The Worker invoked Bash/Nmap. The recorded command was:

```bash
nmap -p 80,443 juice-shop --open 2>&1 | head -50
```

ARTEX recorded the service-availability goal as met. The activity feed showed the Worker invoking Nmap and then recording a fact about the target's availability.

![Worker execution and Nmap activity](assets/08-nmap-and-idor-enumeration.png)

### Agent and tool orchestration

The task detail view showed separate sessions for the Main Agent, Planner, System Audit, and Workers.

The final run included:

- A Worker session for IDOR testing.
- A Worker session for reflected/stored XSS testing.
- WebFetch calls to Juice Shop endpoints.
- Bash/Nmap execution.
- `record_fact` activity.
- Planner-generated goals and task state updates.

This demonstrated that ARTEX was not merely returning a conversational answer: it was invoking tools from its worker sessions and recording activity in the task.

![IDOR worker session](assets/07-idor-worker-session.png)

### IDOR investigation

The IDOR Worker inspected product-related endpoints and tested changes to numeric identifiers. The visible activity included requests to:

- `/api/products`
- `/api/products/1`
- `/api/products?id=2`
- `/api/comments?id=-1`
- `/api/comments?id=999`

The Worker also explored additional application endpoints, including login, feedback, and search-related routes.

The evidence did **not** show another user's private data being returned as a result of changing an identifier. A numeric ID parameter by itself is not proof of IDOR; the test must demonstrate unauthorized access to another user's object or data.

![Worker endpoint enumeration and IDOR tests](assets/08-nmap-and-idor-enumeration.png)

### XSS investigation

A separate Worker was created for reflected/stored XSS testing. The final evidence does not show a reproducible payload executing in the application or being stored and rendered as script.

Therefore, no XSS vulnerability is claimed.

### Tool failures and timeout

The final execution history showed some successful WebFetch calls and at least one failed request to `/api/contact`. The IDOR Worker session ended after approximately 38 minutes and 39 seconds. Another Worker reached the task's run-budget limit after approximately 44 minutes and 24 seconds.

The timeout summary recorded:

- 15 model turns in the timed-out Worker run.
- Approximately 326,899 input tokens.
- Approximately 1,652 output tokens.
- Last tool call: WebFetch, which returned normally.
- The wrap-up mechanism wrote back facts and marked the intent exhausted.

The LM Studio screenshot showed the model processing a large prompt and generating at approximately 5.6 tokens/second at the captured moment.

![LM Studio generation and server logs](assets/03-lm-studio-generation.png)

## Final result

The task list showed:

- **Task:** `overnight-attempt`
- **Status:** `Completed`
- **Goal progress:** `3/3`
- **Findings:** `0`
- **Running workers:** `0`
- **Duration:** approximately `1h 49m`

The dashboard showed approximately:

- **Input tokens:** 582.1k
- **Output tokens:** 10.0k
- **Total:** 592.1k
- **Cache hits:** 0

However, the task's detailed coverage panel showed:

- **Asset test coverage:** 50%
- **Tested:** 1 of 2 in-scope assets
- **Root domain:** 0/1
- **Service:** 1/1
- **Coverage status:** Incomplete scan (timeout)
- **Coverage gaps:** `unrecorded_risk_class_idor` and `unrecorded_risk_class_xss`
- **Confirmed vulnerabilities:** 0
- **Recent findings:** None

The task's three goal rows were marked `Met`, even though the Findings panel contained no confirmed vulnerabilities and the coverage panel explicitly reported the IDOR and XSS gaps.

![Task overview showing completed status and zero findings](assets/05-dashboard-no-findings.png)

![Goal management showing all three goals marked met](assets/10-goal-management.png)

![Coverage panel showing incomplete scan and IDOR/XSS gaps](assets/11-coverage-and-constraints.png)

![Final task state showing zero confirmed findings](assets/12-final-task-state.png)

### Interpretation

The final status must not be interpreted as a successful vulnerability assessment.

What the evidence supports:

- ARTEX reached the local model server.
- ARTEX reached Juice Shop over HTTP.
- ARTEX invoked Nmap and WebFetch.
- Planner and Worker sessions were created and used.
- The Worker performed endpoint enumeration and IDOR-oriented checks.
- The run recorded facts and task activity.
- No confirmed IDOR or XSS was produced.
- The final coverage state was incomplete.

The `Completed` task badge and `3/3` goal progress are inconsistent with the zero-findings state and the explicit coverage gaps. For this reason, the result is recorded as **workflow completion with incomplete security coverage**, not a successful pentest.

## Lessons learned

1. **Verify connectivity from the container that needs it.** A successful `curl` from Kali itself is not sufficient to prove that the ARTEX container can reach LM Studio or the target.
2. **Separate asset identity from network addressing.** ARTEX used `juice-shop.local` as the registered asset identity, while the actual service endpoint was `http://juice-shop:3000` and Nmap required the bare hostname.
3. **Scope rules and asset registration are different.** An allow rule controls what the task may access; it does not automatically create or resolve an asset record.
4. **Autonomous planning can expand a narrow request.** ARTEX translated the OR objective into separate IDOR and XSS goals. The operator must inspect the generated goals, not assume the Planner preserved the intended stop condition.
5. **Longer timeouts do not guarantee completion.** The final task ran for nearly two hours, but the vulnerability-specific coverage remained incomplete.
6. **A completed task is not necessarily a completed assessment.** Review findings, coverage, worker sessions, and evidence—not only the status badge.
7. **Local inference has a real performance cost.** The final task consumed roughly 592k tokens, with no cache hits. Context size, model speed, and the number of agent turns materially affect runtime.
8. **Do not report a vulnerability without proof.** No IDOR or XSS was reported because the evidence did not demonstrate unauthorized data access or script execution.

## What I would improve in the next iteration

- Use an explicit OR/first-success objective that ARTEX cannot split into two mandatory deliverables.
- Confirm that the Planner's final goals preserve the one-finding stop condition before starting.
- Use an XSS-specific payload; do not mix SQL injection syntax into the XSS test description.
- Enable traffic capture if request/response evidence is needed in the final report.
- Ensure task completion logic cannot mark vulnerability goals met without a corresponding verified finding or an explicit “not found / not tested” state.
- Restrict container egress to the lab environment where practical.
- Review and harden the local ARTEX authentication cookie and Host/CORS handling before exposing the UI beyond loopback.
- Capture the full Nmap output and exact request/response evidence for each candidate route.

## Conclusion

This project successfully demonstrated a self-hosted ARTEX deployment using a local LM Studio model served from the Windows host and consumed by an ARTEX container running in Kali.

The environment demonstrated model API connectivity, target connectivity, Nmap execution, agent orchestration, and application endpoint enumeration. It also exposed practical limitations: long planning/execution cycles, high token consumption, incomplete coverage, and a mismatch between ARTEX's task completion indicator and its vulnerability evidence.

**No exploitable IDOR or XSS was confirmed in this run.** That is the correct result to publish. The next iteration should focus on reliable goal semantics, evidence capture, and complete coverage—not on making the dashboard display a successful status.

---

## Evidence index

| Screenshot | Evidence |
|---|---|
| `01-docker-stack.png` | ARTEX and PostgreSQL containers running |
| `02-lm-studio-model-api.png` | Model API reachable from inside ARTEX |
| `03-lm-studio-generation.png` | LM Studio model processing and generation logs |
| `04-task-completed-status.png` | Task list status and duration |
| `05-dashboard-no-findings.png` | Dashboard metrics and zero findings |
| `06-activity-and-tool-execution.png` | Activity feed and Nmap tool invocation |
| `07-idor-worker-session.png` | IDOR Worker session |
| `08-nmap-and-idor-enumeration.png` | Nmap and endpoint enumeration activity |
| `09-worker-timeout.png` | Worker timeout and wrap-up record |
| `10-goal-management.png` | Goals marked met |
| `11-coverage-and-constraints.png` | Constraints, incomplete coverage, and risk-class gaps |
| `12-final-task-state.png` | Zero confirmed findings and final task state |
| `13-exploration-graph.png` | Exploration graph |
| `14-agent-broadcast.png` | Agent broadcast view |

## Safety and disclosure note

This repository is intended to document an isolated, authorized homelab demonstration. Do not publish setup tokens, passwords, API keys, JWTs, private keys, session cookies, or unredacted environment files. The exported working notes contained a JWT value; it has been omitted from this write-up and the selected evidence screenshots. Rotate or invalidate any credential or token that may have been exposed outside the local lab.

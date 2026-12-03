<p align="center">
  <a href="https://krova.cloud"><img src="https://krova.cloud/logo.png" alt="Krova Cloud" width="120"></a>
</p>

<h1 align="center">Cloud VMs for AI agents</h1>

<p align="center">A real Linux server for every agent. No public IP to scan, its own kernel, full root access and no session limit, at an affordable price.</p>

<p align="center">
  <a href="https://krova.cloud/signup">Get started</a> ·
  <a href="https://krova.cloud/docs">Docs</a> ·
  <a href="https://krova.cloud/developers">Developer tools</a> ·
  <a href="https://krova.cloud/brand">Brand</a> ·
  <a href="https://x.com/krovacloud">@krovacloud</a> ·
  <a href="mailto:support@krova.cloud">Support</a>
</p>

## Agents

A Cube is a full Linux VM that an agent, or the code that runs it, can create, use and delete through the API.

- **A disposable sandbox per agent.** `sandbox: true` deletes a Cube after 24 hours. `deleteAfter` sets your own deadline, from 5 minutes to 30 days. Optional idle auto-stop powers a Cube off after 10 minutes to 7 days without use and keeps its disk.
- **Untrusted code, behind a VM boundary.** Each Cube is its own Firecracker microVM with its own kernel, so a kernel bug in one Cube can't reach another. Use one Cube per tenant or per task.
- **Long-running agents.** No session limit: a Cube runs until you stop it.
- **MCP server.** Let Claude, ChatGPT or Cursor create and manage Cubes in conversation, through the hosted endpoint `https://krova.cloud/mcp` (OAuth or API key) or the local `@krovacloud/mcp` package. [MCP docs](https://krova.cloud/docs/mcp)
- **Claude Agent Skill.** Teach Claude to use a Cube as a sandbox with `npx skills add krovacloud/krova-node`.
- **TypeScript.** `@krovacloud/ai-sdk` gives the Vercel AI SDK agent tools backed by Cubes. [TypeScript SDK docs](https://krova.cloud/docs/sdk)
- **Python.** The `krova` package has agent tools for LangChain, CrewAI and the OpenAI Agents SDK. [Python SDK docs](https://krova.cloud/docs/python-sdk)
- **CI and dev environments.** Run GitHub Actions on a Cube, or start an ephemeral runner per job through the API. [Runner guide](https://krova.cloud/docs/how-to/github-actions-runner)

At the same 2 vCPU / 4 GB shape, Krova costs about 90% less than E2B and Daytona and 93% less than Modal, on their own published rates. [See the arithmetic](https://krova.cloud/vs)

The clients are open source: [krova-node](https://github.com/krovacloud/krova-node) for JavaScript and TypeScript and [krova-python](https://github.com/krovacloud/krova-python) for Python, both on the public [REST API](https://krova.cloud/docs/api).

## Cube

The product behind all of it: a full Linux server on Firecracker, behind a KVM boundary and inside a per-Cube jailer sandbox.

- Nothing reaches a Cube until you open a port, and each open port can be limited to an IP allowlist. Outbound traffic is open on every port except 25, which is blocked to stop spam.
- Your SSH key is in place from creation, with full root access and no VPCs, security groups or IAM policies to set up.
- Choose the vCPU, RAM and disk, up to your plan's biggest Cube. Billing is by the second, with a 60-second minimum each time a Cube starts.
- Export any Cube as a single `.cube` archive.

[See how a Cube works](https://krova.cloud/cube)

## Nest

Nest is managed web hosting with one-click WordPress, email, automatic SSL and backups, for sites that don't need a server of their own. [Learn about Nest](https://krova.cloud/nest)

## About

Krova Cloud has run hosting infrastructure since 2019. The mark, type and colors are on the [brand page](https://krova.cloud/brand). Questions? Write to [support@krova.cloud](mailto:support@krova.cloud) or use the [contact page](https://krova.cloud/contact).

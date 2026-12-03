<p align="center">
  <a href="https://krova.cloud"><img src="https://krova.cloud/logo.png" alt="Krova Cloud" width="120"></a>
</p>

<h1 align="center">A real Linux server.<br>No public IP to scan.</h1>

<p align="center">Krova Cloud gives you a private Linux server with its own kernel and full root access. Your app is public. Your server isn't.</p>

<p align="center">
  <a href="https://krova.cloud/signup">Get started</a> ·
  <a href="https://krova.cloud/docs">Docs</a> ·
  <a href="https://krova.cloud/brand">Brand</a> ·
  <a href="https://x.com/krovacloud">@krovacloud</a> ·
  <a href="mailto:support@krova.cloud">Support</a>
</p>

## Cube

A Cube is a full Linux server, not a container.

- **Its own kernel.** Each Cube is a Firecracker microVM behind a KVM boundary, inside a per-Cube jailer sandbox. A kernel bug in one Cube can't reach another.
- **No public IP.** Nothing reaches a Cube until you open a port, and each open port can be limited to an IP allowlist. Outbound traffic is open on every port except 25, which is blocked to stop spam.
- **Full root access.** Your SSH key is in place from creation, and there are no VPCs, security groups or IAM policies to set up.
- **Any shape.** Choose the vCPU, RAM and disk, up to your plan's biggest Cube. Billing is by the second, with a 60-second minimum each time a Cube starts.
- **No session limit.** A Cube runs until you stop it, so it can host a site, run untrusted code or be an AI agent's own computer.
- **Yours to take.** Export any Cube as a single `.cube` archive.

[See how a Cube works](https://krova.cloud/cube)

## Nest

Nest is managed web hosting for people who want a site hosted, not a server: one-click WordPress, email, automatic SSL and backups. [Learn about Nest](https://krova.cloud/nest)

## Build on Krova

Krova has a public [REST API](https://krova.cloud/docs/api). The official clients live here: [krova-node](https://github.com/krovacloud/krova-node) for JavaScript and TypeScript, and [krova-python](https://github.com/krovacloud/krova-python) for Python.

## About

Krova Cloud has run hosting infrastructure since 2019. The mark, type and colors are on the [brand page](https://krova.cloud/brand). Questions? Write to [support@krova.cloud](mailto:support@krova.cloud) or use the [contact page](https://krova.cloud/contact).
